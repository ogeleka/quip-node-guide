# QUIP TESTNET NODE (VPS GUIDE)

This guide shows you how to run a QUIP testnet node on a VPS (CPU mode) using Docker.

---

## OFFICIAL REPOSITORY

https://gitlab.com/quip.network/nodes.quip.network

---

## REQUIREMENTS

* VPS (Ubuntu 22.04 recommended)
* Domain or subdomain
* SSH client (Termius recommended)
* Open ports:

  * 22
  * 80
  * 443
  * 20049

⚠️ NOTE: If nginx or Apache is already running, stop it because QUIP requires ports 80 and 443:

```bash
systemctl stop nginx
```

---

## STEP 1: BUY A VPS

Recommended providers:

* Hetzner
* Contabo
* DigitalOcean

Minimum specs:

* 2 CPU
* 4 GB RAM
* 40 GB storage

---

## STEP 2: GET A DOMAIN / SUBDOMAIN

Example:

```text
quipnode.yourdomain.com
```

Go to your DNS settings and add:

```text
Type: A
Name: quipnode
Value: YOUR_VPS_IP
```

---

## STEP 3: LOGIN TO VPS (TERMIUS)

Download Termius

Add new host:

* Host: VPS IP
* Username: root
* Password: your VPS password

Click connect.

---

## STEP 4: UPDATE SERVER

Run this:

```bash
apt update && apt upgrade -y
```

---

## STEP 5: INSTALL DEPENDENCIES

Run this:

```bash
apt install docker.io docker-compose git ufw openssl -y
```

Enable Docker:

```bash
systemctl enable docker
systemctl start docker
```

---

## STEP 6: OPEN PORTS

Run this:

```bash
ufw allow 22
ufw allow 80
ufw allow 443
ufw allow 20049
ufw enable
```

---

## STEP 7: CLONE QUIP NODE

Run this:

```bash
git clone https://gitlab.com/quip.network/nodes.quip.network.git
cd nodes.quip.network
```

---

## STEP 8: SELECT CPU MODE

Run this:

```bash
cp data/config.cpu.toml data/config.toml
```

---

## STEP 9: GENERATE SECRET

Run this:

```bash
openssl rand -hex 32
```

Copy and save the output safely.

---

## STEP 10: EDIT CONFIG

Run this:

```bash
nano data/config.toml
```

Paste this:

```toml
node_name = "your-node-name"
secret = "PASTE_YOUR_SECRET"
public_host = "quipnode.yourdomain.com"
```

Save and exit:

```
CTRL + O → Enter
CTRL + X
```

---

## STEP 11: ENABLE TLS

Run this:

```bash
cp env.example .env
nano .env
```

Add:

```env
CERT_EMAIL=your@email.com
```

Save and exit:

```
CTRL + O → Enter
CTRL + X
```

---

## STEP 12: START NODE

Run this:

```bash
docker compose --profile cpu up -d
```

---

## STEP 13: CHECK LOGS

Run this:

```bash
docker compose logs -f cpu
```

You should see:

* QUIC connection established
* Synced blocks
* Mining attempt

---

## STEP 14: ENABLE AUTO UPDATE

Run this:

```bash
chmod +x cron.sh
./cron.sh --install
```

---

## USEFUL COMMANDS

Check node:

```bash
docker ps
```

Restart node:

```bash
docker compose restart cpu
```

Stop node:

```bash
docker compose down
```

Start again:

```bash
docker compose --profile cpu up -d
```

---

## TROUBLESHOOTING

### Port 80 already in use

Check:

```bash
ss -tulnp | grep :80
```

Stop nginx:

```bash
systemctl stop nginx
```

---

### Node stuck syncing

Restart:

```bash
docker compose restart cpu
```

If still not working:

```bash
docker compose down
rm -rf data/*
docker compose --profile cpu up -d
```

---

## NOTES

* Keep your secret safe
* Do not share logs with secrets
* Ports 80/443 are required for full TLS setup
* Some warnings are normal on testnet

---

DONE 🚀

