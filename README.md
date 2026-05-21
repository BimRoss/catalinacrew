# catalinacrew

One-page lander for **Catalina Crew™** at https://catalinacrew.makeacompany.ai.

A lightweight static page (no framework, no build step) showcasing the brand, offerings (ferry, charters, eFoil lessons, marine services), the foundation, and contact info.

## Stack

- `index.html` — the page (vanilla HTML/CSS, Google Fonts: Bebas Neue + Inter).
- `Dockerfile` — `nginx:1.27-alpine` + the file.
- `.github/workflows/build.yml` — builds + pushes `geeemoney/catalinacrew:<version>` to Docker Hub on tag.
- Cluster manifests live in [`BimRoss/rancher-admin`](https://github.com/BimRoss/rancher-admin) under `admin/apps/catalinacrew/`.

## Releasing

```sh
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
# bump the image tag in rancher-admin/admin/apps/catalinacrew/deployment.yaml via PR
```
