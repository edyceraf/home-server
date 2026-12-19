# 🏠 home-server

My self-hosted environment: an old laptop that runs the **staging and UAT environments** of a web app I'm building, plus a personal AI memory service, with automatic deployments from GitHub and **no inbound ports open** on my home network.

> The app's source and real hostnames are kept private. This repo documents the architecture and the decisions behind it.

## Architecture

```mermaid
flowchart LR
  dev(["git push / merge"]) --> gha["GitHub Actions<br/>build image"]
  gha -->|push| ghcr[("GHCR<br/>container registry")]
  gha -->|deploy job| runner

  subgraph LAPTOP["Old laptop · Ubuntu 24.04 · 4 GB RAM"]
    runner["Self-hosted runner<br/>(systemd service)"]
    cf["cloudflared<br/>(outbound tunnel)"]
    edge["Caddy edge proxy<br/>127.0.0.1:80 only"]
    subgraph STG["staging"]
      s_web["web"] --- s_api["api"] --- s_db[("PostgreSQL")]
    end
    subgraph UAT["uat"]
      u_web["web"] --- u_api["api"] --- u_db[("PostgreSQL")]
    end
    mcp["AI memory service<br/>(MCP server)"]
  end

  user(["Testers"]) -->|HTTPS + basic auth| cloudflare["Cloudflare"]
  cloudflare --> cf --> edge
  edge --> s_web
  edge --> u_web
  runner -->|docker compose pull / up| STG
  runner -->|docker compose pull / up| UAT
  admin(["Me"]) -->|SSH over Tailscale| LAPTOP
```

## How a change reaches the server

1. A pull request is merged into `staging` or `uat`.
2. GitHub Actions builds the container image once per commit tree and pushes it to GHCR, then promotes it to the environment tag.
3. A `deploy` job runs on the **self-hosted runner** on the laptop. It copies only the compose files and deploy scripts into that environment's folder and runs the deploy script, which pulls the new image and restarts the stack.
4. Secrets (`.env`) live only on the server and are **never touched by CI**.
5. Production is **not** deployed automatically: it is a manual, deliberate step.

## Design choices

| Choice | Why |
|---|---|
| **Cloudflare Tunnel** instead of port forwarding | The laptop only makes outbound connections. Nothing on my home network listens to the internet, and TLS is handled at Cloudflare. |
| **Edge proxy bound to `127.0.0.1:80`** | Even on my LAN, the apps are only reachable through the tunnel. |
| **SSH over Tailscale only** | No SSH port exposed anywhere. |
| **Basic auth on staging and UAT** | Test environments are not meant to be public. |
| **Memory limit on every container** | Two full environments must fit in 4 GB of RAM without one starving the other. |
| **Daily `pg_dump` with 7-day retention** | A small backup container dumps each database once a day and prunes old dumps. |
| **Self-hosted runner only on a private repo** | The runner user is in the `docker` group, which is effectively root. That is acceptable for a private repo I control; it would be removed before the repo ever went public. |

## Previously (2025 – 2026)

Before this setup I ran a larger learning lab, which I have since decommissioned:

- **Kubernetes:** RKE2 cluster managed with Rancher
- **Observability:** Prometheus, Grafana, Loki and Promtail
- **Secrets & identity:** OpenBao (Vault-compatible), Zitadel
- **Platform:** Harbor registry, GitLab and Jenkins CI, Nextcloud
- **Security:** Wazuh and Falco

What I learned there became my [Observability tutorial](https://github.com/edyceraf/Observability-tutorial).

## Next

- Ship this laptop's own metrics and logs (node-exporter + Grafana Alloy) to Grafana, with alerts for disk, memory and failed backups
- Copy backups off the machine (object storage), and test a restore
