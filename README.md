# Caddy Self Docker

Custom Caddy images published to GitHub Container Registry.

## Images

| Image | Plugins | Command |
| --- | --- | --- |
| `ghcr.io/<owner>/caddy` | Cloudflare DNS | Default Caddy |
| `ghcr.io/<owner>/caddy-docker` | Cloudflare DNS, caddy-docker-proxy | `caddy docker-proxy` |

Images are built for `linux/amd64` and `linux/arm64`.

## Publishing

Pull requests run smoke tests only.

Pushes to `main` that change a Dockerfile run smoke tests, read the Caddy
version from both Dockerfiles, and create a matching Git tag when missing.
The workflow then publishes both images tagged with the Caddy version and
`latest`.

## Dependency Updates

Renovate tracks Caddy base images, GitHub Actions, and the `xcaddy` plugin
versions in `renovate.json`. Install the Renovate GitHub App on the repository
to enable its pull requests.

## Example

```yaml
services:
  caddy:
    image: ghcr.io/<owner>/caddy-docker:<tag>
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      CF_API_TOKEN: ${CF_API_TOKEN}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - caddy_data:/data
      - caddy_config:/config

volumes:
  caddy_data:
  caddy_config:
```
