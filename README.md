# Codex Container

A Docker container with the OpenAI Codex CLI pre-installed and ready to use.

This project follows the same pattern as the other agent containers: run the CLI in an isolated environment with persistent config storage and your local workspace mounted at `/workspace`.

## Quick Start

### Using the Helper Script (Recommended)

```bash
# Download and install
curl -o ~/.local/bin/codex-container https://raw.githubusercontent.com/nezhar/codex-container/main/bin/codex-container
chmod +x ~/.local/bin/codex-container

# Run Codex
codex-container
```

Make sure `~/.local/bin` is in your PATH, or install system-wide with `sudo`:

```bash
sudo curl -o /usr/local/bin/codex-container https://raw.githubusercontent.com/nezhar/codex-container/main/bin/codex-container
sudo chmod +x /usr/local/bin/codex-container
```

### Using Docker Directly

```bash
docker run --rm -it \
  -v "$(pwd):/workspace" \
  -v "$HOME/.config/codex-container:/config" \
  -e "HOME=/config" \
  nezhar/codex-cli:latest
```

## Helper Script Options

```bash
codex-container --help
codex-container --pull
codex-container --shell
codex-container "analyze the code"
codex-container --proxy
codex-container --proxy-all
codex-container --target-api-url https://api.openai.com
codex-container --datasette
codex-container --version
codex-container -- --config /config/.codex/config.toml
```

## Configuration

Codex stores user settings under `~/.codex`. The helper script mounts `~/.config/codex-container` to `/config` and sets `HOME=/config`, so Codex settings and auth are persisted at `/config/.codex` inside the container.

If you need to pass Codex CLI flags that conflict with the helper script (for example `--config`), use `--`:

```bash
codex-container -- --config /config/.codex/config.toml
```

## Optional API Logging

Enable API logging through a reverse proxy and store requests/responses in SQLite:

```bash
codex-container --proxy
```

By default, reverse proxy mode targets `https://api.openai.com` and sets
`OPENAI_BASE_URL` inside the CLI container to `http://codex-proxy:8080/v1`.

Override either side if needed:

```bash
codex-container --proxy \
  --target-api-url https://api.openai.com \
  --proxy-base-url http://codex-proxy:8080/v1
```

Logs are stored at:

```
~/.config/codex-container/proxy/logs.db
```

To explore logs in a web UI, start Datasette:

```bash
codex-container --datasette
```

Datasette is available at `http://localhost:8001`.

To intercept all outbound traffic with classic forward proxying:

```bash
codex-container --proxy-all
```

Note: `codex login` runs without proxying even if `--proxy` is set, because
the auth device flow hits a separate endpoint.

Proxy-related environment variables:

```
CODEX_PROXY_DATA
CODEX_PROXY_MODE
CODEX_TARGET_API_URL
CODEX_PROXY_BASE_URL
CODEX_PROXY_PORT
CODEX_DATASETTE_PORT
CODEX_PROXY_IMAGE
CODEX_DATASETTE_IMAGE
```

## Build Locally

```bash
docker compose build
```

## Shell Completion

```bash
mkdir -p ~/.local/share/bash-completion/completions
cp completions/codex-container ~/.local/share/bash-completion/completions/
```

## Related Projects

- `copilot-container`
- `opencode-container`
- `claude-container`
- `devstral-container`
- `gemini-container`
