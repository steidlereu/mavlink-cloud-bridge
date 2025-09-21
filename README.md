# mavlink-cloud-bridge

🚀 **Secure MAVLink Telemetry over the Internet**  

Secure bridge for streaming MAVLink telemetry from Pixhawk (or any MAVLink-enabled autopilot) to QGroundControl over the internet – via SSH tunnel and ngrok

## ✨ Features
- 🔐 Secure tunneling via **SSH** and **ngrok Tunnel**
- 📡 Stream **MAVLink telemetry** safely from remote drones to QGroundControl
- 🛡️ Hardened setup: no raw ports exposed to the internet
- ⚙️ **Ansible automation** for one-command deployment
- 🌍 Works with Pixhawk, ArduPilot, PX4, and any MAVLink device

## 🏗️ Architecture

[ Pixhawk ] ⇄ MAVLink ⇄ [ Raspberry Pi Companion ]
| |
| (mavlink-router)
| |
| [ Secure Tunnel ]
| (SSH / VPN / ngrok / Cloudflare)
| |
v v
[ QGroundControl on Mac/PC ]


## 🚀 Quickstart

```bash

ssh-keygen -t ed25519 -C "pi@raspberrypi.local" -f ~/.ssh/raspberrypi_ed25519

sudo apt update && sudo apt install -y ansible
ansible-galaxy collection install community.general

MAVLink Telemetry per TCP: tcp://<pi-ip>:5760

ngrok SSH Tunnel: journalctl -u ngrok-ssh -f zeigt die öffentliche TCP-Adresse nach Start an
(oder systemctl status ngrok-ssh).

```bash
# 1) Collection für den dotenv-Lookup installieren
ansible-galaxy collection install community.general

# 2) .env anlegen (siehe Beispiel oben)

# 3) Playbook starten
ansible-playbook -i inventory.ini playbook.yml