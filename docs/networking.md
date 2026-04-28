# Networking and Remote Access

The network architecture is designed to support both reliable local area access and secure, zero-trust remote connectivity.

## IP Addressing and DNS
- **Local Access:** The server operates on a DHCP-assigned static lease (`192.168.x.x`) via the primary ethernet interface.
- **DNS Configuration:** Managed via OS-level network configuration, utilizing standard public resolvers for reliable upstream resolution.

## Remote Access 
External access is handled exclusively through Tailscale, establishing an encrypted mesh VPN. 
- The server is assigned a static Tailscale IP (`100.x.x.x`).
- This allows secure SSH and Web UI administration from any external network without requiring port forwarding on the local router or exposing the server directly to the public internet.