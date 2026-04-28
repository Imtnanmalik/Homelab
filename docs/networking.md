# Networking and Remote Access

The network architecture is designed to support both reliable local area access and secure, zero-trust remote connectivity.

## IP Addressing and DNS
- **Local Access:** The server operates on a DHCP-assigned static lease (`192.168.x.x`) via the primary ethernet interface (`enp3s0`).
- **DNS Configuration:** Managed via Netplan, utilizing standard public resolvers (1.1.1.1, 8.8.8.8) for reliable upstream resolution.

## Remote Access 
External access is handled exclusively through Tailscale, establishing a WireGuard-backed mesh VPN. 
- The server is assigned a static Tailscale IP (`100.x.x.x`).
- This allows secure SSH and Web UI administration from any external network without requiring port forwarding on the local router or exposing the server directly to the public internet.