# p46-ui

The p46 Atlas UI, behind its own oauth2-proxy. Its "Live Data" page subscribes to
Tiled events through glazed in p46-tiled (`/api/glazed/` -> `p46-tiled-glazed:3000`,
websockets on), because Tiled's own websocket rejects the bearer header the proxy adds.

The UI is served at `https://p46.diamond.ac.uk` and logs in with the Keycloak client
`p46`, which needs `https://p46.diamond.ac.uk/oauth2/callback` as a valid redirect URI.
The client ID is set in `values.yaml`; its oauth2-proxy reads `client-secret` and
`cookie-secret` from the `ui-keycloak-secret` SealedSecret in `templates/secret.yaml`.
Seal each value with:

```bash
echo -n <value> | kubeseal --raw --namespace p46-beamline --name ui-keycloak-secret
```

For the cookie secret, generate a random value first, e.g.
`openssl rand -base64 32 | tr -- '+/' '-_'`.

Blueapi keeps its own ingress at `https://p46-blueapi.diamond.ac.uk`, and the UI
proxies `/api/blueapi/` to it.

Needs p46-tiled with a `streaming_cache` (it has redis) and glazed with
first-message auth (see p46-tiled values).
