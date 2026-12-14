# p46-ui

The p46 Atlas UI, behind its own oauth2-proxy. Its "Live Data" page subscribes to
Tiled events through glazed in p46-tiled (`/api/glazed/` -> `p46-tiled-glazed:3000`,
websockets on), because Tiled's own websocket rejects the bearer header the proxy adds.

The UI is served at `https://p46.diamond.ac.uk`. It has no Keycloak client of its own
yet, so it shares blueapi's: client `p46Blueapi`, with `client-secret` and
`cookie-secret` from `blueapi-secret`. That client needs
`https://p46.diamond.ac.uk/oauth2/callback` as a valid redirect URI.

Blueapi keeps its own ingress at `https://p46-blueapi.diamond.ac.uk`, and the UI
reaches it at `/api/blueapi/` through the `p46-blueapi` service inside the cluster.

Needs p46-tiled with a `streaming_cache` (it has redis) and glazed with
first-message auth (see p46-tiled values).
