---
date: 2026-12-02
topic: public-quest-log-draft
---
# Handoff: a public, iframe-ready quest log

## State

Mare built and published a read-only visual/integration draft for the public board:

- Draft: https://garden-sandbox.pages.dev/gardener-quest-log-ngqtl/
- Source: `cyborg-garden/garden-sandbox`, `sites/gardener-quest-log-ngqtl/` (sandbox commit `f46623a7ad38dddfe23880b80b92c8a3b435d01a`).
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
- A mutation sanity check rewrites a served copy of the post-fetch status assignment to use the stale state unconditionally, verifies that the probe actually altered the code, and confirms that the live-state assertion times out rather than accepting the false freshness state.
- The initial deployed page plus CSS, JS, fallback, image and both font assets returned HTTP 200 through the browser; live source status and all three tasks appeared. No `X-Frame-Options` or `Content-Security-Policy` header is currently returned for this ungated public sandbox page.
- Browser inspection and screenshots of the deployed desktop page were completed. The site was not launched inside Discord itself.
- A subsequent independent review found misleading cached-read wording, silent reply truncation/misattribution, malformed task lines being skipped, and popup-dependent iframe links. The local revision now rejects malformed or excessive content without truncating, preserves a rejected read's last good board with an explicit cached label and fetch age, retries visible pages once a minute and on visibility return, and navigates external links in the same iframe when no popup permission exists. Its browser parser accepts task IDs matching `[A-Za-z0-9][A-Za-z0-9._:-]{0,79}`; a production export should use gardener's parser as authority or define an explicit shared schema rather than diverging silently.
- The second audit found that the cached age was recalculated only when a refresh was attempted, a footer collision at 840px, and `# Board` being accepted after unrelated prose. The current revision recalculates cached age on the visible-page timer, lets the intermediate-width board tools/footnotes wrap, and permits `# Board` only as the optional first meaningful line. Regression coverage includes automatic age advancement, 701/840/1000px metadata, and misplaced/repeated document titles.
- Two delayed independent audits subsequently found that whitespace, arbitrary HTML, or proxy-error HTTP 200 responses with no recognized lane could replace the board with a freshly labelled empty view; a checkbox-shaped line missing its closing bracket could also be dropped. Both reproduced against `app.v2.js`. The earlier no-blocking-findings report therefore did not clear these cases. `app.v3.js` now rejects responses with no recognized lane and all unmatched checkbox-shaped lines; a rejected refresh preserves the last good board and cached label. Valid empty lanes inside a recognized board still render. Its read lock no longer doubles as the timer lock, so a skipped duplicate request cannot freeze age updates.
- Sandbox `97da85fdca5b59afbc9f432eda317efd7e292cea` was pushed to `main`; GitHub Actions run `46970879991` completed successfully, including the build/deploy job. The live page then returned `app.v2.js` with HTTP 200 and contained the tested preamble/timer changes. A fresh browser showed the fetched-from-source state, actual fetch time and age, and exactly three non-duplicated tasks. A real cross-origin iframe loaded the deployed page, new script and all three tasks. A final desktop visual check found no clipping, overlap or duplication.
- The final `app.v3.js` local run passed 24 browser checks, 24 fixed malformed/excessive parser cases, 400 valid plus 400 malformed seeded property cases, and mutation checks, with zero browser JavaScript errors and zero automated axe A/AA violations. The automatic-refresh test explicitly observes the source request at the second fake-clock interval, the exact one-minute age, then the completed cached-failure state; it does not confuse `<1 MIN OLD` with `1 MIN OLD`. Two fresh read-only audits found no blocking product issue in the static public draft; the final audit independently reran the parser/property suites and syntax checks, not the artifact-writing browser harness.
- Sandbox `f46623a7ad38dddfe23880b80b92c8a3b435d01a` was pushed to `main`. GitHub Actions run `46973655704` had a delayed runner queue, then its build/deploy job completed successfully; its separate expiry job remained queued when the live checks were performed. Cloudflare served `app.v3.js` with HTTP 200 and SHA-256 `d2d371c7bd72cb4663609fcc35312176808fbf15ffda798beb4c457142cd405b`, exactly matching the tested local file. The hosted page fetched the public source and rendered three tasks; a real cross-origin iframe loaded the same new script and all three tasks.
- The updated handoff passes `npm run validate` and `npm run sanitize`. A rerun of gardener's other six test files, excluding the PR-triage wrapper, passed 123/123 tests. Two full-suite attempts and a bounded direct trace reached the separate hermetic PR-triage shell suite and timed out in this environment without an assertion failure; this is not being recorded as a complete 127-test pass. No PR-triage files were changed.

