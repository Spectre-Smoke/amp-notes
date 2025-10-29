# AMP Notes (CubeCoders)

Schnelle, praxistaugliche Notizen zu **CubeCoders AMP**: Installation, Dienst/Ports, erste Schritte, Backups (rsync + Cron), Reverse Proxy (Nginx + TLS), IPv6/Bedrock, Updates & typische Fehlerbilder.  
**Hinweis:** Beispiele nutzen `/srv/ampdata` als Datenpfad – passe das ggf. an dein System an.

**Inhalt:**  
[Quickstart / Installation](#quickstart) · [Dienst & Ports](#service-ports) · [Erste Schritte (ADS & Instanzen)](#first-steps) · [Datenpfade & Rechte](#paths-perms) · [Backup-Skript (rsync)](#backup) · [Cron-Job & Rotation](#cron) · [Restore (Wiederherstellen)](#restore) · [Reverse Proxy (Nginx)](#nginx) · [TLS / Let’s Encrypt](#tls) · [IPv6 & Bedrock (19132/udp)](#ipv6-bedrock) · [Updates / Wartung](#updates) · [Nützliche Einzeiler](#oneliners) · [Troubleshooting](#troubleshooting)

---

<a id="quickstart"></a>
## 🚀 Quickstart / Installation

> Prüfe die aktuellen offiziellen Install-Hinweise bei CubeCoders. Vereinfachte Übersicht:

```bash
# Vorbereitungen (Ubuntu/Mint)
sudo apt update
sudo apt install -y curl wget unzip ufw ca-certificates gnupg lsb-release

# Installer herunterladen & ausführen (interaktiv)
# (Aktuellen Befehl bitte bei CubeCoders nachsehen)
curl -fsSL https://raw.githubusercontent.com/CubeCoders/AMP/master/Packages/AMP_Linux_Installer.sh | bash
```

Nach der Installation:
```bash
# AMP Instance Manager (ampinstmgr) als Dienst starten
sudo systemctl enable --now ampinstmgr
sudo systemctl status ampinstmgr
```

---

<a id="service-ports"></a>
## 🧭 Dienst & Ports

Typisch sind u. a. Web-Ports für **ADS** (AMP Datastore) und die **Web-UIs** der Instanzen – sowie **Game-Ports** (z. B. Bedrock **19132/udp**).  
Öffne in der Firewall **nur** benötigte Ports:

```bash
# Beispiel: ADS / Web-UI (ersetze <PORT> durch deinen Web-Port, z. B. 8080)
sudo ufw allow <PORT>/tcp

# Beispiel: Minecraft Bedrock
sudo ufw allow 19132/udp

# Status prüfen
sudo ufw status verbose
```

> Falls du einen Reverse Proxy (Nginx) nutzt, brauchst du extern meist nur **80/tcp** und **443/tcp**.

---

<a id="first-steps"></a>
## 🧰 Erste Schritte (ADS & Instanzen)

1) **ADS Web-UI** im Browser öffnen (Host-IP + Port).  
2) **Admin-Konto erstellen** und **Lizenz**/Module hinterlegen.  
3) **Neue Instanz** (z. B. Minecraft Bedrock) über ADS anlegen – dabei den gewünschten Game-Port definieren.  
4) **Instanz starten**, Konsole überprüfen, Spiel beitreten.

> CLI-Verwaltung ist möglich (z. B. `ampinstmgr`), die Web-UI ist für den Einstieg meist bequemer.

---

<a id="paths-perms"></a>
## 📁 Datenpfade & Rechte (Beispiel)

Wir definieren einen klaren Datenpfad und wechseln ggf. dorthin:

```bash
# Beispiel-Datenpfad
sudo mkdir -p /srv/ampdata
sudo chown -R amp:amp /srv/ampdata
sudo chmod -R 750 /srv/ampdata
```

> **Tipp:** Lege **Backups** getrennt von Live-Daten ab, z. B. `/srv/backup`.

---

<a id="backup"></a>
## 🔄 Backup-Skript (rsync)

Speichere das Skript z. B. als **`/usr/local/bin/backup_amp.sh`** und mache es ausführbar.

```bash
sudo tee /usr/local/bin/backup_amp.sh >/dev/null <<'SH'
#!/usr/bin/env bash
set -euo pipefail

AMPDATA="/srv/ampdata"         # <- anpassen, falls anders
BACKUP_ROOT="/srv/backup"
STAMP="$(date +%F_%H-%M-%S)"

DEST="${BACKUP_ROOT}/${STAMP}"
LOG="/var/log/backup_amp.log"

exec >>"$LOG" 2>&1
echo "=== AMP backup @ $(date -Iseconds) ==="

mkdir -p "$DEST"

# Rsync: Spiegel der Daten (inkl. Berechtigungen)
rsync -aHAX --delete --info=stats2 \
  "${AMPDATA}/" "${DEST}/ampdata/"

# Alte Backups > 7 Tage löschen
find "$BACKUP_ROOT" -maxdepth 1 -type d -name '20*' -mtime +7 -print -exec rm -rf {} \;

echo "=== done ==="
SH

sudo chmod +x /usr/local/bin/backup_amp.sh
```

