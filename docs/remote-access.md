# Remote Access

**Goal:** let family and off-network users reach the media library securely, without exposing open ports on the host network.

**Approach:** Cloudflare Tunnel (`cloudflared`) on the host creates an outbound-only connection to Cloudflare's edge; the Jellyfin web interface is reachable through a tunnel hostname.

**Maintenance notes**
- Tunnel configured as a service so it survives reboots.
- Access is scoped to the media interface; the rest of the host stays private.
