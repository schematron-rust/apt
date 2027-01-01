# schematron APT Repository

Official Debian/Ubuntu APT repository for **schematron** (latest: `0.29.1`).

## Installation

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://schematron-rust.github.io/apt/schematron.asc | sudo tee /etc/apt/keyrings/schematron.asc >/dev/null
sudo chmod 644 /etc/apt/keyrings/schematron.asc

cat <<SOURCES | sudo tee /etc/apt/sources.list.d/schematron.sources >/dev/null
Types: deb
URIs: https://schematron-rust.github.io/apt
Suites: ./
Signed-By: /etc/apt/keyrings/schematron.asc
SOURCES

sudo apt update
sudo apt install schematron
```

## Available Packages

- [schematron_0.27.0_amd64.deb](https://schematron-rust.github.io/apt/schematron_0.27.0_amd64.deb)
- [schematron_0.27.0_arm64.deb](https://schematron-rust.github.io/apt/schematron_0.27.0_arm64.deb)
- [schematron_0.28.0_amd64.deb](https://schematron-rust.github.io/apt/schematron_0.28.0_amd64.deb)
- [schematron_0.28.0_arm64.deb](https://schematron-rust.github.io/apt/schematron_0.28.0_arm64.deb)
- [schematron_0.29.0_amd64.deb](https://schematron-rust.github.io/apt/schematron_0.29.0_amd64.deb)
- [schematron_0.29.0_arm64.deb](https://schematron-rust.github.io/apt/schematron_0.29.0_arm64.deb)
- [schematron_0.29.1_amd64.deb](https://schematron-rust.github.io/apt/schematron_0.29.1_amd64.deb)
- [schematron_0.29.1_arm64.deb](https://schematron-rust.github.io/apt/schematron_0.29.1_arm64.deb)

