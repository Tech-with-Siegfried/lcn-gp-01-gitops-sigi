# ${{ values.name }} 

Keep track of BeanScale's roasting batches.

https://roast-log.i.learncloudnative.eu

## Development

```bash
go test ./...
docker build -t roast-log .
docker run --rm -p 8080:8080 roast-log
```

Open http://localhost:8080.

## Authentication

The page logs people in with Keycloak (realm `beanscale`, client `roast-log`) in the browser,
using the Authorization Code flow with PKCE. The service verifies the access token's signature
offline against the realm's public key; it never calls Keycloak.

The `WebApplication` sets `OIDC_ISSUER` and `OIDC_PUBLIC_KEY`, `deploy/serviceidentity.yaml`
creates the public Keycloak client.

## Deployment

`deploy/` is synced by Argo CD into the namespace `roast-log` (Application in the GitOps repo).
CI pushes `ghcr.io/beanscale/roast-log:main` on every push to `main`; release-please creates
release PRs, and every release adds an image tagged with its version.
