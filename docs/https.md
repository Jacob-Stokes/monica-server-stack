# HTTPS

By default Monica and the MCP server listen on this machine only: Monica on `127.0.0.1:8080` and the MCP server on `127.0.0.1:7011` (`MONICA_BIND` and `MCP_BIND` in `.env`). From elsewhere, an SSH tunnel reaches them:

```bash
ssh -L 8080:127.0.0.1:8080 -L 7011:127.0.0.1:7011 user@server
```

For a real address, choose in the installer, or later with `monica-stack address`. Each option puts Monica at the domain's root and the MCP server at `/mcp` on the same domain.

The installer first checks what the machine already has (something listening on ports 80/443, Tailscale, cloudflared) and suggests using it rather than running a second one. Options 2–4 add a container to the stack; 5–7 use what's there.

| | Option | Needs | Address |
|---|---|---|---|
| 1 | This machine only | — | `http://localhost:8080` |
| 2 | Caddy, run by the stack | A domain pointing at the server, ports 80 and 443 free | `https://<domain>`, with a Let's Encrypt certificate |
| 3 | Tailscale, as its own machine | A Tailscale auth key | `https://<name>.<tailnet>.ts.net`, private to the tailnet |
| 4 | A Cloudflare Tunnel, run by the stack | A domain on Cloudflare and a tunnel token | `https://<domain>`, no open ports |
| 5 | This machine's Tailscale | The machine already on a tailnet | `https://<machine>.<tailnet>.ts.net[:port]` via `tailscale serve`, or `http://<tailscale IP>:8080` |
| 6 | This machine's Cloudflare Tunnel | cloudflared already running | `https://<hostname>`: two routes to add, shown |
| 7 | This machine's reverse proxy | Caddy, nginx, Traefik… already running | Its domain: a config snippet, shown |

The installer sets `COMPOSE_PROFILES` (which of `caddy`, `tailscale` or `cloudflare` starts) and `APP_URL`. Monica builds its links from `APP_URL`, so it has to match the address people use.

## Caddy

Set `COMPOSE_PROFILES=caddy`, `DOMAIN` and `ACME_EMAIL`, and `APP_URL=https://<domain>`. Caddy gets and renews the certificate; its configuration is `config/Caddyfile`.

## This machine's Tailscale

For a machine already on a tailnet. With `tailscale serve` (the default), Monica and the MCP server stay on `127.0.0.1` and Tailscale serves them with a certificate at `https://<machine>.<tailnet>.ts.net`, on port 443 or, if something else is served there, the next free port from 10443 (the MCP server's `/mcp` and its OAuth metadata path included). Without it, they listen on the machine's Tailscale address. `APP_URL` is set to match. `monica-stack uninstall`, or choosing another address, removes the serve routes it added.

## This machine's Cloudflare Tunnel, or its reverse proxy

No second tunnel or proxy: the installer shows what to add (cloudflared ingress rules, or a Caddy, nginx or generic snippet for what it found on ports 80/443) and saves it in `data/proxy-example.txt`.

## Tailscale, as its own machine

Set `COMPOSE_PROFILES=tailscale`, `TS_AUTHKEY` (admin console → Settings → Keys) and optionally `TS_HOSTNAME` (default `monica`). The installer reads the machine's tailnet name once it has joined and sets `APP_URL` to it. HTTPS must be enabled for the tailnet (admin console → DNS → HTTPS Certificates). The routes are in `config/ts-serve.json`.

## Cloudflare Tunnel

Set `COMPOSE_PROFILES=cloudflare` and `CF_TUNNEL_TOKEN` (Zero Trust → Networks → Tunnels), and `APP_URL=https://<hostname>`. The tunnel's public hostname routes are set in Cloudflare: `/mcp*` to `http://monica-mcp:8080`, and everything else to `http://monica:80`.

## An existing reverse proxy

Point it at `MONICA_BIND` for Monica and at `MCP_BIND` for `/mcp` and `/.well-known/oauth-protected-resource`, and set `APP_URL` to its address. For example, with Caddy:

```
monica.example.com {
	@mcp path /mcp /mcp/* /.well-known/oauth-protected-resource
	reverse_proxy @mcp 127.0.0.1:7011
	reverse_proxy 127.0.0.1:8080
}
```
