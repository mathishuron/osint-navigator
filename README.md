# OSINT Sandboxed Navigator

Fully ephemeral Firefox, hard-pinned to a WireGuard tunnel with a kill switch.

## Layout
```
osint-navigator/
├── docker-compose.yml
└── wireguard/
    └── wg_confs/
       └── wg0.conf        # ← paste a single wireguard profile here
```

## Setup
1. Get a WireGuard config and copy it into `wg0.conf`
2. `docker compose up -d`
3. Navigator is on `http://localhost:5800`

4. For stopping : `docker compose down`
5. For restarting : `docker compose restart`
