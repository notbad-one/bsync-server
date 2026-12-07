# BSync sync server

Bun WebSocket relay for the [BSync extension](https://github.com/notbad-one/bsync-extension).
It manages rooms and synchronizes page focus and playback using the BSync v2 protocol.

## Run locally

```sh
bun install --frozen-lockfile
bun run dev
```

The relay defaults to port 8787. Set `WS_SERVER_URL` for a custom bind address and
`PORT` to override its port. See `.env.example` for deployment settings.
Use `bun run start` to run without watch mode.

```sh
bun run compile
bun test
```

The Docker workflow builds `ghcr.io/notbad-one/bsync-sync-server` from
`Dockerfile.sync-server`. The included Compose and Caddy examples route the
relay through an existing Caddy network.

The `packages/sync-protocol` workspace is a local snapshot shared with the
extension. Update both repositories together when the protocol or shared
connection manager changes.
