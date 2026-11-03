# homebridge2

Portainer-managed stack. **Git is the source of truth**; Portainer owns the
deployment and polls this repository for changes.

| | |
|---|---|
| Portainer stack id | 7 |
| Portainer host | ore-dock-102-1 |
| Endpoint | local (id 3) |
| Swarm | False |
| Live service | ctr:homebridge2 |
| Git repo | https://github.com/chaseoriginal/homebridge2 |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 900s |

## Versions

Two things move independently, and updating only one of them leaves the
service half-updated:

| Piece | Where it lives | How it changes |
|---|---|---|
| Image (`homebridge/homebridge`) | this repo, the `image:` line | bump the tag here, push |
| Core app (`homebridge` npm package) | the `homebridge2` volume, `/homebridge/package.json` | `npm install` in the container |
| Plugins | the `homebridge2` volume, `/homebridge/package.json` | same as the core |

The image does **not** bundle the Homebridge core. `setup.sh` runs
`npm --prefix /homebridge install --omit=dev` on every container start, so
the core version follows the **volume's** `package.json`, not the image tag.
An image bump alone leaves the core on its old version.

**The image tag is pinned, not floating.** `AutoUpdate.ForcePullImage` is
false on this stack, so a `:latest` tag never advances on its own - Portainer
redeploys whatever tag is written here without re-pulling it. Bump the
dated tag in this repo to move the image forward.

### The Ring patch

`homebridge-ring` 14.3.0 vendors its own `undici` and passes it to the
runtime's `fetch` as a `dispatcher`, which makes Ring's gzip-encoded OAuth
body arrive undecoded. `JSON.parse` then throws, `refresh_token` comes back
undefined, and the plugin persists an `rt`-less blob - destroying the
stored credential.

The fix lives in the volume at `/homebridge/patches/ring-rest-client-fix.cjs`
and is idempotent. **Any `npm install` in the volume can replace
`node_modules` and revert it.** After installing, re-apply and verify:

```bash
docker exec homebridge2 node /homebridge/patches/ring-rest-client-fix.cjs
docker exec homebridge2 sh -c \
  'grep -q "PATCH 2026-10-30" /homebridge/node_modules/homebridge-ring/node_modules/ring-client-api/lib/rest-client.js \
   && echo "PATCH PRESENT" || echo "PATCH MISSING"'
```

A working Ring plugin logs `Found the following locations:` in
`/homebridge/homebridge.log`.

## Verifying a deployment

This is a plain Docker (non-Swarm) stack, so it is a container, not a
service:

```bash
docker ps --filter name=homebridge2 --format '{{.Names}} {{.Status}}'
docker inspect homebridge2 --format '{{.Image}}'
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8581/
```

A healthy deployment shows the container `Up`, the expected image digest,
and **200** from the config UI on port 8581 (the proxy upstream for
`hb.echoinggreen.net`). HTTP 200 proves the UI is up; it does **not** prove
accessories are publishing. Confirm the plugin log separately.

**The pairing lives in the volume.** Child-bridge identities are in
`/homebridge/persist/AccessoryInfo.<MAC>.json` and the config in
`/homebridge/config.json`. Both are on the named volume, so a redeploy
preserves them and Home Assistant stays paired. Re-check after any update:

```bash
# count paired clients across all child bridges - expect the same number as before
docker exec homebridge2 sh -c \
  'for f in /homebridge/persist/AccessoryInfo.*.json; do
     node -e "const j=JSON.parse(require(\"fs\").readFileSync(process.argv[1],\"utf8\"));
       console.log(process.argv[1].split(\"/\").pop(), j.displayName,
                   \"paired=\"+Object.keys(j.pairedClients||{}).length);" "$f"
   done'
```

A changed count means a re-pair, which regenerates Home Assistant's device
registry IDs and silently breaks every automation that referenced them.

## Files

- `docker-compose.yml` - the deployed compose. It is **derived from the live
  service spec**, not from Portainer's stored copy, so that the redeploy
  triggered by auto-update is a no-op: the same named volumes (by exact
  name), the same binds, and the same environment values.

  Named volumes are declared with an explicit `name:` on purpose. Docker
  Swarm prefixes a plain named volume with the stack name
  (`beets-swarm` + `config` becomes `beets-swarm_config`), so declaring
  `beets-swarm_beets.config` would mount a brand new EMPTY volume on
  redeploy and the service would come up healthy with no data.

- `.env.example` - the variable names Portainer substitutes, values
  redacted. The real values live in the Portainer stack environment and are
  deliberately NOT committed.

## How a change is deployed

1. Edit `docker-compose.yml` and push to `main`.
2. Portainer polls the repo and redeploys automatically.

## Verifying a deployment

```bash
docker service ls --filter name=ctr:homebridge2
docker service inspect ctr:homebridge2 --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```

A healthy stack shows `1/1` and the same volume names as before.