---

<a id="cron"></a>
## ⏰ Cron-Job & Rotation

Tägliches Backup um **03:00** mit **Lock**, damit kein zweites parallel läuft:

```cron
# als root in: crontab -e
0 3 * * * /usr/bin/flock -n /var/lock/backup_amp.lock /usr/local/bin/backup_amp.sh
```

Logs ansehen:
```bash
sudo tail -n 100 /var/log/backup_amp.log
```

---

<a id="restore"></a>
## ♻️ Restore (Wiederherstellen)

```bash
# 1) AMP stoppen (oder betroffene Instanz herunterfahren)
sudo systemctl stop ampinstmgr

# 2) Letztes Backup zurückspielen (Beispiel)
LAST="$(ls -1dt /srv/backup/20* | head -n1)"
sudo rsync -aHAX --delete "${LAST}/ampdata/" "/srv/ampdata/"

# 3) Rechte prüfen (User/Gruppe anpassen falls nötig)
sudo chown -R amp:amp /srv/ampdata

# 4) Starten & testen
sudo systemctl start ampinstmgr
```

---

<a id="nginx"></a>
## 🌐 Reverse Proxy (Nginx)

Beispiel: `amp.example.com` → interne AMP-Web-UI (z. B. `http://127.0.0.1:8080`).

```nginx
# /etc/nginx/sites-available/amp.conf
server {
    listen 80;
    server_name amp.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # WebSocket (falls benötigt)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_http_version 1.1;
        proxy_read_timeout 300s;
    }
}
```

Aktivieren:
```bash
sudo ln -s /etc/nginx/sites-available/amp.conf /etc/nginx/sites-enabled/amp.conf
sudo nginx -t && sudo systemctl reload nginx
```

---

<a id="tls"></a>
## 🔒 TLS / Let’s Encrypt (empfohlen)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d amp.example.com --redirect --agree-tos -m you@example.com
```

> Danach ist die AMP-UI über **https://amp.example.com** erreichbar (HTTP→HTTPS Redirect aktiv).

---

<a id="ipv6-bedrock"></a>
## 🧪 IPv6 & Minecraft Bedrock (19132/udp)

Für öffentlich erreichbaren Bedrock-Server:

1) **Ports öffnen:** 19132/udp (IPv4 **und** IPv6) – Router/Firewall.  
2) In `server.properties` (der Bedrock-Instanz):
   ```ini
   server-port=19132
   server-portv6=19132
   ```
3) **UFW**:
   ```bash
   sudo ufw allow 19132/udp
   ```
4) **DS-Lite / CGNAT** kann IPv4-Erreichbarkeit einschränken – IPv6 testen; ggf. Tunnel/Hosting in Betracht ziehen.

---

<a id="updates"></a>
## 🛠️ Updates / Wartung

- **AMP/Module aktualisieren:** bevorzugt über die **Web-UI** (ADS → Updates).  
- **Dienst prüfen:**
  ```bash
  sudo systemctl status ampinstmgr
  journalctl -u ampinstmgr -e -f
  ```
- **Backups testen:** regelmäßig **Restore-Tests** (z. B. in eine Test-VM) durchführen.

---

<a id="oneliners"></a>
## 🧰 Nützliche Einzeiler

```bash
# Freien Platz & größte Ordner
df -h
sudo du -xh /srv/ampdata | sort -h | tail -n 20

# UFW Kurzcheck
sudo ufw status numbered

# Letzte 100 Zeilen AMP-Log
journalctl -u ampinstmgr -n 100 --no-pager

# Prüfen, ob Port 19132/udp offen ist (lokal)
sudo ss -u -lpn | grep 19132 || echo "19132/udp nicht in LISTEN"

# Backup-Zielordner auflisten
ls -1dt /srv/backup/20* | head
```

---

<a id="troubleshooting"></a>
## 🧯 Troubleshooting

- **Web-UI nicht erreichbar:** Port/Firewall prüfen, Nginx-Proxy testen (`nginx -t`), Logs: `journalctl -u ampinstmgr -e`.  
- **Bedrock join’t nicht:** 19132/udp (v4/v6) korrekt freigeben, `server-portv6` gesetzt, Router-Freigaben + öffentliche IPv6 testen.  
- **Backups leer/fehlerhaft:** Pfad in Skript prüfen (`AMPDATA`), `rs