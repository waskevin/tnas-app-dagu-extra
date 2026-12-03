# Dagu for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/dagucloud/dagu
- Image: `ghcr.io/dagucloud/dagu:2.18.1`
- Container port: 8080
- Persistent data: `./app-data:/var/lib/dagu`
- Startup: the official image initializes its runtime user and starts `dagu start-all`; do not force a Compose `user:` override.
- Security: no privileged mode, host network, Docker Socket, or sensitive host-directory mount is used. Set up the built-in admin account through the first-run web flow.
- Real NAS evidence: `publish/extra100-dagu-runtime-20261203e.json`
- Submission status: offline_only_not_submitted
