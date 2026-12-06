# Release Cleanup and README Design

## Intent

LiroxNotes has shipped 0.1.0 and 0.1.1 through release-please, with a
multi-arch distroless image on GHCR. Before pointing people at it, the
repository needs to look and read like a finished project: a README that sells
the app and gets a self-hoster running in minutes, documentation in one
predictable place, and no leftover scaffolding or development scratch in the
tree.

The audience is people self-hosting on a homelab, a VPS, or their own machine
exposed through a tunnel or reverse proxy. Contributors come second.

## Already done (do not redo)

- `Dockerfile` (musl-static server on `distroless/static:nonroot`), `compose.yaml`.
- `.github/workflows/ci.yml` (fmt, clippy, tests, wasm check, cargo-deny, image build).
- `.github/workflows/release.yml` (release-please, approval gate, amd64/arm64,
  GHCR push, provenance and SBOM attestations, server tarballs).
- `CHANGELOG.md`, `release-please-config.json`, `deny.toml`, dependabot.
- Passkey domains: asked during onboarding and stored in `/config`;
  `LIROX_RP_ORIGIN` / `LIROX_RP_ID` override. This replaces the earlier idea of
  a single `LIROX_PUBLIC_URL`; no new variable is needed.

## Goals

1. A polished, user-facing `README.md` with images.
2. Self-hosting documentation that covers the three real setups: local try-out,
   reverse proxy, and tunnel.
3. Documentation moved to `docs/`, with every internal link updated.
4. Development scratch, template leftovers and stray files removed.
5. Standard project files: `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`,
   and crate metadata.

## Non-goals

- No change to runtime behaviour, environment variables, config file names or
  volume layout. 0.1.x is released; renaming `LIROX_CONFIG_FILE` /
  `LIROX_APP_CONFIG` or the `/config` files would break existing installs.
  The two-file split is documented clearly instead. *(My call.)*
- No changes to the Dockerfile or workflows beyond fixing paths they reference.
- No desktop packaging or new distribution channels.
- No new product features.

## Anti-goals

- A README that is mostly a wall of environment variables. The full table
  moves to `docs/`; the README links to it.
- Breaking the agent tooling the maintainer works with (see "Keep").
- Losing information: anything deleted is either obsolete or recoverable from
  Git history, and anything still referenced is moved, not deleted.

## README structure

Order, top to bottom:

1. **Hero**: logo/wordmark banner image (light and dark variants via
   `<picture>` with `prefers-color-scheme`), one-line tagline
   ("A keyboard-first notes workbench, backed by your own Git repository"),
   badges: CI status, latest release, GHCR image, licence.
2. **Screenshot**: one large screenshot of the workbench with a real-looking
   note open.
3. **Why / features**: short bullets taken from `PRODUCT.md` and the CHANGELOG:
   keyboard-first with remappable keymaps, Markdown in CodeMirror, notes are
   plain files in a Git repo (local commits, explicit sync), passkey login,
   themes, self-hosted single container.
4. **Gallery**: 2–3 smaller screenshots: onboarding (domain step), command
   palette / keyboard overlay, a second theme (light vs dark).
5. **Quick start**: `docker run` against `http://localhost:8080`, then open
   the browser and complete onboarding.
6. **Deploying**: compose snippet plus pointers to the reverse-proxy and
   tunnel recipes in `docs/self-hosting.md`. One sentence on the HTTPS rule
   for passkeys.
7. **Configuration**: two or three most-asked variables, then a link to
   `docs/configuration.md`.
8. **Building from source / contributing**: one paragraph linking
   `CONTRIBUTING.md`.
9. **Licence**.

The current README content (dev setup, the full variable table, Git
credentials, release verification) moves out, not away; see the docs layout.

### Images

All images live in `docs/images/` and are referenced with relative paths so
they render on GitHub and in forks.

- **Banner**: no logo exists today. Create a clean SVG wordmark banner in the
  app's own visual language (colours and type from `crates/app/DESIGN.md` and
  the theme CSS), light and dark variants. *(My call; the maintainer may
  replace it with a real logo later.)*
