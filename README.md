<p align="center">
  <img src="pangash-logo.png" alt="Pangash logo" width="140" />
</p>

<h1 align="center">Pangash</h1>

**Pangash — Sandboxed browser debug agent with team replay + Cursor MCP**

## The problem

A QA engineer finds a bug and writes "Checkout doesn't work." The developer can't reproduce it, asks for screenshots, console logs, the failing request, browser version, steps… and the ticket bounces back and forth for hours or days. The evidence existed in the QA's browser for a few seconds — and then it was gone.

## What Pangash changes

| Before | With Pangash |
| --- | --- |
| Text bug report + a screenshot | One link with video, console, network (with bodies), clicks and device info on one timeline |
| "Can you send me the logs?" | Every log and request is already in the replay, click one to jump the video there |
| Developer reproduces the bug manually | Developer watches the exact moment it failed |
| AI assistant guesses from a vague description | Cursor reads the real evidence through Pangash MCP and points to the cause |
| Paid SaaS, uploads to someone else's cloud | Free, runs on your own machine, share via a tunnel only when you choose |

## How it uses AI

Pangash turns a bug recording into context an AI coding agent can query. The Pangash MCP server gives Cursor read-only tools (`get_recording`, `get_console_logs`, `get_network_requests`, `get_network_request_body`, `get_user_events`, and more), so a developer can paste one replay link and ask *"why did this fail?"* — and the agent answers from the actual failing request and error, not from guesswork.

## Who benefits

- **QA:** report a bug in one click, no manual log collecting.
- **Developers:** get full context up front and fix instead of reproduce.
- **Teams:** one shared link, timestamped comments, works for one tester or a whole team, free.

## Demo

**Record any tab with the Pangash Chrome extension.** One click captures video, console, network and user actions together.

![Pangash Chrome extension popup open on a GitHub page](docs/images/extension-popup.png)

**Replay it with full DevTools context.** Every request, with headers and bodies (secrets redacted automatically), is lined up with the video and ready to share or hand to Cursor through MCP.

![Pangash replay viewer showing the Network tab and a JSON response inspector](docs/images/replay-viewer.png)

## Capturing a bug

There are two ways to capture. The **Docker sandbox** runs a page in headless Chromium inside a locked-down container. The **MV3 Chrome extension** records your own tab. Both also capture browser errors and line them up with the other captured evidence on one timeline.

## Features

- **Docker sandbox capture.** At `/sandbox` you open a URL in headless Chromium running in a hardened container (all capabilities dropped, read-only root filesystem, no host mounts, 2 GB / 2 CPU limits). Its network traffic goes through an egress proxy that only allows public addresses plus an allowlist (the demo shop `host.docker.internal:4010` by default). The worker records video (screencast frames encoded with ffmpeg), console, network, actions and resource samples over CDP.
- **MV3 Chrome extension capture.** It records the current tab, takes a screenshot, or captures the full page. `chrome.debugger` (CDP) collects console, network and errors, and an offscreen `MediaRecorder` records tab video as WebM. Stop opens the replay. `Alt+Shift+R` toggles recording.
- **Synced replay viewer** at `/r/<id>`: the video plus **Info**, **Console**, **Network**, **Actions** and **Comments** tabs. Click any event to seek the video, and use Follow, Widen/Split view, Copy as cURL, and plain-language steps you can copy as Markdown.
- **Shareable replay links.** **Copy link** gives a `/r/<id>` URL. No account is needed to view it. The **library** at `/library` lists, renames and deletes recordings with no login.
- **Timestamped comments.** Anyone viewing a replay can comment at the current playback time, and clicking a comment jumps to that moment.
- **Cursor MCP server** (`@pangash/mcp`, read-only) over stdio or `/api/mcp` (Streamable HTTP). Tools:
  `get_recording`, `get_console_logs`, `get_network_requests`, `get_network_request_body`, `get_user_events`, `get_events`, `get_metadata`, `get_screenshots`, `list_recordings` (needs the MCP token), and `get_frames` (registered but not implemented yet).
- **Built-in demo shop** on port 4010. Its checkout has deliberate bugs: `POST /api/orders` returns 500 `coupon_service_unavailable`, then a `TypeError` is thrown, and a promo image returns 404.
- **Local-first and free.** Postgres 16 runs in Docker, blobs are files in `data/blobs` behind a pluggable `BlobStore` (an S3 adapter is included), and no paid service is required.

