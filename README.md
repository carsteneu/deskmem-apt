# deskmem APT Repository

Signed Debian/Ubuntu (`amd64`) package repository for `deskmem`.

- Signing key fingerprint: `ECE40FC13C243DB59A6516E81AD177AEC97046D4`

## One-time setup

```bash
curl -fsSL https://carsteneu.github.io/deskmem-apt/deskmem-archive-keyring_latest_all.deb -o /tmp/deskmem-archive-keyring.deb
sudo apt install /tmp/deskmem-archive-keyring.deb
sudo apt update && sudo apt install deskmem
```