- **Screenshots**: captured from the app actually running (built image or
  `just dev`), using a seeded demo workspace with a few realistic notes, not
  lorem ipsum and not the maintainer's data. PNG, 2x device scale, a
  consistent window size (around 1440×900), and the same demo content across
  all shots. How they are captured (Playwright, the browser tool, manual) is
  the builder's choice, but the capture should be repeatable: commit the demo
  workspace seed and a short note in `CONTRIBUTING.md` on regenerating
  screenshots.
- Animated GIF of the keyboard workflow: optional, only if it stays under
  about 5 MB.

## Documentation layout

```
README.md                user-facing landing page
CHANGELOG.md             unchanged (release-please owns it)
CONTRIBUTING.md          new: dev setup, just dev, tests, commit style, releasing
SECURITY.md              new: how to report vulnerabilities, supported versions
LICENSE                  new
PRODUCT.md               stays at root (impeccable reads it)
docs/
  self-hosting.md        docker run, compose, reverse proxy (Caddy example),
                         tunnel (Cloudflare Tunnel example), volumes and
                         ownership (uid 65532), upgrading, backups,
                         verifying releases (gh attestation)
  configuration.md       full environment variable table, /config vs /data,
                         config vs config.toml, keymap file, Git credentials
  architecture.md        from crates/app/ARCHITECTURE.md
  auth.md                from crates/app/ONBOARDING_AUTH.md
  api.md                 from crates/gateway/API.md
  releasing.md           from planning/stage-7-.../RELEASE_CHECKLIST.md
  images/                README and docs images
  superpowers/           stays: the maintainer's ongoing spec/plan log
crates/app/DESIGN.md     stays (impeccable reads it)
```

The content of moved files is kept as-is, except for fixing links and stale
paths (e.g. the README still says `liroxnotes/config` while code and the
container use `/config/config` and `config.toml`; documentation must match the
code).

The planning folder goes away, but anything still accurate and useful moves
first:

- `RELEASE_CHECKLIST.md` → `docs/releasing.md`.
- `KNOWN_ISSUES.md` follow-ups are already GitHub issues #9 and #10; link those
  from the README's roadmap line, or leave them out.
- `stage-2-technical-choices/SECURITY.md`: read it; move any statement that
  describes the shipped security model into `docs/auth.md` or `SECURITY.md`.
- Everything else in `planning/` (stages 1–6) is historical design work and is
  deleted (still in Git history).

## Removals

| Path | Why |
|---|---|
| `crates/gateway/` (whole directory) | No `Cargo.toml`, not a workspace member, nothing references its code. `API.md` moves to `docs/api.md` first. |
| `crates/gateway/http/.env` | Env files must not be committed. |
| `crates/.DS_Store`, `crates/gateway/.DS_Store`, `crates/shared/.DS_Store` | Already ignored but tracked. |
| `.browser-runtime/` | Test notes from browser sessions. |
| `.superpowers/sdd/` | Per-task subagent reports; the specs and plans in `docs/superpowers/` are the durable record. |
| `.impeccable/mocks/` | Throwaway design mocks. Keep `.impeccable/config.json` and `.impeccable/surfaces/`. |
| `planning/` | See above. |
| `crates/app/README.md` | Unmodified Dioxus template boilerplate. |
| `crates/app/assets/header.svg` | Dioxus template asset, unused. |
| Root `Dioxus.toml` or `crates/app/Dioxus.toml` | Two configs; keep the one `dx` actually reads for `-p liroxnotes-app` and fold any needed settings into it. The builder verifies which by building. |
| Root `tailwind.config.js` | Tailwind v4 is configured in CSS (`@import "tailwindcss"`); remove it if the compiled CSS is identical without it. If it is still used, keep it. |

Add to `.gitignore`: `.browser-runtime/`, `.superpowers/`, `.impeccable/mocks/`,
`*.env` / `.env`.

## Keep

- `AGENTS.md`, `CLAUDE.md`, `crates/app/AGENTS.md`, `.opencode/`, `.codex/`,
  `.agents/`: the maintainer works with OpenCode and Codex. `.agents/skills`
  and `.opencode/skills` look like duplicates but differ (different skill sets
  and impeccable variants), so both stay. *(My call.)*
