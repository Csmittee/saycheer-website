# CC_CHAT_LOG.md — saycheer-website
> Version 1.16 — 2026-12-01
> Changes: CC_PROMPT_wh_v0.13_cascade_v1.0 entry added
> Previous: Version 1.15 — 2026-12-01 (small-fix entry (Oread phone crop) added; older entries moved verbatim to docs/archive/CC_CHAT_LOG_ARCHIVE_2026.md (size cap)). Earlier: Version 1.14 — 2026-12-01 (CC_PROMPT_saycheer_oread_section_v1.0 entry added). Earlier versions (1.0 to 1.13): see docs/archive/CC_CHAT_LOG_ARCHIVE_2026.md

---
## 2026-12-01 — CC_PROMPT_wh_v0.13_cascade_v1.0 (White House v0.13 cascade; site PR saycheer-website#17, central PR janishammer-central#83)
**Did:** 3 paths: CLAUDE.md 1.2 (Standard line v0.13, new), .github/pull_request_template.md (WF-11 rules added; Block A unchanged), this log. No page, style, script, picture, generator, workflow, `_redirects`, `_headers` or function touched.
**Updated:** NONE (no rule file in this repo). **New files:** NONE.
**Pending Chat verify:** H1 merged diff = the listed paths only; H2 Cloudflare Pages deploy of the merge (branch control UNVERIFIED here; if a main deploy fails while its branch preview passed, the owner sets Preview branch = None and retries).
**Flags:** documents only, injector untouched, no WORKER CHANGE; NOT VERIFIED LIVE (Cloudflare deploy of this PR).
**Previous PR QA:** janishammer-central#68 PASS (closed by CC from ticks 2026-12-01); bicu-website#5 PASS (owner in chat). **Owner QA:** n/a — covered by janishammer-central#83 (documents only, NO STEPS, no boxes).
---

## 2026-12-01 — small fix: Oread video taller on phones
**Did:** 3 files here: style.css (one block after the `.oread-video .small` rule: `@media (max-width: 639px)`, `aspect-ratio: 1 / 1`, `object-fit: cover`, `object-position: 50% 50%`; line 201 and desktop 16:9 unchanged; 368 lines), PROJECT_STATE 1.15, this log 1.15. HTML, fx.js and heads untouched.
**Updated:** NONE. **New files:** NONE.
**Pending Chat verify:** H1 merged diff. Measured (headless Chromium, stand-in poster): video box 286 x 286 at 360 px, 565 x 565 at 639 px, 534 x 300 at 640 px and 814 x 458 at 1280 px (EN and TH); no sideways scroll.
**Flags:** NOT VERIFIED LIVE (real MP4 not reachable from the session). RISK: the owner's phone screenshot of the old layout shows a white box entering from the right edge; a centre crop (about 56 % of the width) may cut part of it: owner checks the whole 25 s in QA step 1. Object-position was set as ordered (50% 50%).
**Previous PR QA:** saycheer-website#15 PASS (closed by CC from ticks: steps 1–5 PASS, ALL DONE, 0 QA-FAIL). QA CLOSE-OUT: #15 closed. **Owner QA:** this order's site PR PENDING (steps 1–2)
---
## 2026-12-01 — CC_PROMPT_saycheer_oread_section_v1.0
**Did:** 6 files here: index.html and th/index.html (new `section.oread` id `oread` between Why SayCheer and Questions, 19 lines each; one hero link line under the hero buttons; EN video / TH video, poster on Cloudinary, mailto button as ordered), style.css (`.hero-new`, `.oread*`, +22 lines), fx.js (`armOread()`, +40 lines: play when half visible, pause on leave / hidden tab, never under reduced motion, visitor's own pause respected), PROJECT_STATE 1.14, this log 1.14. Head, canonical, schema, sitemap, `_headers`, consent.js, 404.html, nav and every other section untouched; no new script tag.
**Updated:** NONE. **New files:** NONE. Size check: log 49 lines / under 12,288 bytes, state file 47 lines (cap 200); no archive move needed.
**Pending Chat verify:** H1 merged diff (EN / TH pairing, addresses, copy as ordered). The Thai is Chat's draft. Tested in headless Chromium with stand-in media: play at 50 % in view, pause on leave and hidden tab, a visitor's pause kept, no start under reduced motion, hero link scrolls to `#oread`, no sideways scroll at 360 / 768 / 1280 px, video box 16:9.
**Flags:** NOT VERIFIED LIVE. saycheer-media.janishammer.com and Cloudinary were not reachable from the session (proxy 403): MP4 files and poster were not opened (sizes in the order not re-checked). The hero link adds about 46 px to the hero panel: the picture is lower by 46 px on a phone and 23 px on a desktop (not covered, no layout shift at load). Thai breaks in the h2 and "เร็ว ๆ นี้" are kept together with `nw` spans (text unchanged). Dates: this session's clock read 2026-11-30; stamps use the order date 2026-12-01.
**Previous PR QA:** saycheer-website#14 PASS (closed by CC from ticks: step 1 PASS, FAIL empty, ALL DONE ticked, 0 QA-FAIL; the owner also wrote "the #14 is confirmed QA" to Chat). QA CLOSE-OUT: saycheer-website#14 closed. **Owner QA:** this order's site PR PENDING (steps 1–5)
---
## 2026-11-12 — CC_SESSION_saycheer_idle30_v1
**Did:** 3 files here: fx.js (`IDLE_MS` 5000 → 30000 with a JS-4 comment; the file header and the `noteActivity` comment say 30 s; diff is 5 lines: the constant, its comment and the three comment lines; nothing else), PROJECT_STATE 1.13, this log 1.13. style.css, both HTML pages, `_headers`, the guards, the CHEERS loop timing (4 to 6 s, retry 5 s) and the cookie notice untouched.
**Updated:** NONE. **New files:** NONE.
**Pending Chat verify:** H1 fx.js read (`IDLE_MS = 30000`). Owner QA step 1 on the site PR after the Cloudflare deploy. Test (headless Chromium, stand-in picture): idle replay started 29.3 s after a quiet page (the test began 0.8 s after the previous run ended).
**Flags:** owner words: "change to 30 sec per run when on focus" (the wait is 30 s of stillness; the window must still be focused, `document.hasFocus()`, as before). NOT VERIFIED LIVE. QA CLOSE-OUT: saycheer-website#13 PASS (steps 1–2 PASS, FAIL empty, ALL DONE ticked, 0 comments, read with the GitHub API).
**Previous PR QA:** saycheer-website#13 PASS (closed by CC from ticks). **Owner QA:** this order's site PR PENDING (step 1)
---
