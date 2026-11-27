# northflank-proxy

VLESS over WebSocket proxy packaged as a container for Northflank.

- Health: `GET /` and `GET /generate_204`
- Subscription (FlClash YAML): `GET /sub/<SUB_TOKEN>`
- VLESS-WS path: `/vless`

Required environment variables: `VLESS_UUID`, `SUB_TOKEN`.
Optional: `PORT` (default 8080), `VLESS_PATH`, `NODE_NAME`.

Image: `ghcr.io/wdw6733/northflank-proxy:latest` (built by GitHub Actions).
