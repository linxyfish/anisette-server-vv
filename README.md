# anisette-server-vv

Anisette V1/V3 server implemented in Rust. It executes pinned Apple ADI binaries (Android, macOS, and Windows) inside Unicorn CPU emulators to generate Anisette headers for clients such as `ipatool`, `AltServer`, and `SideStore` (`omnisette`).

## Quick start (Docker Compose)

Run these commands from the repository root with Docker Compose 2.20.2+ and Docker Engine 25+. The [Compose example](docker-compose.example.yaml) builds the server from the [root Dockerfile](Dockerfile) and the Nginx gateway from [gateway/Dockerfile](gateway/Dockerfile). The first build needs network access to download dependencies and verify all three ADI backends.

```sh
docker volume create anisette_anisette-rs_macos_state
docker compose -f docker-compose.example.yaml up -d --build --wait
curl -fsS http://127.0.0.1:6969/v3/client_info
```

The example uses the macOS backend with an experimental V3 routing fallback of `67437824`. The gateway starts after the server passes its health check and publishes port 6969 on all interfaces. For local access only, change the port mapping to `127.0.0.1:6969:6969`. Use TLS and access controls for public deployments.

Keep the external volume to reuse the device identity. Creating it again leaves existing data intact. Only one server can use the volume at a time. For an existing deployment, preserve your custom [Nginx configuration](gateway/nginx.conf) before switching over. The example advertises a loopback address at `/servers.json`. Change it to a URL your clients can reach.

Rerun the Compose command with `--build` after changing source or gateway configuration. To stop both services, run `docker compose -f docker-compose.example.yaml down`.

## Quick start (GHCR container)

To run the server alone with Android as the default backend, use the multi-architecture GHCR image (`linux/amd64` and `linux/arm64`). It bundles all three backends.

```sh
docker run --rm -p 127.0.0.1:6969:6969 \
  --mount type=volume,src=anisette-android-data,dst=/data \
  ghcr.io/linxyfish/anisette-server-vv:latest
```

On first startup the server contacts [Apple's provisioning endpoints](docs/operations.md#provisioning-tls-settings) and saves the device identity in `/data`. Keep the named volume across restarts to reuse it. For stateless V3-only deployments without `/data` or server-side Apple provisioning, pass `--v3-only` (or set `ANISETTE_V3_ONLY=true`); see [Stateless V3-only mode and Render deployment](docs/operations.md#stateless-v3-only-mode-and-render-deployment) and [`render.yaml`](render.yaml).

Verify the running server:

```sh
curl -s http://127.0.0.1:6969/
curl -s http://127.0.0.1:6969/v3/client_info
```

### Switching backends

`--backend <android|macos|windows>` (or `ANISETTE_BACKEND`) sets the container's default backend (`android` by default). You can also override the backend per HTTP/WebSocket request using the `?backend=android|macos|windows` query parameter on a single running container:

```sh
# Use the container's default backend (android)
curl -s http://127.0.0.1:6969/

# Request macOS or Windows headers on the fly via query parameter
curl -s "http://127.0.0.1:6969/?backend=macos"
curl -s "http://127.0.0.1:6969/v3/client_info?backend=windows"
```

Or start a container with a different default `--backend`:

```sh
# macOS adid as default backend
docker run --rm -p 127.0.0.1:6969:6969 \
  --mount type=volume,src=anisette-macos-data,dst=/data \
  ghcr.io/linxyfish/anisette-server-vv:latest --backend macos
```

All three backends support V1 and accept standard V3 finish messages. The macOS V3 routing fallback is experimental. For clients that append paths to a queryless base URL, choose the default with `--backend`. See [Compatibility](docs/compatibility.md), [runtime settings](docs/operations.md#runtime-profile-and-header-reference) and the [Compose example](docker-compose.example.yaml).

## Publishing Linux binaries

The [CI workflow](.github/workflows/ci.yml) publishes the server image to GHCR on successful pushes to `main`. To publish a [GitHub Release](https://github.com/linxyfish/anisette-server-vv/releases), push a new `v*` tag on the commit you want to release. For example, if the next version is `v0.2.2`, run the following from that commit.

```sh
git tag -a v0.2.2 -m "Release v0.2.2"
git push origin refs/tags/v0.2.2
```

After checks and both image builds succeed, CI creates or updates the release with `SHA256SUMS` and two Linux archives (x86_64 and aarch64). Each archive contains `anisette-server`, `import_apk` and `import_itunes`. [Prepare the Apple binaries separately](assets/README.md) when running outside Docker.

## API endpoints

All four endpoints accept an optional `?backend=android|macos|windows` query parameter (defaulting to the server's `--backend` startup flag):

| Endpoint | Method | Description |
| --- | --- | --- |
| `/` | `GET` | Returns Anisette V1 headers (`X-Apple-I-MD`, `X-Apple-I-MD-M`, `X-MMe-Client-Info`, etc.) using the server's persisted identity (`404` under `--v3-only`) |
| `/v3/client_info` | `GET`, `HEAD` | Returns `client_info` and `user_agent` strings for V3 clients |
| `/v3/get_headers` | `POST` | Generates V3 OTP headers from a Base64 or 32-digit hex `identifier` and Base64 `adi_pb` |
| `/v3/provisioning_session` | `GET` (WebSocket) | Interactive V3 device provisioning session |

## Documentation

| Topic | Guide |
| --- | --- |
| Docker deployment, CLI flags, proxies, and state storage | [Running and deployment](docs/operations.md) |
| Backend comparison, V3 routing differences, and host support | [Compatibility](docs/compatibility.md) |
| V1/V3 wire format, validation rules, and resource budgets | [Protocol reference](docs/protocol.md) |
| Preparing Apple ADI binaries for non-Docker local builds | [Asset preparation](assets/README.md) |
| Building, offline test suite, and live backend verification | [Development and validation](docs/development.md) |
| Upstream references and license inventory | [Provenance](docs/upstream.md), [Third-party notices](THIRD_PARTY_NOTICES.md), [Dependency licenses](docs/licenses.md) |
| Contributing, code of conduct, and security policy | [Contributing](CONTRIBUTING.md), [Code of conduct](CODE_OF_CONDUCT.md), [Security policy](SECURITY.md) |

## Acknowledgements

This project builds upon the protocol specifications, reverse-engineering research, and emulator models from the following projects:

- **[Dadoum/anisette-v3-server](https://github.com/Dadoum/anisette-v3-server)** — Reference Anisette V1 and V3 HTTP/WebSocket protocol contract.
- **[SideStore/apple-private-apis](https://github.com/SideStore/apple-private-apis)** — `omnisette` V3 client behavior and opaque `adi_pb` state persistence reference.
- **[malmeloo/Anisette.py](https://github.com/malmeloo/Anisette.py)** — Android ARM64 Unicorn VM layout, symbol hooks, and RemoteADI client reference.
- **[sacca97/os-findmy-e](https://github.com/sacca97/os-findmy-e)** — macOS `adid` Mach-O loader, CoreADI dispatcher framing, guest heap allocator, and CoreFoundation/XPC stub models.
