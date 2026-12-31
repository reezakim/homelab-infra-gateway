# 🏠 homelab-infra-gateway

> **A hardened, resource-conscious network gateway stack for self-hosted homelab environments.**
> Route internal services cleanly over a shared Docker bridge network, resolve private `*.home.arpa` domains via Tailscale Split DNS, and keep admin surfaces off `0.0.0.0`.

[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Nginx Proxy Manager](https://img.shields.io/badge/Nginx_Proxy_Manager-v2.14.0-F15833?style=flat-square&logo=nginx&logoColor=white)](https://nginxproxymanager.com/)
[![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-v1.0.1-68BC71?style=flat-square&logo=adguard&logoColor=white)](https://adguard.com/en/adguard-home/overview.html)
[![Self-Hosted](https://img.shields.io/badge/Self--Hosted-Ready-blueviolet?style=flat-square)]()

---

## 📖 Overview

This repository provides the **foundational ingress and internal DNS gateway** for a self-hosted homelab VM. It is engineered for predictable operation on resource-constrained hosts (e.g., 4 GB RAM / 2 vCPU) while remaining cleanly isolated from downstream application stacks.

| Component | Image | Role |
| :--- | :--- | :--- |
| **Nginx Proxy Manager (NPM)** | `jc21/nginx-proxy-manager:2.14.0` | Reverse proxy with a web UI for TLS termination, host-based routing, WebSocket proxying, and access control across containers attached to `gateway_net`. |
| **AdGuard Home** | `adguard/adguardhome:v1.0.1` | Internal DNS resolver providing network-level ad/tracker filtering and wildcard DNS rewrites (`*.home.arpa`) over Tailscale Split DNS. |

Together, they form a lightweight, auditable control plane that lets you reach internal web apps and self-hosted tools by domain name over a private VPN—without exposing admin ports to the public internet or conflicting with existing host services.

---

## 🗺️ Network Architecture

Inbound HTTP/HTTPS requests enter through **Nginx Proxy Manager** and are routed over the shared `gateway_net` bridge network to downstream containers or host-bound services. Private DNS queries for `*.home.arpa` are routed by **Tailscale Split DNS** to **AdGuard Home**, which rewrites them to the host's Tailscale IP.

![Network Architecture](assets/architecture-diagram.png)

```text
[Phone / Laptop via Tailscale]
        │
        ├─ 1. DNS Query (*.home.arpa) ──► AdGuard Home (TAILSCALE_IP:53)
        │                                  └─ Wildcard DNS Rewrite -> TAILSCALE_IP
        │
        └─ 2. HTTP/HTTPS Request ───────► Nginx Proxy Manager (TAILSCALE_IP:80/443)
                                           ├─ app.home.arpa     ──► Web App Container (gateway_net)
                                           ├─ ai.home.arpa      ──► Self-Hosted AI Tool (WebSockets)
                                           └─ adguard.home.arpa ──► AdGuard Home Admin UI
```

---

## ✅ Prerequisites

Before deploying, make sure your host machine meets the following requirements:

- **OS:** Modern Linux distribution (Debian 12 or Ubuntu 22.04+ LTS recommended).
- **Runtime:** Docker Engine `>= 24.x` and Docker Compose Plugin `>= 2.x`.
- **Privileges:** Non-root user with `sudo` access and membership in the `docker` group.
- **Private Network:** [Tailscale](https://tailscale.com/) installed and authenticated on the host VM and client devices (recommended for private ingress and Split DNS).

### 🔌 Port & Environment Reference

All bind interfaces and the AdGuard UI port are parameterized via `.env` (see `.env.example`):

| Service | Host Binding | Container Port | Protocol | Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **NPM HTTP** | `${TAILSCALE_IP}:80` | `80` | TCP | Reverse proxy HTTP ingress. |
| **NPM HTTPS** | `${TAILSCALE_IP}:443` | `443` | TCP | Reverse proxy HTTPS/TLS ingress. |
| **NPM Admin UI** | `${ADMIN_BIND_IP}:81` | `81` | TCP | Nginx Proxy Manager admin dashboard (private interface only). |
| **AdGuard DNS** | `${TAILSCALE_IP}:53` | `53` | TCP/UDP | Internal DNS resolver & `*.home.arpa` rewrite endpoint. |
| **AdGuard Admin UI** | `${ADMIN_BIND_IP}:${ADGUARD_UI_PORT}` | `80` | TCP | AdGuard Home dashboard after setup (defaults to host port `8085`). |
| **AdGuard Setup** | `${ADMIN_BIND_IP}:3000` | `3000` | TCP | Initial setup wizard (**commented out by default**; enable for first-run only). |

> **Why `ADGUARD_UI_PORT=8085`?**
> Port `8080` is commonly occupied by local development services on shared VMs. Defaulting AdGuard Home's admin UI to `8085` prevents port collisions out of the box.

> **No `systemd-resolved` conflict on Port 53:**
> Because AdGuard Home binds port `53` explicitly to `${TAILSCALE_IP}` rather than `0.0.0.0`, it does **not** collide with Debian/Ubuntu's `systemd-resolved` stub listener (`127.0.0.53:53`). You do **not** need to disable `systemd-resolved` when using Tailscale IP binding.
> *(If you intentionally change `TAILSCALE_IP` to `0.0.0.0` for LAN-wide binding, you must disable `DNSStubListener` in `/etc/systemd/resolved.conf` first.)*

---

## 🚀 Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/reezakim/homelab-infra-gateway.git
cd homelab-infra-gateway
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and populate it with your host VM's Tailscale IPv4 address:

```bash
# Find your host VM's Tailscale IPv4 address
tailscale ip -4

# Create your local .env file (git-ignored)
cp .env.example .env
```

Edit `.env`:

```env
TAILSCALE_IP=100.64.0.1
ADMIN_BIND_IP=100.64.0.1
ADGUARD_UI_PORT=8085
```

> **Note:** Replace `100.64.0.1` with the actual IP returned by `tailscale ip -4`. Keep `ADMIN_BIND_IP` set to your Tailscale IP or `127.0.0.1`—never `0.0.0.0`.

### 3. Enable Initial Setup Port & Launch the Stack

For a brand-new installation, temporarily uncomment the port `3000` line under `adguardhome` in `docker-compose.yml`:

```yaml
      # Enable ONLY during first-time setup wizard, then comment out again:
      - "${ADMIN_BIND_IP:-127.0.0.1}:3000:3000/tcp"
```

Pull the pinned images first (helps separate registry/tag issues from host port conflicts), then start the stack and verify container status:

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f
```

---

## 🛠️ Post-Installation Setup

Once the containers are running, initialize each service through its web interface over your Tailscale IP.

---

### 1 · AdGuard Home — Initial Setup Wizard

AdGuard Home's setup wizard runs on port `3000` during first-run only. After initialization, the admin dashboard is permanently served on `${ADGUARD_UI_PORT}` (default `8085`).

**Open the setup wizard:**

```text
http://<ADMIN_BIND_IP>:3000
```

![AdGuard Setup — Welcome Screen](assets/adguard-setup-1.png)

**Step through the wizard:**

1. **Getting Started** — Review the welcome screen and click **Get Started**.

2. **Admin Web Interface** — Keep the container Web Interface port at **`80`**. Docker Compose maps container port `80` → host port `${ADGUARD_UI_PORT:-8085}`.

   ![AdGuard Setup — Interface Port Configuration](assets/adguard-setup-2.png)

3. **DNS Server** — Keep the listen setting at `All Interfaces:53` inside the container. Host-level isolation is already enforced by Docker's explicit `${TAILSCALE_IP}:53` binding.

   ![AdGuard Setup — DNS Configuration](assets/adguard-setup-3.png)

4. **Authentication** — Create a strong **username** and **password** for the admin account.

   ![AdGuard Setup — Admin Credentials](assets/adguard-setup-4.png)

5. **Configure Your Devices** — Review the summary screen and click **Next**. (Tailscale Split DNS configuration is covered in the next section.)

   ![AdGuard Setup — Configure Your Devices](assets/adguard-setup-5.png)

6. **Finish** — Click **Open Dashboard** to complete the wizard.

   ![AdGuard Setup — Setup Complete](assets/adguard-setup-6.png)

7. **Close Port `3000` Immediately** — Re-comment the `3000:3000/tcp` line in `docker-compose.yml` and recreate the container so the setup port is no longer published:

   ```bash
   docker compose up -d
   ```

Your AdGuard Home admin dashboard is now permanently available at:

```text
http://<ADMIN_BIND_IP>:8085
```

![AdGuard Home — Admin Dashboard](assets/adguard-dashboard.png)

---

### 2 · Nginx Proxy Manager — First-Time Setup

Open the NPM admin dashboard:

```text
http://<ADMIN_BIND_IP>:81
```

On first launch, NPM displays a **Welcome!** setup wizard so you can create your admin account directly.

![NPM — First-Time Setup Wizard](assets/npm-setup-wizard.png)

Fill in your account details and click **Save**:

| Field | Notes |
| :--- | :--- |
| **Full Name** | Display name for your admin profile (e.g., `Admin`). |
| **Email Address** | Login identifier used for future sign-ins. |
| **New Password** | Strong unique password stored in your password manager. |

> **Note:** Modern NPM versions do not ship with active default login credentials—you define your own admin account during first-run setup.

After saving, you will land on the main NPM dashboard, ready to configure Proxy Hosts and TLS certificates.

![NPM — Admin Dashboard](assets/npm-dashboard.png)

---

## 🌐 Tailscale + AdGuard Split DNS (`*.home.arpa`)

Using `.home.arpa` (reserved for residential and homelab networks by [RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)) lets you access every internal service cleanly over Tailscale without memorizing port numbers or conflicting with public domains.

### 1. Add a Wildcard DNS Rewrite in AdGuard Home

1. Open the AdGuard Home dashboard at `http://<ADMIN_BIND_IP>:8085`.
2. Navigate to **Filters → DNS rewrites**.
3. Click **Add DNS rewrite**:
   - **Domain:** `*.home.arpa`
   - **Answer:** `<TAILSCALE_IP>` (your host VM's Tailscale IPv4)
4. Click **Save**. All `*.home.arpa` lookups now resolve to Nginx Proxy Manager.

### 2. Enable Split DNS in Tailscale Admin Console

1. Open the **DNS** tab in the [Tailscale Admin Console](https://login.tailscale.com/admin/dns).
2. Under **Nameservers**, click **Add nameserver → Custom**.
3. Enter your host VM's `<TAILSCALE_IP>`.
4. Enable **Restrict to domain (Split DNS)** and set the domain to `home.arpa`.
5. Save the configuration.

**Why Split DNS?**
Only queries matching `*.home.arpa` are sent to your homelab's AdGuard Home instance. Regular internet DNS traffic continues to use your device's normal resolver, so your phone and laptop stay online even if the homelab VM is shut down or restarting.

---

## 🔗 Connecting Downstream Services (`gateway_net`)

This repository intentionally manages only the gateway layer. Downstream stacks (web applications, APIs, or self-hosted AI tools) live in their own repositories and attach to the shared `gateway_net` bridge network as an external network:

```yaml
services:
  app:
    # ... existing service configuration ...
    networks:
      - default
      - gateway_net

networks:
  gateway_net:
    external: true
```

Once attached, create a **Proxy Host** in Nginx Proxy Manager (`http://<ADMIN_BIND_IP>:81`):

- **Containerized service on `gateway_net`:** Set *Forward Hostname / IP* to the target container's service or container name (e.g., `app-nginx`) and its internal port (e.g., `80`).
- **Host-bound service (e.g., local web UI or API gateway):** Bind the host process to `<TAILSCALE_IP>` (or the Docker bridge gateway) and forward to `<TAILSCALE_IP>:<PORT>` in NPM. Enable **WebSockets Support** for interactive web UIs or streaming endpoints.

---

## ⚙️ Resource & Disk Guardrails

To keep the gateway stable alongside active workloads on a low-RAM VM (such as 4 GB RAM / 2 vCPU), every service enforces explicit runtime limits:

| Guardrail | NPM (`nginx-proxy-manager`) | AdGuard Home (`adguard-home`) | Purpose |
| :--- | :---: | :---: | :--- |
| **Pinned Image Tag** | `jc21/nginx-proxy-manager:2.14.0` | `adguard/adguardhome:v1.0.1` | Prevents silent breaking changes on `docker compose pull`. |
| **Restart Policy** | `unless-stopped` | `unless-stopped` | Automatically recovers after VM reboots or transient crashes. |
| **Memory Limit (`mem_limit`)** | `256m` | `128m` | Caps memory growth and prevents OOM events on small VMs. |
| **Log Rotation (`json-file`)** | `10m` × `3` files | `10m` × `3` files | Bounds Docker container logs to prevent disk exhaustion. |

---

## 🔒 Security & Hardening Notes

### Why Explicit IP Binding Matters (Docker vs. UFW)

On Linux hosts running **UFW**, publishing a container port on `0.0.0.0` (e.g., `81:81`) causes Docker to insert DNAT rules directly into `iptables` (`DOCKER` / `DOCKER-USER`) that **bypass UFW's `INPUT` rules**. Running `sudo ufw deny 81` alone will **not** block external traffic to a port bound on `0.0.0.0`.

This stack prevents unintended exposure at the socket level by binding admin dashboards (`81`, `8085`, `3000`) and DNS (`53`) explicitly to `${ADMIN_BIND_IP}` / `${TAILSCALE_IP}` (falling back to `127.0.0.1` if unset). Verify your active host bindings after deployment:

```bash
sudo ss -tulnp | grep -E ':(53|81|8085)'
```

Confirm that none of the management or DNS sockets listen on `0.0.0.0` or `*:`.

### Additional Hardening Checklist

- **Close the AdGuard setup port (`3000`):** Keep `3000:3000/tcp` commented out in `docker-compose.yml` once initial setup is complete.
- **Keep `.env` out of Git:** `.env` is listed in `.gitignore`—never commit real Tailscale IPs, certificates, or credentials.
- **Use strong, unique admin passwords:** Store both NPM and AdGuard Home credentials in a password manager.
- **Enable TLS for proxied apps:** Terminate HTTPS in NPM for services carrying credentials or tokens.
- **Audit AdGuard Query Logs periodically:** Tune blocklists and allowlist false positives to keep internal services reliable.

---

## 📁 Repository Structure

```text
├── assets/                  # Screenshots and architecture diagrams
│   ├── adguard-dashboard.png
│   ├── adguard-setup-1.png
│   ├── adguard-setup-2.png
│   ├── adguard-setup-3.png
│   ├── adguard-setup-4.png
│   ├── adguard-setup-5.png
│   ├── adguard-setup-6.png
│   ├── architecture-diagram.png
│   ├── npm-dashboard.png
│   └── npm-setup-wizard.png
├── .env.example             # Environment variable template (safe placeholders)
├── .gitignore               # Ignored secrets, persistent volumes, and OS files
├── README.md                # English documentation
└── docker-compose.yml       # Hardened v2 Compose stack definition
```

---

## 🤝 Contributing & Feedback

This repository is maintained as a self-hosted infrastructure stack and portfolio project. Issues, suggestions, and pull requests are welcome.

---

<p align="center">
  Built with deliberate intent. Designed for reliability. Maintained with care.
</p>
