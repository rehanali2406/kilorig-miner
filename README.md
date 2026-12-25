# LinkLooot / KiloRig (LLTC) Official CPU Miner

Official RandomX CPU miner for the **LLTC PPS+ Mining Pool**.

- **Pool Dashboard:** https://pool.linklooot.com
- **Stratum Server:** `stratum.linklooot.com:3333`
- **Payout Mode:** PPS+ (Min Payout: `1 LLTC`, Auto-Payout every 5 mins)

## Quick Start

Download the latest package for your OS from [Releases](https://github.com/rehanali2406/kilorig-miner/releases/latest).

### Windows
```bat
kilorig-miner.exe -pool stratum.linklooot.com:3333 -worker 0xYOUR_WALLET.pc1 -threads 4
```

### Linux
```bash
chmod +x kilorig-miner
./kilorig-miner -pool stratum.linklooot.com:3333 -worker 0xYOUR_WALLET.rig1 -threads $(nproc)
```

### Hive OS (Custom Miner Flight Sheet)
1. **Coin:** `LLTC` | **Pool:** `Configure in miner` | **Miner:** `Custom`
2. **Installation URL:** `https://github.com/rehanali2406/kilorig-miner/releases/latest/download/kilorig-hiveos.tar.gz`
3. **Hash algorithm:** `randomx`
4. **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
5. **Pool URL:** `stratum.linklooot.com:3333` | **Pass:** `x`
6. **Extra config arguments:** `-threads 2` *(adjust based on your CPU cores)*

---

## Linux (Ubuntu / Debian) Quick Start

### 1. Download & Extract
```bash
mkdir -p ~/kilorig-miner && cd ~/kilorig-miner
wget https://github.com/rehanali2406/kilorig-miner/releases/latest/download/kilorig-miner-linux-amd64.tar.gz
tar -xzf kilorig-miner-linux-amd64.tar.gz
chmod +x kilorig-miner
```

### 2. Start Mining (Foreground)
Replace `YOUR_WALLET_ADDRESS` and `WORKER_NAME` with your details:
```bash
./kilorig-miner -pool stratum.linklooot.com:3333 -worker YOUR_WALLET_ADDRESS.WORKER_NAME -threads 2
```

### Available Flags
| Flag | Description | Default |
|---|---|---|
| `-pool` | Stratum pool address (`host:port`) | `127.0.0.1:3333` |
| `-worker` | Wallet address and worker name (`wallet.worker`) | `rig1` |
| `-threads` | Number of CPU mining threads | `2` |

---

## Run in Background (Auto-Start on Reboot)

### Option A: `systemctl` (Recommended)

1. **Create systemd service file** (replace `YOUR_USER`, `YOUR_WALLET_ADDRESS`, `WORKER_NAME`, and threads):
```bash
sudo tee /etc/systemd/system/kilorig-miner.service > /dev/null << "SERVICE_EOF"
[Unit]
Description=KiloRig RandomX Miner
After=network-online.target
Wants=network-online.target

[Service]
User=YOUR_USER
WorkingDirectory=/home/YOUR_USER/kilorig-miner
ExecStart=/home/YOUR_USER/kilorig-miner/kilorig-miner -pool stratum.linklooot.com:3333 -worker YOUR_WALLET_ADDRESS.WORKER_NAME -threads 2
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
SERVICE_EOF
```

2. **Enable and start the service:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kilorig-miner
```

3. **Check status and live logs:**
```bash
sudo systemctl status kilorig-miner
journalctl -u kilorig-miner -f
```

### Option B: `pm2`

1. **Start miner with PM2:**
```bash
pm2 start ~/kilorig-miner/kilorig-miner --name kilorig-miner -- -pool stratum.linklooot.com:3333 -worker YOUR_WALLET_ADDRESS.WORKER_NAME -threads 2
```

2. **Save process list and enable startup on reboot:**
```bash
pm2 save
pm2 startup
```

3. **Check logs:**
```bash
pm2 logs kilorig-miner
```

## Source Code

The full open-source code for the LinkLooot (LLTC) RandomX PoW node and KiloRig miner is publicly available here:

- **Node & Miner Repository:** https://github.com/rehanali2406/kilorig-core-geth
- **Miner Source:** `cmd/kilorig-miner/main.go`
- **RandomX Consensus:** `consensus/ethash/randomx.go`
