# openclaw-docker

Deploy OpenClaw in minutes using Docker Compose with pre-built GHCR images.

## What is included?

| Name | Description | Docker image |
|------|-------------|--------------|
| **OpenClaw Gateway** | The main gateway service for AI agent operations | `ghcr.io/openclaw/openclaw:latest` |
| **OpenClaw CLI** | Interactive CLI for configuration and management | `ghcr.io/openclaw/openclaw:latest` |

## Prerequisites

- Docker Engine 20.10+ with Docker Compose v2
- For secure LAN/public access: `openssl` (or `python3`) to generate auth tokens

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/openclaw/openclaw-docker.git
cd openclaw-docker
```

### 2. Create environment file

```bash
cp .env.example .env
```

### 3. Generate a secure token

```bash
# Generate a random token and add it to .env
openssl rand -hex 32
```

Edit `.env` and replace `change-me-to-a-secure-token...` with your generated token:

```bash
OPENCLAW_GATEWAY_TOKEN=your-generated-token-here
```

### 4. Pull and start

```bash
docker compose pull
docker compose up -d
```

### 5. Initialize OpenClaw

```bash
docker compose run --rm openclaw-cli onboard --no-install-daemon
```

When prompted:
- Gateway bind: `lan`
- Gateway auth: `token`
- Gateway token: paste your token from `.env`
- Tailscale exposure: `Off`
- Install Gateway daemon: `No`

### 6. Verify

```bash
# Check logs
docker compose logs -f

# Test health endpoint with your token
docker compose exec openclaw-gateway node openclaw.mjs health --token "your-token"
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENCLAW_GATEWAY_TOKEN` | *required* | Auth token for LAN/public binds |
| `OPENCLAW_IMAGE` | `ghcr.io/openclaw/openclaw:latest` | Docker image to use |
| `OPENCLAW_GATEWAY_BIND` | `lan` | Bind mode: `lan`, `public`, or `localhost` |
| `OPENCLAW_GATEWAY_PORT` | `18789` | Gateway port |
| `OPENCLAW_BRIDGE_PORT` | `18790` | Bridge port for MCP |

### Bind Modes

- **`localhost`**: Listen on `127.0.0.1` only. No authentication required.
- **`lan`**: Listen on all LAN interfaces. Token authentication required.
- **`public`**: Listen on all interfaces (including WAN). Token authentication required.

### Using Specific Versions

To use a specific version instead of `latest`:

```bash
# In .env
OPENCLAW_IMAGE=ghcr.io/openclaw/openclaw:v2026.2.9
```

Available versions are tagged as `v*` in GHCR.

## Persistent Data

Configuration and workspace data are stored in named Docker volumes:

- `openclaw-config`: OpenClaw configuration directory
- `openclaw-workspace`: Agent workspace directory

To backup:

```bash
docker run --rm -v openclaw-config:/data -v $(pwd):/backup alpine tar czf /backup/openclaw-config-backup.tar.gz -C /data .
docker run --rm -v openclaw-workspace:/data -v $(pwd):/backup alpine tar czf /backup/openclaw-workspace-backup.tar.gz -C /data .
```

To restore:

```bash
docker run --rm -v openclaw-config:/data -v $(pwd):/backup alpine tar xzf /backup/openclaw-config-backup.tar.gz -C /data
docker run --rm -v openclaw-workspace:/data -v $(pwd):/backup alpine tar xzf /backup/openclaw-workspace-backup.tar.gz -C /data
```

## Reverse Proxy (Optional)

This stack does not include a reverse proxy. You can bring your own:

### Caddy

```
openclaw.example.com {
    reverse_proxy localhost:18789
}
```

### Nginx

```nginx
location / {
    proxy_pass http://localhost:18789;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

### Cloudflare Tunnel

```bash
cloudflared tunnel --url http://localhost:18789
```

## Troubleshooting

### View logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f openclaw-gateway
docker compose logs -f openclaw-cli
```

### Restart services

```bash
docker compose restart
```

### Reset everything

```bash
docker compose down -v
rm -rf ~/.openclaw
```

Then re-run the Quick Start steps.

### Port already in use

Change the ports in `.env`:

```bash
OPENCLAW_GATEWAY_PORT=18789
OPENCLAW_BRIDGE_PORT=18790
```

## Systemd Integration

To run OpenClaw as a system service that starts on boot:

```bash
# Copy and customize the service template
cp openclaw-docker.service.template openclaw-docker.service

# Edit WorkingDirectory if you installed somewhere other than /usr/local/openclaw-docker
# Edit ExecStart/ExecStop paths if your docker compose is not at /usr/local/bin/docker compose

# Enable and start
systemctl enable $(pwd)/openclaw-docker.service
systemctl start openclaw-docker.service
```

## Updating

To update to the latest version:

```bash
git pull
docker compose pull
docker compose up -d
```

To update to a specific version:

1. Update `.env`: `OPENCLAW_IMAGE=ghcr.io/openclaw/openclaw:vX.Y.Z`
2. Run: `docker compose up -d`

## Multi-Architecture Support

The OpenClaw GHCR images support:

- `amd64` (Intel/AMD x86_64)
- `arm64` (ARM64/AArch64)

## CLI Usage

Run commands using the CLI service:

```bash
# Show version
docker compose run --rm openclaw-cli --version

# List channels
docker compose run --rm openclaw-cli channels list

# Add a Telegram channel
docker compose run --rm openclaw-cli channels add --channel telegram --token YOUR_BOT_TOKEN

# WhatsApp login (shows QR code)
docker compose run --rm openclaw-cli channels login
```

For more commands:

```bash
docker compose run --rm openclaw-cli --help
```

## License

This repository follows the same license as the main OpenClaw project.

## Links

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [OpenClaw Main Repository](https://github.com/openclaw/openclaw)
- [Issue Tracker](https://github.com/openclaw/openclaw/issues)
