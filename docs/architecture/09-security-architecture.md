# 09 — Security Architecture

Status: **Accepted** · Decision record: [ADR-0011](../adr/0011-identity-with-keycloak.md)

## Zero trust

No request is trusted because of where it came from. Being inside the cluster grants nothing.
Every hop authenticates, every access is authorised at the resource, every action is audited.

The historical alternative — a hard perimeter and a trusted interior — fails the moment anything
inside is compromised, and in a system that loads bank-authored plugin code, something inside
being untrusted is not a hypothetical.

```mermaid
graph TB
    subgraph EDGE["Edge"]
        WAF[WAF / DDoS]
        GW[YARP Gateway<br/>authn · rate limit · tenant routing]
    end
    subgraph MESH["Service-to-service"]
        MTLS[mTLS · SPIFFE identity]
        AZ[Policy decision · OPA]
    end
    subgraph DATA["Data"]
        ENC[Encryption at rest]
        FLE[Field-level encryption · Vault Transit]
        TOK[Tokenisation · PCI scope]
    end
    subgraph SECRETS["Secrets"]
        V[Vault · dynamic credentials]
    end

    WAF --> GW --> MTLS --> AZ --> DATA
    SECRETS -.-> MESH
    SECRETS -.-> DATA
```

## Identity

**Keycloak, one realm per tenant.** Realm separation means a bank's users, roles, clients and
federation configuration are isolated at the identity layer, matching the isolation at every
other layer.

- **Human users:** OIDC authorization code flow with PKCE. MFA required for staff and for any
  privileged operation.
- **Service-to-service:** OAuth2 client credentials, plus mTLS. The token says who is calling;
  the certificate proves it.
- **Delegation:** RFC 8693 token exchange. When a service acts on a user's behalf, the
  downstream service receives a token that still identifies the original user. Services never
  act with ambient authority that erases who asked.
- **Bank integrators:** client credentials, scoped per integration, with per-client rate limits.

Access tokens are short-lived (minutes). Refresh tokens rotate on use, and reuse of a rotated
refresh token invalidates the family — that is what turns a stolen refresh token into a
detectable event rather than a silent persistent compromise.

## Authorisation

Two mechanisms, because they answer different questions.

**RBAC** answers *what kind of thing may this user do*: `payments.initiate`, `accounts.read`.
Coarse, static, easy to reason about and easy to audit.

**ABAC** answers *may this user do it to this specific resource, right now*: is the account in
their branch, is the amount within their limit, is it within business hours, has four-eyes
approval been obtained. Evaluated as policy, with OPA, against attributes of the subject,
resource, action and environment.

```mermaid
graph LR
    R[Request] --> RB{RBAC:<br/>has permission?}
    RB -->|no| D[403]
    RB -->|yes| AB{ABAC policy:<br/>this resource,<br/>these conditions?}
    AB -->|no| D
    AB -->|yes| PL{Plugin policy:<br/>bank may restrict further}
    PL -->|deny| D
    PL -->|allow| OK[Proceed]
```

A bank's policy plugin may only **narrow** access. It can never grant a permission the platform
did not, because bank-authored code is not trusted to enforce the platform's own entitlement
model against itself. The platform evaluates its rules first and treats the plugin's answer as a
further restriction.

Authorisation is evaluated **at the resource**, not only at the gateway. A gateway check is a
useful early rejection; it is not sufficient, because it cannot know resource-level attributes.

## Secrets

**Vault, per tenant namespace. No secret is ever in a container image, an environment file, a
Helm values file, or git.**

- **Dynamic database credentials** with short leases. A leaked credential expires on its own.
- **Transit encryption** for field-level encryption — keys never leave Vault.
- **PKI** issuing short-lived service certificates for mTLS.
- **Automatic rotation:** database credentials hourly, service certificates daily, signing keys
  quarterly, master keys annually.

Kubernetes workloads authenticate to Vault with their service account identity. No bootstrap
secret is distributed, which removes the "secret zero" problem that otherwise undermines the
whole scheme.

## Data protection

| Data | Protection |
| --- | --- |
| All data at rest | Volume encryption, per-tenant keys |
| National identifiers, dates of birth | Field-level encryption, Vault Transit |
| Card PAN | Tokenised; PAN stored only in the tokenisation vault |
| Credentials | Argon2id, never reversible |
| Data in transit | TLS 1.3 externally, mTLS internally |
| Backups | Encrypted, separate key, restore tested on a schedule |

**Data residency** follows from the cell model: a tenant's cell is placed in the required
region, and its data never leaves it. This is a property of deployment topology rather than
something the application must remember to enforce.

## Audit

Immutable, tamper-evident, complete.

Every state change, every access to sensitive data, every authorisation decision, every
administrative action, every plugin invocation. Entries are **hash-chained** — each record
includes the hash of its predecessor — so any modification or deletion breaks the chain and is
detectable. Chain heads are periodically anchored to write-once storage.

The audit service consumes events and exposes no write API beyond that path. Its database role
holds `INSERT` and `SELECT` only. There is no administrative override, and no support procedure
that involves editing audit data — if such a procedure existed, the audit trail would not be
evidence.

Audit records carry: who (authenticated subject), what (action and resource), when (with
offset), where (source address, service), why (correlation and causation ids), and the outcome.

## Plugin security

Bank-authored code runs inside the platform. It is treated as untrusted:

- Artefacts are **signed**, and signatures are verified before loading.
- Digests are **pinned** — a version cannot be swapped underneath a tenant.
- Dependencies are **scanned**, and an SBOM is required.
- Execution is **isolated** — out-of-process by default, see
  [ADR-0006](../adr/0006-plugin-execution-model.md).
- Data passed in is **minimal** — exactly enough for the decision.
- Network egress from the plugin host is **default-deny**, allowlisted per plugin.
- Every invocation is **audited** with plugin id and version.

A plugin cannot escalate privilege, cannot reach another tenant, cannot widen an entitlement,
and cannot move money directly — it returns decisions that the platform enforces.

## Supply chain

Dependencies are pinned and scanned. Container images are built from minimal bases, scanned, and
**signed with Sigstore**; clusters refuse unsigned images through an admission policy. An SBOM is
produced for every image. CI runs SAST, dependency scanning, secret scanning and IaC scanning,
and a critical finding fails the build rather than filing a ticket.

## Threat model summary

| Threat | Primary control |
| --- | --- |
| Cross-tenant data access | Physical isolation — cell per tenant |
| Stolen credential | Short-lived tokens, MFA, mTLS, refresh rotation with reuse detection |
| Malicious insider | Four-eyes on privileged operations, immutable audit, least privilege |
| Hostile or defective plugin | Out-of-process isolation, quotas, timeouts, egress allowlist, signing |
| Compromised dependency | Pinning, scanning, SBOM, signed images, admission control |
| Data exfiltration | Field-level encryption, tokenisation, egress control, audit on sensitive reads |
| Ledger tampering | Append-only grants, hash chaining, no update path in the schema |
| Repudiation | Immutable audit with subject, causation and outcome on every action |