## Next steps

1. Decide what may be public before wiring more than the current three public examples. Titles, descriptions and `> reply:` notes can become sensitive later. Prefer an allowlisted, reviewed public projection if the source board may ever contain private work. Never move a private board, repository token, or private replies into this public sandbox or browser JavaScript.
2. Choose the production data route: (a) keep the fixed unauthenticated raw public-board read if its freshness and client-side failure behaviour are sufficient, or (b) use `GitDriver.index('board')` in a trusted export job to produce versioned, allowlisted JSON with source commit and export time. Do not silently call a cached snapshot live. Include replies only after deciding their public contract.
3. If promoting this into Discord, get the app/configuration owner to register an Activity, set its root URL, configure the required URL mapping for the raw board or reviewed export, and integrate `@discord/embedded-app-sdk`. `ready()` requires no OAuth scopes for this public read-only board; preserve the ordinary browser view when the SDK is absent. Keep asset paths relative or preserve the sandbox base path in the mapping. Bump versioned CSS/JS asset filenames for subsequent releases.
4. Use `openExternalLink` for source/site links when the SDK is present. Keep Discord-provided identity out of any trust decision. Any future editing requires a separately designed, authenticated and authorized trusted service; do not grow it out of this static draft.
5. Before production, serve the intended Activity from a controlled host and set an explicit `Content-Security-Policy: frame-ancestors ...` for the intended Discord origin(s). The sandbox's ungated public pages are frameable by any origin; the sandbox strips per-site `_headers`, so do not add one locally and assume it was deployed.
6. Test the actual Discord desktop/mobile Activity proxy, URL mappings, safe-area values and external links. Those cannot be certified by the ordinary-browser iframe check.
7. Get Juniper's visual/product review before deciding whether to promote it. This board-first treatment does not resolve the existing open `D-2026-07-11-01` board-versus-herbarium choice.

The draft's `README.md` beside the site contains the implementation notes and Discord documentation links checked on 2 Dec 2026.

## Remaining hardening notes

These are real boundaries, not completed work:

- A compromised same-origin static asset could still alter the client or bundled fallback. A production export should include a source revision and compare a served snapshot with that revision; consider content-hashed assets plus verified immutable hosting rather than relying on the sandbox's generic hosting and branch-name fetch.
- Do not host this generic sandbox as the privileged Activity shell, or add token-bearing editing/save operations to this origin. Its origin-wide shared password middleware and lack of a restrictive Activity CSP are unsuitable for privileged cross-origin state. Promote to a controlled Activity host with an explicit `frame-ancestors` policy before wiring Discord SDK capabilities.
- Discord's actual proxy/CSP, URL mappings and `openExternalLink` behavior were not tested. Chromium-only checks and the axe A/AA scan do not substitute for Discord desktop/mobile clients, other browser engines, or a manual screen-reader audit.
- The seeded property check covers ordinary valid cases and planted malformed lines, not the full grammar, reply stress, fuzzing or exact equivalence with gardener's parser. The stricter browser parser is a draft boundary only.
- Single-flight behavior was statically reviewed and its lock release checked; no dedicated delayed-response contention probe covers overlapping visibility, interval and manual triggers. The source-size constant compares JavaScript UTF-16 code units, not literal network bytes. A document containing only a recognized `## Lane` heading is intentionally a valid empty-lane board, so arbitrary Markdown with such a heading cannot be distinguished from that valid state without a stricter shared schema.
