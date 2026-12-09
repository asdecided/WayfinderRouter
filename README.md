# Wayfinder

**The model router built for Omarchy.**

Wayfinder gives Omarchy developers one local endpoint for the AI tools and
models already on their machine. It selects an eligible local, account-backed,
or API model for each request, then records a deterministic receipt explaining
the choice.

Install the flagship Omarchy experience:

```sh
omarchy plugin add https://github.com/asdecided/omarchy-wayfinder.git --enable
```

Open Wayfinder in the Omarchy bar and choose **Set up Wayfinder**. The native
flow installs the checksum-pinned Router when it is missing, creates a
no-clobber local policy, validates it, and installs and starts the user service.
It needs no Rust, Cargo, hand-written unit file, or copied endpoint.

When a local runtime is present, the Router discovers model IDs only from fixed
loopback catalogs and proves a loaded model with one bounded public inference
probe. It never downloads, pulls, selects, or activates a model silently. If a
provider requirement is missing, the panel names the requirement and the next
safe action.

For a model managed by `omarchy models`, see the
[Omarchy Local AI endpoint contract](designs/WF-DESIGN-0023-omarchy-local-ai.md).
It includes a same-host destination example and the proposed gateway pairing API.

Point Codex, Claude Code, OpenCode, Pi, or Aider at the same loopback policy with
`wayfinder-router connect <client>`. See the
[verified coding-agent quick starts](docs/coding-agent-quickstarts.md), or run
`wayfinder-router open` to inspect local routing decisions.

Omarchy can launch Codex, Claude Code, or OpenCode through the same policy with
`wayfinder-router exec <client> -- <program>`. The no-write launcher validates
Router readiness and the client's wire capability first, applies only
process-local endpoint/model/placeholder-token overrides, and never falls back
to the direct provider. Pi remains on the reviewable `connect` path until its
CLI exposes a verified no-write endpoint override.

Add a hosted destination without changing Automatic using a reviewable
[`provider preset`](docs/hosted-provider-presets.md) fragment. The command
prints the official compatibility endpoint and an environment-variable
reference; it never writes a credential or edits routing policy.

Underneath the plugin, Wayfinder Router remains a portable Rust project with no
Omarchy runtime dependency. The scored decision path stays offline,
deterministic, and keyless; credentials are resolved only for delivery.

## Products

### Wayfinder for Omarchy

The Omarchy plugin is Wayfinder's flagship product surface. It installs the
checksum-verified Router release, manages its independent `systemd --user`
service, and exposes health, recent routes, model readiness, local-versus-hosted
usage, and savings in the native Omarchy bar.

