---
date: 2026-12-02
topic: public-quest-log-draft
---
# Handoff: a public, iframe-ready quest log

## State

Mare built and published a read-only visual/integration draft for the public board:

- Draft: https://garden-sandbox.pages.dev/gardener-quest-log-ngqtl/
- Source: `cyborg-garden/garden-sandbox`, `sites/gardener-quest-log-ngqtl/` (sandbox commit `ed1a3fee8e70d578540696017a2b773d406c2373`).
- Source data: this repository's public `garden/state/threads.md` on `main`, read unauthenticated from GitHub's raw-content origin.
- Fallback: the exact three-item public board at commit `aa95993c4b2bdda3367beeeadf91e9d6506b217b`, clearly labelled as a 20 Nov 2026 bundled snapshot.

The draft uses the current Cyborg Garden ink-label style: its Archivo and Chivo Mono assets and licence texts, near-black/bone palette, rules, compact masthead, and existing LightEater still. It displays the board's actual Now / Next / Done lanes, task metadata and descriptions, keyboard-accessible task details, source links, manual refresh, and a local-only light/dark preference. Board content is rendered as text, not HTML.

No GitHub or Discord credentials are in the browser code. There are no board writes, analytics, backend, account flow, or main-website changes. This handoff deliberately leaves `state/threads.md` unchanged for gardener mining; it does not claim or close `#seed-01`.

This is a working hosted browser/iframe draft, **not yet a registered Discord Activity**. A normal Discord message embed does not execute an arbitrary iframe. No Discord application, URL mapping, client ID or Embedded App SDK integration was created.

The existing `GitDriver.index('board')` in `lib/drivers/git.js` already parses the board. A production export should reuse that implementation rather than treating the draft's defensive browser parser as a second production source of truth. The browser parser additionally displays `> reply:` lines and fails closed on duplicate IDs or unsupported task lines.

## Verification actually run

- Sandbox builder: `node tools/build.mjs`; this site was listed `live: true` with no problems. The builder also reported an unrelated pre-existing invalid folder name, `the-ward-route-b`; it was left untouched.
- Real Chromium browser pass driven by Playwright: 20 checks covering the public raw read, all three tasks, local fonts, 1280/390/320px layouts with no horizontal overflow, a real iframe, task dialog and keyboard focus restoration, theme persistence, skip-link focus behaviour, disclosure controls, offline fallback, safe rendering of markup-like task/reply text, live-read failure and recovery, empty and additional lanes without item loss or duplication, and a no-JavaScript snapshot.
- Automated `@axe-core/playwright` WCAG A/AA tags scan: zero reported violations. This is not a manual screen-reader or full accessibility audit.
- A mutation sanity check removed the live source constant from a served copy and confirmed that a broken live fetch cannot satisfy the live-read assertion.
- The initial deployed page plus CSS, JS, fallback, image and both font assets returned HTTP 200 through the browser; live source status and all three tasks appeared. No `X-Frame-Options` or `Content-Security-Policy` header is currently returned for this ungated public sandbox page.
- Browser inspection and screenshots of the deployed desktop page were completed. The site was not launched inside Discord itself.

## Next steps

1. Decide what may be public before wiring more than the current three public examples. Titles, descriptions and `> reply:` notes can become sensitive later. Prefer an allowlisted, reviewed public projection if the source board may ever contain private work. Never move a private board, repository token, or private replies into this public sandbox or browser JavaScript.
2. Choose the production data route: (a) keep the fixed unauthenticated raw public-board read if its freshness and client-side failure behaviour are sufficient, or (b) use `GitDriver.index('board')` in a trusted export job to produce versioned, allowlisted JSON with source commit and export time. Do not silently call a cached snapshot live. Include replies only after deciding their public contract.
3. If promoting this into Discord, get the app/configuration owner to register an Activity, set its root URL, configure the required URL mapping for the raw board or reviewed export, and integrate `@discord/embedded-app-sdk`. `ready()` requires no OAuth scopes for this public read-only board; preserve the ordinary browser view when the SDK is absent. Keep asset paths relative or preserve the sandbox base path in the mapping. Bump versioned CSS/JS asset filenames for subsequent releases.
4. Use `openExternalLink` for source/site links when the SDK is present. Keep Discord-provided identity out of any trust decision. Any future editing requires a separately designed, authenticated and authorized trusted service; do not grow it out of this static draft.
5. Before production, serve the intended Activity from a controlled host and set an explicit `Content-Security-Policy: frame-ancestors ...` for the intended Discord origin(s). The sandbox's ungated public pages are frameable by any origin; the sandbox strips per-site `_headers`, so do not add one locally and assume it was deployed.
6. Test the actual Discord desktop/mobile Activity proxy, URL mappings, safe-area values and external links. Those cannot be certified by the ordinary-browser iframe check.
7. Get Juniper's visual/product review before deciding whether to promote it. This board-first treatment does not resolve the existing open `D-2026-07-11-01` board-versus-herbarium choice.

The draft's `README.md` beside the site contains the implementation notes and Discord documentation links checked on 2 Dec 2026.
