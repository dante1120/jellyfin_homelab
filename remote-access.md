# Remote Access

**Goal:** let family and off-network users reach the media library securely, without exposing open ports on the host network.

**Approach:** Cloudflare Tunnel (`cloudflared`) on the host creates an outbound-only connection to Cloudflare's edge; the Jellyfin web interface is reachable through a tunnel hostname. No port forwarding required.

**Why not plain port forwarding or a VPN:**
- Port forwarding exposes host ports to the broader internet; a tunnel keeps them closed.
- A VPN encrypts traffic but does not, by itself, provide remote access to a specific service on a private network without additional configuration.

**Maintenance notes**
- Tunnel configured as a service so it survives reboots.
- Access is scoped to the media interface; the rest of the host stays private.
- [Optional: add your actual tunnel hostname / access method here, sanitized of account identifiers.]
