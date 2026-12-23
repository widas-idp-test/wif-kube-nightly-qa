# wif-kube-nightly-qa

Manual QA for **federated jwt-bearer** on cidaas automation (and kube-nightly).

## The three key-source modes (what differs)

| Mode | Trusted Issuer keys come from | How YOU get the assertion JWT | Workflow to run |
|------|-------------------------------|-------------------------------|-----------------|
| **1. OIDC discovery** | GitHub’s `/.well-known/openid-configuration` → JWKS (TI has **no** jwks / jwksUri) | GitHub Actions OIDC (`id-token: write`) | **wif-automation** |
| **2. jwksUri** | Explicit HTTPS JWKS URL on the TI | We mint a JWT with our private key (matching that JWKS) | **wif-jwks-uri** |
| **3. Uploaded JWKS** | Inline `jwks.keys` stored on the TI | We mint a JWT with our private key (matching uploaded JWK) | **wif-jwks-uploaded** |

Same token call for all three:

`POST {tenant}/token-srv/token` with `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer`

---

## How to verify (same UX for each)

### 1) OIDC discovery
1. GitHub → **Actions** → **wif-automation** → **Run workflow** (branch `main`)
2. Open **happy-path** → look for `HTTP 200` and `RESULT: PASS`
3. Admin UI check: Trusted Issuer `https://token.actions.githubusercontent.com` is `kind=oidc` and has **neither** JWKS URL nor uploaded keys

App: `d8a6b8eb-ffee-40de-8f93-f71247ce6a9e` · Tenant: `https://automation-test.dev.cidaas.eu`

### 2) jwksUri
1. Actions → **wif-jwks-uri** → **Run workflow**
2. Expect `HTTP 200` + `RESULT: PASS`
3. Admin UI: TI `https://wif-uri-qc-09011f2b.example.com` shows **jwksUri** =
   `https://raw.githubusercontent.com/widas-idp-test/wif-kube-nightly-qa/main/jwks/automation-uri-jwks.json`
   (and **no** reliance on OIDC discovery for that fake issuer)

App: `27d6d1bb-f4a3-419a-982c-2c9693b8593a`

### 3) Uploaded JWKS
1. Actions → **wif-jwks-uploaded** → **Run workflow**
2. Expect `HTTP 200` + `RESULT: PASS`
3. Admin UI: TI `https://wif-up-qc-09011f2b.example.com` shows **uploaded/inline jwks** with kid `up-09011f2b` (no jwksUri needed)

App: `06ea87b2-bd24-4227-9b35-49acaae8872a`

---

## Why discovery felt different
GitHub can mint the JWT for you (OIDC).  
For **jwksUri** / **uploaded**, cidaas still verifies the JWT the same way, but **you** (or the workflow) must sign it with the private key that matches the TI’s public JWKS.

## kube-nightly (unchanged)
- Workflow: **wif-kube-nightly**
- App: `949cd613-2cc3-429d-933e-b228f3de6e5a`
