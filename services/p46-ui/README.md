# p46-ui

The p46 Atlas UI at https://p46.diamond.ac.uk, behind its own oauth2-proxy. Its
"Live Data" page subscribes to Tiled events through glazed in p46-tiled
(`/api/glazed/` -> `p46-tiled-glazed:3000`, websockets on), because Tiled's own
websocket rejects the bearer header the proxy adds.

Needs p46-tiled with a `streaming_cache` (it has redis) and glazed with
first-message auth (see p46-tiled values).

## Before deploying: keycloak secret

The chart reads `ui-keycloak-secret` (keys `client-id`, `client-secret`,
`cookie-secret`) as in p99-ui, which is not here yet. Get a Keycloak client for
p46.diamond.ac.uk, then seal each value for the p46-beamline namespace:

    echo -n '<value>' | kubeseal --raw --namespace p46-beamline --name ui-keycloak-secret

and add `templates/keycloak_secret.yaml` as a SealedSecret named
`ui-keycloak-secret`. The cookie secret is 32 random bytes, e.g.
`openssl rand -base64 32 | tr -- '+/' '-_'`.
