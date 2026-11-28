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
2. **Installation URL:** `https://github.com/rehanali2406/kilorig-miner/releases/download/v1.0.0/kilorig-hiveos.tar.gz`
3. **Hash algorithm:** `randomx`
4. **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
5. **Pool URL:** `stratum.linklooot.com:3333` | **Pass:** `x`
6. **Extra config arguments:** `-threads 2` *(adjust based on your CPU cores)*
