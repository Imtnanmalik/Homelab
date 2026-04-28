# Security and Operations

## Access Control
- **SSH Protocol:** Standard OpenSSH server operating on port 22.
- **Network Perimeter:** Public-facing ports are closed at the router level. All remote administration and service access is funneled through the Tailscale mesh VPN, effectively shielding the system from automated port scanning and brute-force attacks.

## Maintenance Strategy
- **System Updates:** Routine patching of Ubuntu base packages and APT repositories.
- **Container Management:** Periodic updates of Docker Compose stacks and base images.
- **Data Protection:** Persistent data and backups are isolated to a separate physical drive from the OS, ensuring data integrity in the event of an OS-level failure.