The shell never becomes the routing authority and never takes custody of
provider credentials. Reloading or disabling the plugin does not interrupt the
Router. See the [plugin source](https://github.com/asdecided/omarchy-wayfinder)
and [Omarchy-first roadmap](roadmaps/WF-ROADMAP-0017-omarchy-first.md).

### Wayfinder Desktop

The native Swift macOS app provides:

- conversation-first Chat with locally persisted history;
- automatic or pinned model selection;
- Apple Foundation Models delivery on eligible Apple Silicon Macs;
- native Anthropic Messages destinations with bounded streaming/tool translation;
- opt-in ChatGPT account routing through a separately verified provider;
- OpenAI-compatible and Anthropic-compatible local gateway endpoints;
- native setup, connection, routing, privacy, and diagnostic surfaces.

Desktop releases use SemVer and `desktop-v*` tags. See
[`macos/WayfinderMac/Packaging/RELEASE.md`](macos/WayfinderMac/Packaging/RELEASE.md).

### Wayfinder for iPhone and iPad

The native iPhone and iPad roadmap is paused while the project focuses on the
Omarchy developer experience. Its accepted architecture remains recorded so
work can resume without changing the portable routing core or weakening
provider and privacy boundaries.

The governing contracts are
[`WF-ROADMAP-0016`](roadmaps/WF-ROADMAP-0016-native-mobile-v0.2.md),
[`WF-ADR-0047`](decisions/WF-ADR-0047-native-mobile-independence.md), and
[`WF-ADR-0048`](decisions/WF-ADR-0048-shared-routing-core-apple-embedding.md).
Mobile conversation persistence is governed by
[`WF-ADR-0049`](decisions/WF-ADR-0049-mobile-conversation-persistence.md).
The thread-first mobile interaction contract is
[`WF-DESIGN-0020`](designs/WF-DESIGN-0020-mobile-chat-shell.md).

### Portable Router

The Rust workspace contains the deterministic scoring core, configuration
parser, provider clients, bounded HTTP gateway, service integration, native XPC
clients, and command-line helper.

Build it with:

```sh
cargo build \
  --manifest-path rust/Cargo.toml \
  --package wayfinder-cli \
  --bin wayfinder-router \
  --locked
```

Then run:

```sh
printf 'Summarise this request' | rust/target/debug/wayfinder-router route -
rust/target/debug/wayfinder-router serve --host 127.0.0.1 --port 8088
```

SemVer `router-vMAJOR.MINOR.PATCH` releases (the `router-v*` tag line) also
provide checksum-verified native Linux archives for `x86_64` and `aarch64`.
These contain the same independent Router process used by the Omarchy
integration; installing an archive does not create or start a service or alter
provider credentials.

For a network-exposed deployment, do not publish the local surface. Mint a
virtual key and select the fail-closed managed data plane:

```sh
rust/target/debug/wayfinder-router keys new --id team-a
rust/target/debug/wayfinder-router serve \
  --surface data-plane --host 0.0.0.0 --port 8088
```

The managed listener contains inference, authenticated model discovery, and
minimal `/livez`/`/readyz` probes only. See
[Managed gateway deployment](docs/managed-gateway-deployment.md).

The gateway exposes:

- OpenAI-compatible: `http://127.0.0.1:8088/v1`
- OpenAI Responses compatibility: `POST /v1/responses` (bounded text, multi-turn, and
  function/custom tool contract used by Codex)
- Modality compatibility: explicit embeddings, image, audio, and batch capability contracts;
  non-text surfaces remain fail-closed until their reviewed adapters are enabled
- Anthropic-compatible: `http://127.0.0.1:8088`
- Health: `http://127.0.0.1:8088/healthz`

The scored decision remains offline, deterministic, and keyless. Credentials
are resolved only for delivery after the route is chosen.

## Container

```sh
docker build -t wayfinder-router .
docker run --rm -p 8088:8088 \
  --read-only --tmpfs /tmp --user 10001:10001 \
  -v "$PWD/config:/etc/wayfinder:ro" \
  -v wayfinder-state:/var/lib/wayfinder \
  wayfinder-router
```

The image is built from the Rust workspace and contains only the native gateway
plus its runtime certificates. It starts the authenticated managed data plane,
so `config/wayfinder-router.toml` must define at least one virtual key and model.
Configuration remains read-only; audit and savings state are written beneath
`/var/lib/wayfinder` by the unprivileged UID/GID `10001` process.

## Verification

```sh
cargo fmt --manifest-path rust/Cargo.toml --all -- --check
cargo test --manifest-path rust/Cargo.toml --workspace --all-features --locked
cargo clippy --manifest-path rust/Cargo.toml \
  --workspace --all-targets --all-features --locked -- -D warnings
swift test --package-path macos/WayfinderMac
node clients/shared/test/parity.mjs
```

## Repository map

```text
rust/                    native router, gateway, providers, and service crates
apple/                   shared Apple routing bridge package and build scripts
ios/                     native iPhone and iPad app (roadmap paused)
macos/WayfinderMac/      native Swift macOS app and release packaging
clients/shared/          JavaScript scorer mirror and golden parity corpus
decisions/               architecture decisions
designs/                 product and interaction contracts
roadmaps/                delivery plans and closeout records
docs/                    operational and release documentation
```

Wayfinder is licensed under Apache-2.0.
