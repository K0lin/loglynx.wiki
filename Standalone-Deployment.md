# Standalone Deployment

This guide covers installing and running LogLynx natively on your system without Docker.

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [GeoIP Setup](#geoip-setup)
- [Traefik Configuration](#traefik-configuration)
- [Running LogLynx](#running-loglynx)
- [Systemd Service](#systemd-service-linux)
- [Windows Service](#windows-service)
- [macOS LaunchAgent](#macos-launchagent)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Performance Optimization](#performance-optimization)

---

## System Requirements

### Minimum Requirements
- **CPU**: 1 core (2+ cores recommended)
- **RAM**: 512MB (2GB+ recommended for high traffic)
- **Disk**: 100MB for application + storage for logs (grows based on retention)
- **OS**: Linux, macOS, or Windows

### Recommended Requirements
- **CPU**: 4+ cores
- **RAM**: 4GB+
- **Disk**: SSD with 10GB+ free space
- **OS**: Linux (Ubuntu 20.04+, Debian 11+, RHEL 8+) or macOS

---

## Prerequisites

### Install Go

LogLynx requires **Go 1.25 or higher**.

#### Linux (Ubuntu/Debian)
```bash
# Download Go (check for latest version at https://go.dev/dl/)
wget https://go.dev/dl/go1.25.0.linux-amd64.tar.gz

# Extract to /usr/local
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.25.0.linux-amd64.tar.gz

# Add to PATH
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# Verify installation
go version
```

#### macOS
```bash
# Using Homebrew
brew install go

# Verify installation
go version
```

#### Windows
1. Download the installer from [https://go.dev/dl/](https://go.dev/dl/)
2. Run the MSI installer
3. Open a new Command Prompt and verify:
   ```cmd
   go version
   ```

---

## Installation

### Option 1: Build from Source (Recommended)

```bash
# Clone the repository
git clone https://github.com/yourusername/loglynx.git
cd loglynx

# Download dependencies
go mod download

# Build the binary
go build -o loglynx cmd/server/main.go

# Verify the build
./loglynx --version
```

**Binary location**: `./loglynx` (current directory)

### Option 2: Install to System Path

```bash
# Build and install to $GOPATH/bin (usually ~/go/bin)
go install ./cmd/server

# Rename for convenience
mv ~/go/bin/server ~/go/bin/loglynx

# Add to PATH if not already
echo 'export PATH=$PATH:~/go/bin' >> ~/.bashrc
source ~/.bashrc

# Verify
loglynx --version
```

### Option 3: System-wide Installation (Linux/macOS)

```bash
# Build the binary
go build -o loglynx cmd/server/main.go

# Install system-wide
sudo mv loglynx /usr/local/bin/

# Set permissions
sudo chmod +x /usr/local/bin/loglynx

# Verify
loglynx --version
```

---

## Configuration

### Create Configuration File

```bash
# Copy example configuration
cp .env.example .env

# Edit configuration
nano .env
```

### Basic Configuration

Edit `.env` with your settings:

```bash
# Database
DB_PATH=loglynx.db
DB_RETENTION_DAYS=60

# GeoIP (optional but recommended)
GEOIP_ENABLED=true
GEOIP_CITY_DB=geoip/GeoLite2-City.mmdb
GEOIP_COUNTRY_DB=geoip/GeoLite2-Country.mmdb
GEOIP_ASN_DB=geoip/GeoLite2-ASN.mmdb

# Log Sources
TRAEFIK_LOG_PATH=/var/log/traefik/access.log
TRAEFIK_LOG_FORMAT=auto

# Server
SERVER_HOST=0.0.0.0
SERVER_PORT=8080
SERVER_PRODUCTION=true

# Logging
LOG_LEVEL=info
```

For detailed configuration options, see [Environment Variables](Environment-Variables).

---

## GeoIP Setup

LogLynx uses MaxMind GeoLite2 databases for IP geolocation.

### Download GeoIP Databases

#### Option 1: Manual Download

1. Create a MaxMind account: [https://www.maxmind.com/en/geolite2/signup](https://www.maxmind.com/en/geolite2/signup)
2. Generate a license key
3. Download databases:
   - GeoLite2-City
   - GeoLite2-Country
   - GeoLite2-ASN

```bash
# Create directory
mkdir -p geoip

# Download (replace LICENSE_KEY with your key)
wget -O geoip/GeoLite2-City.tar.gz \
  "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-City&license_key=LICENSE_KEY&suffix=tar.gz"

wget -O geoip/GeoLite2-Country.tar.gz \
  "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-Country&license_key=LICENSE_KEY&suffix=tar.gz"

wget -O geoip/GeoLite2-ASN.tar.gz \
  "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-ASN&license_key=LICENSE_KEY&suffix=tar.gz"

# Extract .mmdb files
tar -xzf geoip/GeoLite2-City.tar.gz -C geoip --strip-components=1 --wildcards '*.mmdb'
tar -xzf geoip/GeoLite2-Country.tar.gz -C geoip --strip-components=1 --wildcards '*.mmdb'
tar -xzf geoip/GeoLite2-ASN.tar.gz -C geoip --strip-components=1 --wildcards '*.mmdb'

# Cleanup
rm geoip/*.tar.gz
```

#### Option 2: Using geoipupdate (Recommended)

```bash
# Install geoipupdate
# Ubuntu/Debian
sudo add-apt-repository ppa:maxmind/ppa
sudo apt update
sudo apt install geoipupdate

# macOS
brew install geoipupdate

# Configure
sudo nano /etc/GeoIP.conf
```

**GeoIP.conf:**
```ini
AccountID YOUR_ACCOUNT_ID
LicenseKey YOUR_LICENSE_KEY
EditionIDs GeoLite2-City GeoLite2-Country GeoLite2-ASN
DatabaseDirectory /path/to/loglynx/geoip
```

```bash
# Update databases
sudo geoipupdate

# Set up automatic updates (cron)
sudo crontab -e
# Add: 0 3 * * 3 /usr/bin/geoipupdate
```

### Verify GeoIP Setup

```bash
ls -lh geoip/
# Should show:
# GeoLite2-City.mmdb
# GeoLite2-Country.mmdb
# GeoLite2-ASN.mmdb
```

---

## Traefik Configuration

Configure Traefik to generate access logs in JSON format (recommended).

### Traefik Static Configuration

**traefik.yml:**
```yaml
accessLog:
  filePath: "/var/log/traefik/access.log"
  format: json  # JSON format recommended for LogLynx
  bufferingSize: 100

  fields:
    defaultMode: keep
    names:
      ClientUsername: drop
    headers:
      defaultMode: keep
      names:
        Authorization: drop
        Cookie: drop
```

**Alternative: Common Log Format (CLF)**
```yaml
accessLog:
  filePath: "/var/log/traefik/access.log"
  format: common  # CLF format also supported
```

### Verify Traefik Logs

```bash
# Check log file exists
ls -lh /var/log/traefik/access.log

# View recent logs
tail -f /var/log/traefik/access.log

# Ensure LogLynx has read access
sudo chmod 644 /var/log/traefik/access.log
```

---

## Running LogLynx

### Quick Start

```bash
# From the project directory
./loglynx
```

**Expected output:**
```
   __                __
  / /  ___  ___ _  / /__ _____  _____
 / /__/ _ \/ _ `/ / / _ \/ __/ |/_/
/____/\___/\_, / /_/\___/\__/>  <
          /___/           /_/|_|

LogLynx v0.0.1 - Log Analytics Platform

[INFO] Loading configuration from .env
[INFO] Connecting to database: loglynx.db
[INFO] Running database migrations
[INFO] GeoIP enrichment enabled
[INFO] Initializing Traefik parser
[INFO] Discovered log source: traefik-access (/var/log/traefik/access.log)
[INFO] Starting ingestion coordinator
[INFO] Starting real-time metrics collector
[INFO] Starting web server on http://0.0.0.0:8080
[INFO] Dashboard available at: http://localhost:8080
```

### Access the Dashboard

Open your browser and navigate to:
```
http://localhost:8080
```

### Run in Background

#### Using nohup (Simple)
```bash
nohup ./loglynx > loglynx.log 2>&1 &
echo $! > loglynx.pid

# Check status
ps -p $(cat loglynx.pid)

# View logs
tail -f loglynx.log

# Stop
kill $(cat loglynx.pid)
```

#### Using screen (Interactive)
```bash
# Start screen session
screen -S loglynx

# Run LogLynx
./loglynx

# Detach: Press Ctrl+A, then D

# Reattach
screen -r loglynx

# Kill session
screen -X -S loglynx quit
```

#### Using tmux (Interactive)
```bash
# Start tmux session
tmux new -s loglynx

# Run LogLynx
./loglynx

# Detach: Press Ctrl+B, then D

# Reattach
tmux attach -t loglynx

# Kill session
tmux kill-session -t loglynx
```

---

## Systemd Service (Linux)

Create a systemd service for automatic startup and management.

### Create Service File

```bash
sudo nano /etc/systemd/system/loglynx.service
```

**loglynx.service:**
```ini
[Unit]
Description=LogLynx Log Analytics Platform
After=network.target

[Service]
Type=simple
User=loglynx
Group=loglynx
WorkingDirectory=/opt/loglynx
ExecStart=/usr/local/bin/loglynx
Restart=on-failure
RestartSec=5s

# Environment file (optional)
EnvironmentFile=/opt/loglynx/.env

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=loglynx

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/loglynx /var/log/traefik

[Install]
WantedBy=multi-user.target
```

### Create Service User

```bash
# Create system user
sudo useradd -r -s /bin/false loglynx

# Create application directory
sudo mkdir -p /opt/loglynx
sudo chown loglynx:loglynx /opt/loglynx

# Copy files
sudo cp loglynx /usr/local/bin/
sudo cp -r web /opt/loglynx/
sudo cp -r geoip /opt/loglynx/
sudo cp .env /opt/loglynx/

# Set permissions
sudo chown -R loglynx:loglynx /opt/loglynx
sudo chmod +x /usr/local/bin/loglynx

# Grant read access to Traefik logs
sudo usermod -a -G adm loglynx
```

### Manage Service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable on boot
sudo systemctl enable loglynx

# Start service
sudo systemctl start loglynx

# Check status
sudo systemctl status loglynx

# View logs
sudo journalctl -u loglynx -f

# Stop service
sudo systemctl stop loglynx

# Restart service
sudo systemctl restart loglynx

# Disable on boot
sudo systemctl disable loglynx
```

---

## Windows Service

Run LogLynx as a Windows service using NSSM (Non-Sucking Service Manager).

### Install NSSM

1. Download NSSM from [https://nssm.cc/download](https://nssm.cc/download)
2. Extract to `C:\nssm`
3. Add to PATH or use full path

### Create Service

```cmd
# Open Command Prompt as Administrator

# Install service
C:\nssm\nssm.exe install LogLynx "C:\loglynx\loglynx.exe"

# Set working directory
C:\nssm\nssm.exe set LogLynx AppDirectory "C:\loglynx"

# Set environment file
C:\nssm\nssm.exe set LogLynx AppEnvironmentExtra :env.txt

# Set output logs
C:\nssm\nssm.exe set LogLynx AppStdout "C:\loglynx\logs\stdout.log"
C:\nssm\nssm.exe set LogLynx AppStderr "C:\loglynx\logs\stderr.log"

# Start service
net start LogLynx

# Check status
sc query LogLynx

# Stop service
net stop LogLynx

# Remove service
C:\nssm\nssm.exe remove LogLynx confirm
```

### Manage with PowerShell

```powershell
# Start service
Start-Service -Name LogLynx

# Stop service
Stop-Service -Name LogLynx

# Restart service
Restart-Service -Name LogLynx

# Check status
Get-Service -Name LogLynx

# View logs
Get-Content -Path "C:\loglynx\logs\stdout.log" -Wait
```

---

## macOS LaunchAgent

Create a LaunchAgent for automatic startup on macOS.

### Create Plist File

```bash
sudo nano ~/Library/LaunchAgents/com.loglynx.plist
```

**com.loglynx.plist:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.loglynx</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/loglynx</string>
    </array>

    <key>WorkingDirectory</key>
    <string>/Users/USERNAME/loglynx</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin</string>
    </dict>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/Users/USERNAME/loglynx/logs/stdout.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/USERNAME/loglynx/logs/stderr.log</string>
</dict>
</plist>
```

### Manage LaunchAgent

```bash
# Load service
launchctl load ~/Library/LaunchAgents/com.loglynx.plist

# Unload service
launchctl unload ~/Library/LaunchAgents/com.loglynx.plist

# Start service
launchctl start com.loglynx

# Stop service
launchctl stop com.loglynx

# Check status
launchctl list | grep loglynx

# View logs
tail -f ~/loglynx/logs/stdout.log
```

---

## Updating

### Update from Git

```bash
# Navigate to project directory
cd loglynx

# Pull latest changes
git pull origin main

# Rebuild
go build -o loglynx cmd/server/main.go

# Restart service (systemd example)
sudo systemctl restart loglynx
```

### Manual Update

1. Download new release
2. Stop LogLynx
3. Replace binary
4. Start LogLynx

```bash
# Stop
sudo systemctl stop loglynx

# Backup current binary
sudo cp /usr/local/bin/loglynx /usr/local/bin/loglynx.backup

# Replace binary
sudo cp loglynx /usr/local/bin/

# Start
sudo systemctl start loglynx

# Verify
sudo systemctl status loglynx
```

---

## Troubleshooting

### Permission Errors

**Issue**: Cannot read Traefik log file

**Solution**:
```bash
# Option 1: Add user to log group
sudo usermod -a -G adm loglynx

# Option 2: Change log permissions
sudo chmod 644 /var/log/traefik/access.log

# Option 3: Use ACL
sudo setfacl -m u:loglynx:r /var/log/traefik/access.log
```

### Database Locked

**Issue**: "database is locked" errors

**Solution**:
```bash
# Check for other processes
lsof loglynx.db

# Reduce connection pool in .env
DB_MAX_OPEN_CONNS=5
```

### Port Already in Use

**Issue**: "address already in use"

**Solution**:
```bash
# Find process using port 8080
sudo lsof -i :8080

# Kill process
sudo kill -9 PID

# Or change port in .env
SERVER_PORT=3000
```

### GeoIP Not Working

**Issue**: No geographic data in dashboard

**Solution**:
```bash
# Verify GeoIP files exist
ls -lh geoip/

# Check permissions
chmod 644 geoip/*.mmdb

# Enable in .env
GEOIP_ENABLED=true

# Check logs
tail -f loglynx.log | grep -i geoip
```

### High Memory Usage

**Issue**: LogLynx consuming too much RAM

**Solution**:
```bash
# Reduce batch size in .env
BATCH_SIZE=500

# Reduce GeoIP cache
GEOIP_CACHE_SIZE=5000

# Restart
sudo systemctl restart loglynx
```

### Logs Not Processing

**Issue**: No data in dashboard

**Solution**:
```bash
# Check log path
ls -lh /var/log/traefik/access.log

# Verify format
head -5 /var/log/traefik/access.log

# Enable debug logging
LOG_LEVEL=debug

# Restart and check logs
sudo systemctl restart loglynx
sudo journalctl -u loglynx -f
```

---

## Performance Optimization

### For High Traffic (1000+ req/sec)

```bash
# .env optimizations
DB_MAX_OPEN_CONNS=50
DB_MAX_IDLE_CONNS=20
BATCH_SIZE=5000
WORKER_POOL_SIZE=16
METRICS_INTERVAL=10s
```

### For Low Resources

```bash
# .env optimizations
DB_MAX_OPEN_CONNS=5
DB_MAX_IDLE_CONNS=2
BATCH_SIZE=500
WORKER_POOL_SIZE=2
GEOIP_ENABLED=false
```

### Database Optimization

```bash
# Run VACUUM manually
sqlite3 loglynx.db "VACUUM;"

# Enable WAL mode (already default)
sqlite3 loglynx.db "PRAGMA journal_mode=WAL;"

# Optimize database
sqlite3 loglynx.db "PRAGMA optimize;"
```

---

## Backup and Restore

### Backup Database

```bash
# Stop LogLynx
sudo systemctl stop loglynx

# Backup database
cp loglynx.db loglynx.db.backup-$(date +%Y%m%d)

# Or use SQLite backup
sqlite3 loglynx.db ".backup loglynx.db.backup"

# Start LogLynx
sudo systemctl start loglynx
```

### Restore Database

```bash
# Stop LogLynx
sudo systemctl stop loglynx

# Restore backup
cp loglynx.db.backup-20251104 loglynx.db

# Start LogLynx
sudo systemctl start loglynx
```

---

## Next Steps

- Configure [Environment Variables](Environment-Variables)
- Explore the [API Documentation](API-Documentation)
- Set up monitoring and alerts
- Configure reverse proxy (Nginx, Traefik)
- Enable HTTPS with SSL certificates

---

**Last Updated**: November 2025
