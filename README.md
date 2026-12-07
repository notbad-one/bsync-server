# BSync sync server

Bun WebSocket relay for the [BSync extension](https://github.com/notbad-one/bsync-extension).
It manages rooms and synchronizes page focus and playback using the BSync v2 protocol.

## Run locally

```sh
bun install --frozen-lockfile
bun run dev
```

The relay defaults to port 8787. Set `PORT` to use a different port.
Use `bun run start` to run without watch mode.

```sh
bun run compile
bun test
```

The `packages/sync-protocol` workspace is a local snapshot shared with the
extension. Update both repositories together when the protocol or shared
connection manager changes.

## Deploy with Coolify

Use the Docker Compose build pack with `/docker-compose.yml`. Coolify builds
`sync-server` from `Dockerfile.sync-server` and manages the deployment network.
In Domains, assign your HTTPS domain to the `sync-server` service and set its
internal port to `8787`, or the value of `PORT` if you override it. The extension
connects to `wss://<your-domain>` through the Coolify proxy.

## Deploy with Caddy

For a standalone Caddy instance on an existing `caddy` Docker network, use
`Caddyfile.sync-server.example` and include the Compose override.

```sh
docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d --build
```

The Docker workflow also publishes builds to `ghcr.io/notbad-one/bsync-sync-server`.