## Setup (short)

### What you need installed first

| Dependency | Why | Install |
| --- | --- | --- |
| **Node.js 22+** | Runs the web app, CLI, and extension build | [nodejs.org](https://nodejs.org/) or `winget install OpenJS.NodeJS.LTS` |
| **Docker Desktop** (running) | Postgres + sandbox worker containers | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) — start it and wait until Engine is running |
| **Google Chrome** | Load the unpacked extension (optional for sandbox-only demos) | [google.com/chrome](https://www.google.com/chrome/) |
| **ngrok 3.5+** + free authtoken | Only needed for `--share` (public HTTPS link) | Download from [ngrok.com/download](https://ngrok.com/download) (prefer over winget), then one-time: `ngrok config add-authtoken <token>` from [dashboard](https://dashboard.ngrok.com/get-started/your-authtoken) |

### Run it

```powershell
git clone https://github.com/sjinnovation/pangash.git pangash
cd pangash
npm install
npm run pangash-run -- --share --demo
```

That one command creates `.env` if needed, starts Docker (Postgres + worker), migrates/seeds, builds MCP + extension when missing, starts the web app on **http://localhost:3847**, the demo shop on **http://localhost:4010**, and an **ngrok** public URL.

- Local only (no tunnel): `npm run pangash-run -- --demo`
- Stop containers later: `npm run pangash -- stop` (recordings stay; Ctrl+C stops Node/ngrok first)

### Share a bug with a developer

1. Leave `npm run pangash-run -- --share --demo` running. Copy the **Public Replay URL** from the terminal banner.
2. Record via **http://localhost:3847/sandbox** (target `http://host.docker.internal:4010`) or the Chrome extension.
3. On the replay page, use **Copy link** / **Copy MCP prompt** — they use the ngrok URL.
4. Developer opens the link and adds the printed Cursor MCP snippet (`https://<ngrok>/api/mcp` + `MCP_TOKEN`).

Free ngrok may show a one-time **Visit Site** page — click it once (not a Pangash login). Library has **no login**. MCP token is private. Sandbox start/stop stays on the QA machine while the tunnel is up.

More detail: [docs/SETUP.md](docs/SETUP.md). Without Docker, viewer only: `npm run dev:fixture` → <http://localhost:3847/r/goldenSandbox0000000001>.

## Repository structure

```
apps/web             Next.js app: home, /sandbox, /library, replay /r/<id>, REST API v1, /api/mcp
apps/extension       MV3 Chrome extension (WXT)
apps/worker          Sandbox worker: headless Chromium + CDP + egress proxy (Docker image)
apps/demo-shop       Buggy demo shop on :4010
packages/schema      Recording/event schema (zod), clock, redaction, golden fixtures
packages/capture-core  Shared CDP normalizer, clock, event sink, ingest client, action recorder
packages/db          Postgres schema, migrations, repository
packages/storage     BlobStore: filesystem (data/blobs) and S3 adapters
packages/mcp         Read-only MCP server (stdio + HTTP handler)
e2e                  Playwright fixture-viewer test
scripts              pangash-cli (the `pangash` command), setup, doctor, db-migrate, db-seed, dev-all, status, cleanup
docs                 Schema, setup, architecture, isolation, submission
```

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): system design and the single-clock event schema
- [docs/SETUP.md](docs/SETUP.md): local setup, extension, Cursor MCP, troubleshooting
- [docs/SUBMISSION.md](docs/SUBMISSION.md): hackathon submission
- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md): 3-minute demo script
- [docs/EVENT_SCHEMA.md](docs/EVENT_SCHEMA.md): the recording and event contract
- [LOCAL_SETUP.md](LOCAL_SETUP.md): detailed Windows setup notes

## Submission links

| Item | Link |
| --- | --- |
| Source repository | https://github.com/sjinnovation/pangash |
| Live URL | Pangash is local-first; run it with `npm run pangash-run -- --share --demo` and share through the ngrok tunnel URL it prints. |
| Demo video | Placeholder: demo video link to be added |

## Inspiration

Pangash is inspired by [Jam.dev](https://jam.dev). [Crikket](https://github.com/redpangilinan/crikket) was studied for ideas only. It is AGPL, and no Crikket code is used; Pangash is an original implementation.
