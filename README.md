# wif-kube-nightly-qa

WIF jwt-bearer QA (GitHub Actions OIDC → cidaas).

## automation (primary for current QA)
- Tenant: `https://automation-test.dev.cidaas.eu`
- App: `wif-github-actions-qa-automation` (`d8a6b8eb-ffee-40de-8f93-f71247ce6a9e`)
- Workflow: `.github/workflows/wif-automation.yml`
- Binding: `repository=widas-idp-test/wif-kube-nightly-qa` + `ref=refs/heads/main`

## kube-nightly (existing)
- Tenant: `https://kube-nightlybuild-dev.cidaas.de`
- App: `wif-github-actions-qa` (`949cd613-2cc3-429d-933e-b228f3de6e5a`)
- Workflow: `.github/workflows/wif-kube-nightly.yml`

Run via Actions → select workflow → Run workflow on `main`.
