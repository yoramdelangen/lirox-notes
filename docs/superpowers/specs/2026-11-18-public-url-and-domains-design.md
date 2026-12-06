# Public URL and Domains Design

## Intent

Running LiroxNotes behind a Cloudflare Tunnel or reverse proxy should need no
URL environment variables and no knowledge of WebAuthn terms (origins, RP ID).
The owner types the address they open LiroxNotes on; everything else follows.
Opening it on another address later (a LAN name, a second tunnel, localhost)
is one "add a passkey here" step, not a reconfiguration.

Builds on `2026-11-02-onboarding-domains-design.md` and replaces its
multi-row domain list in onboarding. Overlaps with point 3 and 6 of
`2026-11-02-hosted-frontend-design.md` (adding and managing domains); this
design settles those for the self-hosted case.

## Decided by the user

- Easy and low-hassle above flexibility.
- Onboarding asks for **one** public URL; no list, no RP ID choice.
- That URL is the canonical app URL and sets the passkey domain.
- If the owner is on a different address (e.g. `localhost` while entering the
  tunnel URL), the URL is saved and they are sent to it to create the passkey.
- More domains are added later from settings; each new domain gets its own
  passkey, so any address works (no "same parent domain" rule for the user).
- `LIROX_RP_ORIGIN` / `LIROX_RP_ID` stay as optional overrides.

## Goals, non-goals, anti-goals

Goals: a single onboarding question; any later address usable after one
passkey prompt; existing installs keep working untouched.

Non-goals: a separately hosted static frontend, CORS, cross-site cookies
(still `2026-11-02-hosted-frontend-design.md`); WebAuthn related-origin
requests (`/.well-known/webauthn`), because browser support is incomplete.

Anti-goals: the owner having to understand origins, ports or RP IDs; any way
to lock the owner out (removing the domain in use, changing the primary URL
while no other domain has a passkey); letting anyone add a domain without
being signed in on an existing one.

## Part 1: one public URL in onboarding (built)

- Domain step shows one field, "Public URL", prefilled with
  `window.location.origin`. Validation is unchanged (`https`, or `http` for
  `localhost`; no IPs; path dropped).
- The URL may differ from the page's address. The server accepts it when the
  request is same-origin (`Sec-Fetch-Site: same-origin`) or its `Origin` is
  the URL itself. A cross-site page can therefore not set the domains of a
  fresh install.
- While no passkey exists the URL can be changed any number of times.
- When the page's origin is not one of the configured origins, the passkey
  and login screens are replaced by: "Your passkey lives on <url>. Open it
  there to continue." with an "Open <url>" link. Before the first passkey
  (stored source only) a "Change URL" button returns to the domain step,
  prefilled with the stored URL. Auto-login is not attempted on such a page.
- Installs with several stored or environment origins keep them; the form
  only ever submits one.

## Part 2a: change the public URL in settings (built)

- Settings → Account shows "Public URL"; clicking it edits it in place,
  prefilled with the current URL. Read-only when set by the environment.
- Saving keeps the RP ID: the new URL must be that host (any port) or a
  subdomain of it. The previous URLs stay allowed, so the address in use keeps
  working. A different host is refused with "needs a new passkey"; that is
  part 3.

## Part 2: domains in settings (planned)

- Settings gains a **Domains** section (signed-in only): the primary URL first,
  then other domains, each with "passkey: yes/no" and the date added.
- **Add domain**: enter a URL (same validation as onboarding). The server
  stores it as pending and returns a one-time link
  `<new url>/?add-passkey=<code>` (code: random, single use, 15 minutes).
  The owner opens the link (copy button, and "open" when on the same device).
- **Remove domain**: not allowed for the domain the request comes from, nor
  for the last domain that has a passkey.
- **Make primary**: any domain that has a passkey can become the primary
  (canonical) URL. Secure cookies follow the domain of the request instead of
  the primary URL.
- Hidden (read-only list with a note) when domains come from the environment.

## Part 3: a passkey per domain (planned)

- Every domain has its own RP ID: its host. Credentials record the RP ID they
  were created for; existing credentials get the RP ID in effect when the
  migration runs (the current stored/env/default RP ID).
- The server builds the `Webauthn` instance for the request's origin (looked up
  in the domain list, falling back to refusal) rather than one global
  instance. Login offers only credentials for that RP ID.
- Visiting `?add-passkey=<code>` on a pending domain shows "Add a passkey for
  this address"; registering consumes the code, marks the domain active and
  signs the session in on that domain. Registration without a valid code stays
  closed once onboarding is complete (as today).
- A domain with no passkey shows the "open <primary url>" screen from part 1
  plus "add this address from settings there".
- The old "extra origins must be the same host or a subdomain" rule disappears
  for stored domains; environment overrides keep their single-RP-ID meaning.
- *(My call.)* A domain is an origin (`scheme://host[:port]`) with an RP ID.
  A new origin whose host equals an existing RP ID or is a subdomain of it
  **reuses that RP ID**: its passkeys already work, so it is active right away
  with no code step. Only an origin outside every known RP ID gets its own RP
  ID (its host) and goes through `?add-passkey`. Existing stored origins keep
  the stored `rp_id`; nothing is re-keyed, so no existing passkey breaks.
- *(My call.)* "passkey: yes" means at least one credential exists for the
  domain's RP ID. The lockout rules count RP IDs with a credential, not
  origins.
- *(My call.)* Sessions become one per sign-in (device and domain) instead of
  one global `session.json`. Login adds a session, logout ends only the
  current one, and registering on a new domain does not sign out the domain
  the owner came from. The single existing session migrates as the first
  entry.
- *(My call.)* Installs on the legacy `Default` source (no `domains` file):
  the first "add domain" writes the two legacy origins out as stored domains
  with RP ID `localhost` (passkey: yes) before adding the new one. Until then
  the settings list shows them read-only.

## Constraints

- Storage stays in `<config dir>` files written atomically; the `domains` file
  gains per-domain fields in a backward-compatible way (old files still load).
- `crates/gateway/API.md` is updated for every server function change.
- CI: fmt, clippy on both feature sets, tests, wasm check.

## Left to the builder

- Exact wording and layout of the settings section (follow `DESIGN.md`).
- File format for pending domains and codes.
- Whether parts 2 and 3 ship together (they are only useful together for
  unrelated domains; part 2 alone covers same-RP-ID ports and subdomains).
