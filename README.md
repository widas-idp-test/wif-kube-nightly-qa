# wif-kube-nightly-qa

Manual QA for **federated identity** on cidaas **automation** (`https://automation-test.dev.cidaas.eu`).

## Modes at a glance

| Mode | TI kind | Token grant | Keys | Workflow |
|------|---------|-------------|------|----------|
| **OIDC discovery** | `oidc` | `jwt-bearer` | GitHub OIDC discovery (no jwks / jwksUri) | **wif-automation** |
| **jwksUri** | `oidc` | `jwt-bearer` | Explicit HTTPS JWKS URL | **wif-jwks-uri** |
| **Uploaded JWKS** | `oidc` | `jwt-bearer` | Inline `jwks.keys` on TI | **wif-jwks-uploaded** |
| **SPIFFE** | `spiffe` | `jwt-bearer` | Uploaded JWKS; `sub` is `spiffe://…` | **wif-spiffe** |
| **Impersonation** | `impersonation` | **token-exchange** | Uploaded JWKS + jwksUri | **wif-impersonation** |

---

## How to verify (same UX for each)

### 1) OIDC discovery
1. Actions → **wif-automation** → **Run workflow** (`main`)
2. Expect `HTTP 200` + `RESULT: PASS`
3. Admin UI: TI `https://token.actions.githubusercontent.com` is `kind=oidc`, no jwks / jwksUri

App: `d8a6b8eb-ffee-40de-8f93-f71247ce6a9e`

### 2) jwksUri (OIDC)
1. Actions → **wif-jwks-uri** → **Run workflow**
2. Expect `HTTP 200` + `RESULT: PASS`
3. Admin UI: TI `https://wif-uri-qc-09011f2b.example.com` has **jwksUri** → `jwks/automation-uri-jwks.json`

App: `27d6d1bb-f4a3-419a-982c-2c9693b8593a`

### 3) Uploaded JWKS (OIDC)
1. Actions → **wif-jwks-uploaded** → **Run workflow**
2. Expect `HTTP 200` + `RESULT: PASS`
3. Admin UI: TI `https://wif-up-qc-09011f2b.example.com` has inline jwks kid `up-09011f2b`

App: `06ea87b2-bd24-4227-9b35-49acaae8872a`

### 4) SPIFFE
1. Actions → **wif-spiffe** → **Run workflow**
2. Jobs:
   - **happy-path** → `HTTP 200` + `RESULT: PASS` (access token `sub=ANONYMOUS`, **no** `act`, `external_sub` = SPIFFE ID)
   - **negative-wrong-prefix** → `RESULT: PASS` (HTTP 4xx)
3. Admin UI: TI `spiffe://qc-spiffe-066cffc5.example` is `kind=spiffe`

App: `31dafd15-cd77-4c54-b868-74322a98bb38` · SPIFFE ID: `spiffe://qc-spiffe-066cffc5.example/ns/payments/sa/checkout`

### 5) Impersonation
1. Actions → **wif-impersonation** → **Run workflow**
2. Jobs:
   - **happy-path-uploaded-jwks** → `HTTP 200` + `RESULT: PASS`  
     access token `sub` = real user, **`act.client_id`** = exchange client
   - **happy-path-jwks-uri** → same with TI that uses jwksUri
   - **negative-jwt-bearer** → `RESULT: PASS` (jwt-bearer rejected; must use token-exchange)
3. Admin UI: TI `https://wif-imp-qc-ed6b1d72.example.com` is `kind=impersonation` with grant to exchange client

Exchange client: `3b9423bb-76a0-4239-ac84-5dd76ad21594` · User sub: `0c7dbab9-1ad8-467f-8432-dbd1be058203`

**Difference vs OIDC/SPIFFE:** impersonation uses  
`grant_type=urn:ietf:params:oauth:grant-type:token-exchange`  
with `subject_token` (JWT) whose `sub` is the **target user**, and the issued token carries `act` for the acting client.

---

## Last automation QC (agent)

Verified **2026-12-23 12:11:46 IST**: impersonation + SPIFFE suite **9/9 PASS**.

## kube-nightly (unchanged)
- Workflow: **wif-kube-nightly**
- App: `949cd613-2cc3-429d-933e-b228f3de6e5a`
