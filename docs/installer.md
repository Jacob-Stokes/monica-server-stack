# Installer

```bash
git clone https://github.com/Jacob-Stokes/monica-server-stack.git
cd monica-server-stack
./install.sh
```

Requires Linux with Docker and Compose 2.24 or newer, `openssl` and `curl`, run as a user that can use Docker. Putting the `monica-stack` command on the PATH needs root.

![Monica installer preview](https://raw.githubusercontent.com/Jacob-Stokes/monica-server-stack/main/assets/installer-preview.gif)

Keep the final credentials screen out of recordings. It shows the generated account password when one was requested.

## What it asks

1. **The account**: email (the login), name, and password. A blank password generates one, shown once at the end.
2. **Timezone and currency**, guessed from the server, for the account's settings.
3. **The address**. It first looks at what the machine already has (something on ports 80/443, Tailscale, cloudflared) and suggests using that rather than running a second one. See [HTTPS](https.md).
4. **Email**, optional: an SMTP server for reminders. Without it, reminders are only logged.

It then writes `.env` (secrets generated), downloads the images, builds the MCP server, runs `docker compose up -d`, and waits for the [setup container](how-it-works.md#the-setup-container) to create the account and the API token. The password is cleared from `.env` once the account exists.

At the end it prints Monica's address, the login, the MCP endpoint and the start of its bearer token, and offers to put a `monica-stack` command on the PATH (`/usr/local/bin`).

Running `./install.sh` again on an existing install repairs it: missing secrets are generated, nothing that's set is changed, and the account isn't asked for again.

## Without questions

For scripts and CI, `--yes` takes defaults for anything not given as an option:

```bash
export MONICA_PW='a-long-password'
./monica-stack install --yes \
  --email ada@example.com --name "Ada Lovelace" --password-env MONICA_PW \
  --tz Europe/London --currency GBP --https none
```

| Option | For |
|---|---|
| `--email`, `--name` | The account |
| `--prefix PREFIX\|none` | The container-name prefix (first install only; default `mss-`) |
| `--password-env VAR` | The account's password, from an environment variable (never on the command line) |
| `--tz`, `--currency` | The account's timezone and currency |
| `--https none\|caddy\|tailscale\|cloudflare` | The address, run by the stack |
| `--https host-tailscale\|host-cloudflare\|proxy` | The address, through what's already on the machine (`--tailscale-serve yes\|no` for host-tailscale) |
| `--domain`, `--acme-email` | Caddy, and the Cloudflare Tunnel's hostname |
| `--url` | The public URL, behind an existing reverse proxy |
| `--ts-hostname` | The machine name on the tailnet |

Secrets for HTTPS come from the environment: `TS_AUTHKEY` for Tailscale, `CF_TUNNEL_TOKEN` for a Cloudflare Tunnel.

## Container names

Every container name starts with a prefix, `mss-` by default (`mss-monica`, `mss-monica-db`, `mss-monica-mcp`), so the stack's names don't collide with anything else on the machine. A first install asks for it: Enter keeps `mss-`, another value replaces it, and `none` drops it for the bare names. Scripted installs take `--prefix`. The prefix is saved as `INSTANCE_PREFIX` in `.env` and can't be changed after install. Installs from before the default keep their bare names.

## Running a second copy

Give it different `MONICA_BIND` and `MCP_BIND` in its `.env` before installing, and its own prefix when the installer asks (e.g. `mss2-`):

```bash
cp .env.example .env
sed -i 's/^MONICA_BIND=.*/MONICA_BIND=127.0.0.1:8180/; s/^MCP_BIND=.*/MCP_BIND=127.0.0.1:7111/' .env
./install.sh
```

Its containers get the prefix, and its command is `monica-stack-mss2`.