- `docs/superpowers/` specs and plans, which are still being written.
- `PRODUCT.md` at the root and `crates/app/DESIGN.md`, because the impeccable
  tooling loads them from there.

Update every reference to moved files: root `AGENTS.md` (API docs now
`docs/api.md`), `crates/app/AGENTS.md` (architecture link), `PRODUCT.md`
(links to architecture and `planning/`), `crates/app/ONBOARDING_AUTH.md`
(gateway link), README (release checklist link).

## Repository metadata

- `[workspace.package]` gains `license`, `repository`
  (`https://github.com/yoramdelangen/lirox-notes`), `description`, and
  `homepage` if wanted; crates inherit with `.workspace = true`; mark them
  `publish = false`. That they are not published to crates.io is my call.
- Licence details are in the "Licence" section below.

## Constraints

- CI must stay green: `cargo fmt --check`, clippy (both feature sets, `-D
  warnings`), tests (both feature sets), wasm check, cargo-deny, image build.
- release-please owns `CHANGELOG.md` and the version strings; don't edit them
  by hand.
- Use Conventional Commits (`docs:`, `chore:`), because release-please derives
  the changelog from them. Docs and cleanup should not trigger a feature bump.
- Per `AGENTS.md`, the API reference stays authoritative; it only moves to
  `docs/api.md`.

## Verification

- All CI commands pass locally; `docker build .` succeeds; `just dev` still
  starts the app.
- `grep` finds no remaining references to `crates/gateway`, `planning/`,
  `ARCHITECTURE.md`/`ONBOARDING_AUTH.md` at their old paths, or
  `liroxnotes/config`.
- A Markdown link check (e.g. lychee in offline mode) passes for `README.md`,
  `CONTRIBUTING.md`, `SECURITY.md` and `docs/**/*.md`.
- The README renders correctly on GitHub in light and dark mode: images load
  and badges resolve.
- The quick-start command in the README, run as written, reaches the onboarding
  screen.

## Left to the builder

- Exact README wording, badge provider (shields.io is fine), and the screenshot
  capture tooling.
- Demo workspace content.
- Caddy and Cloudflare Tunnel example details.
- Commit granularity (suggested: one commit per removal group, one for the docs
  move, one for the README and images).

## Licence (maintainer's decision)

The maintainer's terms: nobody but the maintainer may sell LiroxNotes; anyone
may use it privately; people at companies may use it on a personal level.

Licence: **PolyForm Noncommercial 1.0.0** (`PolyForm-Noncommercial-1.0.0`).
It allows personal and other noncommercial use, modification and sharing, and
forbids commercial use. As copyright holder the maintainer can still sell it
or grant commercial licences separately. *(Choice of this specific licence is
my call.)*

Consequences the builder must carry through:

- `LICENSE` holds the unmodified PolyForm Noncommercial 1.0.0 text, plus the
  required notice line `Required Notice: Copyright <year> Yoram de Langen`
  (confirm the exact name with the maintainer).
- `license = "PolyForm-Noncommercial-1.0.0"` in `[workspace.package]`; crates
  are `publish = false`.
- The README describes the project as **source-available**, never "open
  source" (this licence is not OSI-approved), with a short plain-language
  summary: free for personal use; commercial use needs a licence from the
  maintainer; contact through a GitHub issue.
- `deny.toml`: the `allow` list governs dependencies and stays permissive. Set
  `[licenses.private] ignore = true` so the workspace's own crates are not
  checked against that list.
- Dockerfile label `org.opencontainers.image.licenses="PolyForm-Noncommercial-1.0.0"`.
- `CONTRIBUTING.md`: contributions are accepted only if the contributor agrees
  that the maintainer may relicense them, including commercially. Without that,
  the maintainer could not sell versions that contain other people's code. A
  short statement that opening a PR means agreement is enough for now.
  *(My call; a formal CLA can come later.)*

## Security reporting (maintainer's decision)

`SECURITY.md`: report vulnerabilities by opening an issue in the GitHub
repository. Only the latest release receives fixes. *(Supported-versions policy
is my call.)*
