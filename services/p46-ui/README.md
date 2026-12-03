# p46-ui

The p46 Atlas UI, behind its own oauth2-proxy. Its "Live Data" page subscribes to
Tiled events through glazed in p46-tiled (`/api/glazed/` -> `p46-tiled-glazed:3000`,
websockets on), because Tiled's own websocket rejects the bearer header the proxy adds.

There is no ingress or Keycloak client for the UI yet, so it takes over blueapi's:
- host `p46-blueapi.diamond.ac.uk` (p46-blueapi's oauth2 ingress is disabled)
- Keycloak client `p46Blueapi`, with `client-secret` and `cookie-secret` from
  `blueapi-secret`

Blueapi stays reachable through the UI at `/api/blueapi/`, and inside the cluster
at `http://p46-blueapi`.

Needs p46-tiled with a `streaming_cache` (it has redis) and glazed with
first-message auth (see p46-tiled values).
