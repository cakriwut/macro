# Self-hosting

How the self-hosted build differs from a local stack, and how to configure it.
A self-hosted stack is the [local stack](../development/running-locally.md)
published on a real origin: the same Compose services, orchestrated by the same
`xtask_local`, built in self-host mode. The features it adds are listed in
[Self-hosted Macro](../architecture/self-hosted.md).

## Self-host mode

`MACRO_SELFHOST_PUBLIC_ORIGIN`, present when `xtask_local` is compiled, turns the
mode on. The values come from `option_env!`, so a build without them behaves like
upstream. Keep them in a Cargo `[env]` table outside the checkout, such as
`~/.cargo/config.toml`:

```toml
[env]
MACRO_SELFHOST_PUBLIC_ORIGIN = "https://macro.example.com"
MACRO_SELFHOST_STAFF = "admin@example.com"
```

The mode is in `tooling/xtask/crates/xtask_local/src/local/selfhost.rs`. With it on:

- The stack does not start without the four [identity secrets](#identity-and-secrets).
- `just run_local` always starts in the background and keeps the volumes. An
  attached start, which wipes them, is never used.
- `just run_local --fresh` and `just stack up` are refused, because both delete all data.
- The authentication service is built without the two local features that return
  login codes to the browser and switch off the login rate limits.
- The proxy follows the [published rules](#the-published-proxy).
- The code sandbox runs under [its own AppArmor profile](#code-sandbox).

`just destroy_local`, `just stack down` and `just reset_local` are not refused.
They delete data on a self-hosted stack as they do on a local one.

## Where settings go

| Kind | Read by | Put it in |
| --- | --- | --- |
| Compile time | `xtask_local`, `macrod` and the web bundle, when they are built | The Cargo `[env]` table, or the build's environment |
| Host | `xtask_local`, when it runs | The environment it runs in; a Cargo `[env]` value also reaches it through `cargo run` |
| Run time | The services, when they start | The file passed with `--env-file` |

A variable in the shell reaches the services only if the generated environment
already has that name. Most names below are not in it, so use `--env-file`. Its
values win over the generated ones.

A file `/etc/macro/services/<compose name>.env` goes to that one container, over
the shared environment. Use it for a secret the other services must not hold. It
is read when the Compose files are generated, for the Rust services only
(`service_env_file`).

The public origin, staff list and support address are needed both at compile time
and at run time. `xtask_local` does not copy them to the services.

## Settings

"Unset" is what happens without the setting.

### Identity and secrets

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACRO_SELFHOST_JWT_SECRET` | Compile | Signs and checks access tokens | The stack does not start |
| `MACRO_SELFHOST_FUSIONAUTH_API_KEY` | Compile | FusionAuth's API key | The stack does not start |
| `MACRO_SELFHOST_CLIENT_SECRET` | Compile | The OAuth client secret of the Macro application in FusionAuth | The stack does not start |
| `MACRO_SELFHOST_INTERNAL_AUTH_KEY` | Compile | The key services and FusionAuth's webhooks use between themselves | The stack does not start |
| `MACRO_SELFHOST_MCP_GOOGLE_IDP` | Run | The FusionAuth identity provider behind Google in the MCP sign-in | `google_gmail` |
| `MACRO_SELFHOST_MCP_MICROSOFT_IDP` | Run | The same for Microsoft | `microsoft`, left out of the chooser when FusionAuth has none |

Each of the four secrets needs at least 32 characters. Commands that only build
do not check them, so a build machine can use placeholders.

The start check covers these four only. The generated environment has other
secrets and placeholders, which are meant for local use. Set your own for all of
them in the env file before you publish a stack. They are written in
`tooling/xtask/crates/xtask_local/src/local/local_env.rs`.

An identity provider named in a `_IDP` setting must exist, and so must the
default Google one. Otherwise the agent harness does not start.

### Public origin and proxy

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACRO_SELFHOST_PUBLIC_ORIGIN` | Compile | Turns the mode on. The origin of redirects, MCP URLs, static files and app links, and the only one the proxy accepts | Self-host mode is off |
| `MACRO_SELFHOST_PUBLIC_ORIGIN` | Run | Invite links, the home link in email and the first commit's author in agent repositories (`agents@<host>`). Limits connectors and custom MCP servers to public addresses | Links point at a local address, and addresses inside the network are allowed |
| `MACRO_SELFHOST_STATIC_FILE_CDN` | Compile | Where the proxy redirects static file downloads | Downloads answer 404 |
| `MACRO_SELFHOST_FLAGPIG_BIND` | Host | The address flagPig listens on: the Docker host gateway's IP. A wildcard, loopback or multicast address is refused | flagPig, and so the stack, does not start |

Write the origin as a full URL, `https://macro.example.com`, with no path.

Three addresses are not derived from it and stay on `localhost` unless the env
file sets them: `BASE_URL` (account-link callbacks and verification links),
`FUSIONAUTH_PUBLIC_URL` and `FUSIONAUTH_OAUTH_REDIRECT_URI`. The proxy has no
route to FusionAuth.

### Models

One OpenAI-compatible endpoint can serve models the deployment has no provider
key for. All of these are read at run time.

| Setting | Effect | Unset |
| --- | --- | --- |
| `MACRO_SELFHOST_LLM_BASE_URL`, `MACRO_SELFHOST_LLM_API_KEY` | The endpoint (`…/v1`) and its key. Both are needed. Its models route as `custom/<model id>` | No custom endpoint; the other settings that use it do nothing |
| `MACRO_SELFHOST_LLM_MODELS` | Models added to the picker: `<model id>[=<label>]`, separated by commas | None added |
| `MACRO_SELFHOST_LLM_HIDE_PROVIDERS` | Providers left out of the picker, such as `anthropic,openai` | None hidden |
| `MACRO_SELFHOST_LLM_ALIASES` | Sends other providers' models to the endpoint, below | Each model goes to its own provider |
| `MACRO_SELFHOST_LLM_ALIASES_UNPRICED` | `true` records the usage of models Macro prices per call without that price. Set it when aliases cover them, or their calls are refused | Priced per call |
| `MACRO_SELFHOST_DEFAULT_MODEL_CAP` | `sonnet` or `haiku`: the highest Claude tier a runtime's picker starts on, and the model Auto uses for hard prompts. Every model can still be picked | No cap |
| `MACRO_SELFHOST_SUGGESTION_MODEL` | The model that writes and checks suggestions and runs drafted routines | The free plan's model |
| `MACRO_SELFHOST_TRANSCRIPTION_MODEL` | Dictation on the endpoint. It must answer `verbose_json` with `text` and `duration` | OpenAI `whisper-1` |
| `MACRO_SELFHOST_EMBEDDING_MODEL` | Embeddings that find duplicate tasks. It must return 1536 dimensions | OpenAI `text-embedding-3-small` |
| `MACRO_SELFHOST_RERANK_MODEL` | Reranking for duplicate tasks, at `<base URL>/rerank` in Cohere's format | Cohere |

Alias rules are separated by commas:

```
anthropic/claude-opus-5-5=vendor/opus,google/*=vendor/*
```

The left side is a model, or `<provider>/*` for all of a provider's. In the target,
`*` stands for the model name. An exact rule wins over a provider's. Malformed
rules are skipped. The model router and the AI editing worker read the same rules.
A turn on an agent's own provider key ignores them.

The router is `crates/ai/primitives/agent_loop/src/model/router.rs`; the picker is
`crates/ai/sessions/agent_inmem/core/src/models.rs`.

### Mail

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `SMTP_HOST`, `SMTP_PORT` | Run | The relay for notification and account email | The generated environment names Mailpit, port 1025. Blank `SMTP_HOST`: Amazon SES |
| `SMTP_USERNAME`, `SMTP_PASSWORD` | Run | With both, STARTTLS and sign-in. Set both for any relay outside the host | No encryption and no sign-in, as Mailpit expects |
| `NOTIFICATION_SENDER_ADDRESS` | Run | The sender of notification email. Mail from it counts as Macro's own | `no-reply-local@<SENDER_BASE_ADDRESS>` |
| `MACRO_SELFHOST_AUTH_MAIL_FROM` | Run | The sender of account email: verification links and merge codes. Agents' programs cannot read mail from this address | `auth@macro.com`, which a relay usually refuses |
| `MACRO_SELFHOST_EMAIL_ASSETS` | Run | The base URL of `macro-wordmark.png` and `macro-mark.png` in email | Images load from Macro's hosts |

FusionAuth sends login codes itself. These settings do not change it: its first
setup points at Mailpit, so configure a relay and sender in FusionAuth too. Use
the same sender there as in `MACRO_SELFHOST_AUTH_MAIL_FROM`, which also keeps
login codes hidden from agents' programs.

Branding is replaced as each email is sent, in the template's own links only
(`crates/platform/selfhost_brand`). Over SMTP, notification email carries no SES
configuration set.

### Staff and support

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACRO_SELFHOST_STAFF` | Compile | Who the web app shows staff pages to | Nobody |
| `MACRO_SELFHOST_STAFF` | Run | Who the services treat as staff | Macro's own domain. Always set it; an empty value means nobody |
| `MACRO_SELFHOST_SUPPORT_EMAIL` | Compile | The support and abuse address in the app | Macro's addresses |
| `MACRO_SELFHOST_SUPPORT_EMAIL` | Run | The support address in email | Macro's address |
| `MACRO_SELFHOST_SUPPORT_CHANNEL` | Run | `off`: a new account gets no support channel | Each new account gets a channel with Macro's own staff |

The staff list has exact addresses and whole domains, separated by commas. A
domain does not cover its subdomains. Staff can set the system status, create
invite links, change AI prices, and use the sandboxed coder and the agent egress
proxy. The services decide; the web app only hides what would be refused.

### Storage and AWS

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACRO_SELFHOST_REAL_AWS` | Run | Exactly `true` sends AWS clients to AWS, although the generated environment names LocalStack | LocalStack |
| `AWS_REGION` | Run | The region, with the setting above | `us-east-1` |

With real AWS, also set the credentials, buckets, queues, tables and KMS keys: the
generated ones belong to LocalStack.

The gate is in `crates/aws/macro_aws_config`. The agent harness builds the
address it reads attached images from out of `LOCAL_AWS_URL` and does not check
the gate.

Integrations and connectors have settings of their own, in
[Integration accounts](../architecture/integration-accounts.md#settings) and
[Connectors](../architecture/connectors.md).

### Suggestions

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACRO_SELFHOST_SUGGESTION_FLAGS` | Run | Flags, separated by commas, that are on for everyone in suggestions and routine suggestions. Those services then read no other flag source | The stack's flag source |

With flagPig this is not needed. It is for a stack on PostHog flags without a
working key.

### macrod

| Setting | When | Effect | Unset |
| --- | --- | --- | --- |
| `MACROD_SELFHOST_ORIGIN` | Compile | The deployment a `macrod` binary connects to by default. It also turns self-update off | Macro's production, with self-update |
| `MACRO_SELFHOST_MACROD_FEED` | Compile | `<organization>[/<project>]/<feed>`: the Azure Artifacts feed the app's install steps name | The app shows the upstream installer |

### Set by the build

`xtask_local` passes these to the web build. Do not set them yourself.

| Variable | From |
| --- | --- |
| `VITE_SELFHOST` | `true` in self-host mode |
| `VITE_SELFHOST_STAFF`, `VITE_SELFHOST_SUPPORT_EMAIL`, `VITE_SELFHOST_MACROD_FEED` | The compile-time settings of the same name |
| `VITE_SELFHOST_DRIVE_SIDEBAR_DATABASES` | `true` in self-host mode |
| `FLAGPIG_BIND` | `MACRO_SELFHOST_FLAGPIG_BIND`, for the flagPig process |

## The published proxy

The stack's Caddy proxy (`tooling/xtask/crates/xtask_local/src/local/proxy.rs`)
serves the app and its APIs on one origin. In self-host mode:

| Request | Answer |
| --- | --- |
| An `Origin` other than the public origin | 403. `Origin: null` passes on `/mcp/authorize` and `/mcp/email-sign-in` only, where the MCP sign-in checks the post itself |
| `/mailpit` | Not routed |
| `/local-storage` | 403 |
| `/static-file/api/*`, `/static-file/internal/*` | The static file service |
| Other `/static-file/*` | A redirect to the CDN, or 404 without one |
| `GET /flagpig/api/flags` | The flag values the web app needs |
| Other `/flagpig` paths | 404 |

A local stack accepts every origin instead. Open a self-hosted one only at its
public origin.

The proxy's certificate is signed by the checked-in development authority, so put
a proxy with a public certificate in front. Let only the stack proxy's port be
reached from outside: Compose publishes other ports on the host, and these rules
do not cover them.

## Feature flags

flagPig serves the flags, as on a [local stack](../development/running-locally.md#feature-flags):
each at its `local` value in `feature-flags.json`, on or off for everyone. Its
dashboard is not published. On the host, use:

```bash
just flagpig list
just flagpig set enable-support on
just flagpig save
```

`set` applies at once to the app and the services, but lasts only until flagPig
restarts, which every start and every [adopted build](#prebuilt-builds) does.
`save` writes the overrides to `feature-flags.json.local` beside the declarations.
Keep that file when you replace the checkout.

## Code sandbox

Code mode needs unprivileged user namespaces, which some hosts restrict with
AppArmor. A local stack lifts the restriction for the whole host. A self-hosted
one keeps it: the code execution container alone runs under the AppArmor profile
`macro-code-sandbox`, which must allow them
(`tooling/xtask/crates/xtask_local/src/local/gen_compose.rs`).

The profile is not part of the source. Load it on the host before you start the
stack. More on the sandbox is in
[Code execution](../architecture/code-execution.md).

## Prebuilt builds

A host does not have to compile. Build on another Linux machine, with the same
compile-time settings and placeholder secrets:

```bash
just x build-services --release-out /srv/stack/bin
just x build-frontend --out /srv/stack/frontend
```

`--release-out` builds every service with the release profile. It works only in
self-host mode. The binaries load libraries from the Nix store, so the host needs
the same store paths: export their closure with `nix-store --export` and import it
there.

Then adopt the build on the host:

```bash
just run_local rebuild --binaries-dir /srv/stack/bin \
  --frontend --frontend-dir /srv/stack/frontend
```

This checks that no binary is missing, rewrites the Compose files and the proxy's
routes, restarts flagPig, and recreates the services and the proxy. Volumes stay.

- The stack must already serve a static bundle: start it with
  `just run_local --static-frontend`.
- It does not run database migrations. Back up the database and apply them first.
  Starting a stopped stack applies them; starting a running one does nothing.
- The directory's path is how a new build is recognised. Use a new directory for
  each build; the same path is reported as unchanged and left as it is.
- `--frontend-dir` needs `--frontend`, and `--services` cannot be combined with
  `--binaries-dir`.

### The image pipeline

`.azure-pipelines/selfhost-stack.yml` automates this. Each push to the self-hosted
branch builds the binaries and the bundle on a persistent builder and packs them,
with the Nix closure, into one image. The image is tagged with its version and
with the hash of the source tree, so a host that has the same tree finds its
build. A second stage publishes the patches the host's deployment applies. Service
secrets never reach the pipeline.

## macrod

The public releases of `macrod` connect to Macro's own servers. A self-hosted one
is built with `MACROD_SELFHOST_ORIGIN`. Without a `[macro]` table in its config
it uses `<origin>/agent-harness`, `<origin>/dss` and `<origin>/app`.

`.azure-pipelines/macrod.yml` builds it for Linux and macOS (x86_64 and arm64) and
Windows (x86_64). It publishes one package: an archive and checksum per platform,
`latest.json` and both installers. With `MACRO_SELFHOST_MACROD_FEED` set, the app's
runtime setup page shows the commands that download that package and run its
installer.

Run from the package, `install.sh` and `install.ps1`:

- check the archive against its checksum and install it
- write `~/.macrod/macrod.toml`, or a named profile with `MACROD_PROFILE`, with
  self-update off
- leave a config that already has `[macro]` or `[credentials]` as it is; use a new
  profile for a second deployment
- accept `MACRO_URL` to name another origin
- do not install the background service or set up MCP; run
  `macrod service-unit install` and `macrod setup-mcp` afterwards

To update, download the new package and run the installer again.

## Differences in the app

- **Settings → Downloads** is hidden. Macro's desktop and mobile apps connect to
  Macro's own servers.
- **Help → Book a call** and the trust panels in onboarding are hidden.
- MCP setup shows `<origin>/mcp/mcp`. Invite and meeting links use the
  deployment's own host.
- Logging out returns to the app, not to a FusionAuth page.
- The bundle is built as a local one, so routes and tools for local stacks are on.

### Databases in Drive

Drive's **New** menu lists **Database** second, after **Document**. The redesigned
sidebar has a **Databases** section with a **+** that creates one.

The section is meant to list every database the person can open, but it stays
empty while the redesign is on: Drive does not load the list there
(`apps/web/src/features/drive-view/drive-view.tsx`). Open databases from Drive's
list, from favorites or by search.

### Installable web app

A browser can install the app to a desktop or home screen. The proxy serves what
that needs at the root of the origin: `/manifest.json`, `/sw.js` and the icons.
The installed app opens `/app/` in its own window.

- The service worker registers over HTTPS only.
- It keeps the manifest and the origin's PNG, SVG and ICO files, and serves those
  from its cache first. Everything else comes from the network, so it does not
  make the app work offline. After changing an icon, change `CACHE_NAME` in
  `apps/web/public/sw.js`.
- The manifest is requested with cookies, so the app can be installed behind a
  proxy that asks people to sign in.

## What is not available

| Missing | Why |
| --- | --- |
| Text search inside PDF and Word files | Self-hosted builds keep the local stack's `no_pdf` feature, which skips them |
| A sign-up allowlist | The stack runs as the `local` environment, which does not read one. Limit who can reach the stack in front of the proxy |
| Email Focus and the MCP server for ChatGPT | Their services are not part of the stack |
| Flags per person or per group | flagPig knows only on and off |
| Call transcription, without more setup | It needs a LiveKit project and its own agent. `services/transcription_service/livekit.selfhost.toml` names them; the upstream deploy script handles only `dev` and `prod` |

Stand-ins still start as on a local stack. Without real credentials for Google,
Microsoft, Gemini, CapSolver or agent mailboxes, an emulator answers in that
provider's place. Set the real credentials before you publish the stack.
