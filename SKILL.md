---
name: ua-sniffing-triage
description: Triage a Firefox webcompat bug to determine whether user-agent sniffing on the affected site is causing or contributing to the reported broken behavior, and recommend a fix. Use whenever the user provides a Bugzilla bug ID, a webcompat.com report, or a GitHub issue link and asks to triage, diagnose, investigate, or look into the bug — especially when language like "UA sniffing", "user agent", "Firefox-specific", "works in Chrome but not Firefox", "site blocks Firefox", or "broken on Firefox" appears. Also use proactively at the start of any reproduction for a single-browser-affected webcompat bug, because UA sniffing is one of the most common root causes and ruling it in or out early focuses the rest of the investigation.
---

# UA-Sniffing Triage

## What this skill does

Given a Firefox webcompat bug report, this skill produces a structured verdict on whether the site's user-agent sniffing is the cause of (or a contributor to) the broken behavior, with concrete evidence, and recommends a fix.

UA sniffing — sites making decisions based on the `User-Agent` string or `navigator.userAgent` — is a leading cause of single-browser-affected webcompat bugs. Detecting it early saves time: if the site is gating behavior on a UA check, the fix is usually a UA-override workaround; if not, the investigation needs to look elsewhere (feature support, layout, JS errors, etc.).

The output of this skill is a triage report. It is not responsible for authoring an intervention or any other fix — it stops at the recommendation.

## When to use

Use when the user provides any of:
- A Bugzilla bug ID (e.g., "triage bug 1923456", "look at 1923456")
- A webcompat.com report URL
- A GitHub issue URL on a webcompat-related repo
- A URL + a description of broken behavior on Firefox

Especially trigger on phrases like *"works in Chrome but not Firefox"*, *"blocked on Firefox"*, *"site says my browser isn't supported"*, *"Firefox-specific issue"*, *"is this UA sniffing?"*, or whenever a triage / investigation / diagnosis is starting on a Firefox-only failure.

Do **not** use when the user has already concluded UA sniffing is the cause and just wants a fix written — this skill only produces the verdict, not the fix.

## Tools relied on

- `mcp__moz__get_bugzilla_bug` — fetch Bugzilla bug details
- `WebFetch` — fetch webcompat.com reports, GitHub issues
- `mcp__firefox-devtools__*` — reproduce in Firefox, capture console/network/DOM
- `Bash` (curl) — compare server responses across User-Agent strings
- `Grep` — search loaded JS for sniffing patterns

If any of these aren't available in the session, the skill still works in a degraded mode — note which checks were skipped in the final report.

## Workflow

Follow these phases in order. Each phase produces evidence that feeds into the verdict. Don't shortcut phases unless you have a strong reason — a bad triage wastes more time downstream than the triage itself takes.

### Phase 1 — Intake

Resolve the input into a concrete target:

- **Bugzilla ID** → call `mcp__moz__get_bugzilla_bug` and extract: affected URL(s), reproduction steps, reported failure mode, any prior comments noting UA spoofing experiments.
- **webcompat.com / GitHub URL** → `WebFetch` the report and extract the same fields.
- **URL + description** → use what's given. If the reproduction steps aren't concrete, ask the user one targeted clarifying question (e.g., "What exactly fails — does the page load and a button not work, or does the page refuse to load?").

Record in your working notes:
- Target URL(s)
- Reported failure (one sentence, concrete)
- Firefox version + platform mentioned in the report (if any)

If the bug has comments noting "works with UA override" or "I spoofed Chrome and it worked", **that is strong prior evidence** — still run the rest of the workflow, but weight the verdict accordingly.

### Phase 2 — Reproduce the failure in Firefox (baseline)

Open the page in Firefox using the devtools MCP. Capture:

- Console messages — especially errors and warnings
- Network requests — especially 4xx/5xx, blocked requests, requests that return suspiciously small payloads or "unsupported browser" pages
- The visible failure mode (a screenshot is cheap and often clarifying)
- Whether the failure is at page-load (HTML/server-side gating) or post-load (JS branching)

The page-load-vs-post-load distinction matters: **server-side UA gating** typically produces a different HTML payload (a block page, a redirect, a stripped-down response). **Client-side UA branching** typically produces a normally-loaded page that fails in a JS code path. The next phases differ accordingly.

If you can't reproduce the failure at all, stop and report that — the bug may be already-fixed, environment-specific, or under-specified.

### Phase 3 — Compare server responses across User-Agent strings

This phase tests **server-side** UA gating. It's fast and cheap, so do it before the client-side investigation.

Use `curl` (or `WebFetch` if curl isn't available) to request the same URL with multiple User-Agent strings. Compare the responses.

Useful UAs to test (see `references/test-user-agents.md` for a current list):
- The reporter's actual Firefox UA (from the bug, or current Firefox desktop)
- A current Chrome desktop UA
- A current Safari desktop UA
- An older Firefox UA (sometimes sites only block recent versions)
- A current Firefox Android UA (if mobile is in scope)

**Compare headers AND bodies as separate steps — header parity is misleading.** Some server-side UA gates emit the same status code, the same security headers, and even the same Content-Length, but inject different inline JS or different asset URLs into the body. If you only diff `curl -I` output and call it a day, you'll miss those gates and produce a false-negative verdict.

What to look for in **headers**:
- Different HTTP status codes (Firefox gets 403, Chrome gets 200 → strong signal)
- Different `Content-Length` (Firefox gets a 2KB block page, Chrome gets a 200KB app → strong signal)
- Different redirects (Firefox redirected to `/unsupported`, Chrome served the app)
- Set-Cookie differences that might affect downstream behavior

What to look for in **bodies** (even when headers match):
- Different inline `<script>` payloads — `diff` the full HTML, not just the headers
- Asset URLs with browser-keyed query params (e.g., `?browserId=firefox` vs `?browserId=chrome`)
- **Server-rendered browser-flag globals** — frameworks like Liferay write a `Liferay.Browser = { isFirefox: () => true, isMac: () => true, ... }` object into the page based on the request UA, which downstream JS reads. Drupal, older WordPress themes, and various enterprise CMSes do similar things. These look harmless in the HTML but become a client-side gate as soon as any code reads them.
- Different HTML class names on `<html>` or `<body>` (e.g., `class="browser-firefox os-mac"`) — server-side equivalent of the CSS-class anti-pattern.

If you find a clear server-side UA gate, you usually don't need Phase 4 to reach a verdict — but Phase 4 is still useful for picking the right fix, especially when the server emits flag-globals that are *consumed* in client bundles.

### Phase 4 — Inspect client-side JS for UA-sniffing patterns

This phase tests **client-side** UA branching. Even if Phase 3 found a server-side gate, this phase often surfaces *additional* client-side checks that need to be patched.

Collect the loaded JS — from `mcp__firefox-devtools__list_network_requests` you can identify the script URLs; fetch them with `curl` or `WebFetch`. Then grep for the patterns catalogued in `references/sniffing-patterns.md`. The headline patterns to start with:

- `navigator.userAgent` reads
- `navigator.userAgentData` reads
- `navigator.vendor`, `navigator.platform`, `navigator.appVersion`
- Regexes matching browser names: `/Firefox/`, `/Gecko/`, `/Chrome/`, `/Safari/`, `/MSIE/`, `/Trident/`, `/Edge/`
- jQuery `$.browser` (deprecated but still in the wild)
- `document.documentMode` (IE-specific, but sometimes used to gate "modern browsers")
- Library signatures: `bowser`, `ua-parser-js`, `detect.js`, `platform.js`, `modernizr` (modernizr is feature-detection but is sometimes misused as a UA proxy)

For each hit, capture: the file URL, the line, ~5 lines of surrounding context, and your read on whether this hit is a real gate (e.g., `if (isFirefox) showError()`) versus benign (e.g., analytics logging the UA).

**Fast first-pass signals in large bundles:** when the page is an SPA with multi-MB minified bundles, two cheap searches often surface the gate before you need to chase `navigator.*` reads:

1. **i18n / translation keys.** Grep for strings like `unsupported`, `notSupported`, `browserWarning`, `browserNotSupported`, `unsupportedBrowserHeader`. Sites that show a "browser unsupported" warning almost always have a translation key for it, and the key is grep-visible even in minified code.
2. **Named-browser enum definitions.** Grep for `="Firefox"`, `="Chrome"`, `="Safari"`, `="Edge"`. SPAs frequently build a `Browser` enum (`p.FIREFOX="Firefox", p.CHROMIUM="Chromium", ...`) that gets compared as `currentBrowser === Browser.FIREFOX`. The enum definition is a clean landing pad — from there, search for usages of the enum member to find the gate.

**Reading minified code:** the `grep -oE '.{40}pattern.{40}'` recipe pulls an 80-character context window around each hit, which is enough to see the conditional or assignment without printing the whole minified line. Wider windows (`.{80}pattern.{120}`) help when the gate spans more code.

The reference file has the full catalog including subtler patterns (CSS classes set from UA, build-tagged bundles, named-browser enums and per-browser config overlays, etc.). Read it when you've exhausted the headline patterns or need to interpret an unfamiliar match.

### Phase 5 — Confirm causation with a UA override (if feasible)

The most decisive evidence is: change Firefox's UA to Chrome's and see if the failure disappears.

The `firefox-devtools` MCP doesn't expose a one-call UA override, so you'll need one of the mechanisms below. Listed in roughly preferred order:

1. **Chrome Mask add-on** — https://addons.mozilla.org/en-US/firefox/addon/chrome-mask/ — a Firefox extension built specifically for this use case. It spoofs Chrome to a configurable set of sites without touching global prefs, which makes it the cleanest option when the user has the add-on installed (or is willing to install it). If the devtools session has `install_extension` available, you can install it programmatically; otherwise ask the user to install it and add the target site to its enabled list, then re-run the reproduction.
2. **`about:config` global override** — navigate to `about:config` in the devtools session and set `general.useragent.override` to a Chrome UA string (see `references/test-user-agents.md`). Reload the target page. **Reset the pref after** — leaving it set affects every site the profile visits.
3. **Ask the user to flip the override in a profile they control** — if neither of the above is automatable in the current session, hand the experiment to the user with the exact UA string to use, and wait for their report-back.
4. **Skip this phase** — if the environment makes a UA-override experiment impractical and Phase 3 + Phase 4 already give a confident verdict, you can skip. Note the skip in the report so a reviewer knows why the most decisive evidence is missing.

Whichever mechanism you use, the experiment is qualitative: did the failure disappear, partially improve, or stay the same? Report the answer concretely (e.g., "with Chrome Mask enabled on the site, login button now responds; navbar still misrendered" — a partial result is informative).

### Phase 6 — Anti-pattern check

Before locking in the verdict, run through this short checklist of common traps and false signals:

- **"Modern browser" allowlists** — site lists Chrome/Safari/Edge by name but not Firefox. Looks like UA sniffing because it is, but the fix may need an *added* UA (Edge), not just spoofing Chrome.
- **Combined `browser && OS` gates** — failure is constrained to one browser *on one OS* (e.g., "fails on Firefox/macOS but works on Firefox/Windows and on Chrome/macOS"). The gate is usually a conjunction like `isFirefox() && isMac()`. A pure browser-name UA override (spoof Chrome) fixes it, but so does spoofing the same browser on a different OS (Firefox/Windows UA) — the latter is closer to the user's real environment and may have less side-effect surface. Worth picking deliberately rather than defaulting to "spoof Chrome".
- **Mobile/desktop misrouting** — Firefox Android served the desktop site (or vice versa) because the site's mobile detection regex doesn't match Firefox's mobile UA. Server-side, often.
- **CSS classes set from UA** (`html.is-firefox`, `body.browser--firefox`) — the gate is in stylesheets, not JS. Grep CSS as well as JS.
- **Polyfill loaders that only load for "known broken" browsers** — Firefox missing from the allowlist means no polyfill, even though Firefox actually needs it.
- **WebView / in-app browser detection** — site treats Firefox-on-Android as a webview and degrades. UA string contains substrings the site treats as embedded-browser markers.
- **Feature detection that *looks like* UA detection but isn't** — e.g., `if (window.chrome)` is a property check, not a UA string check, but behaves similarly. Note these as "UA-adjacent gating" — they may need a workaround but a UA-string override alone won't fix them.
- **The bug has nothing to do with UA** — the page broke because of a JS exception in a Firefox-specific code path, a CSS bug, a missing feature, or layout differences. UA sniffing was a red herring. Be willing to reach this conclusion; it's a valid verdict.

### Phase 7 — Synthesize the verdict

Produce a structured report using **this exact template**, so the output is consistent and easy to scan:

```
# UA-Sniffing Triage Report

**Bug:** <bug ID or URL>
**Target site:** <URL>
**Reported failure:** <one sentence>

## Verdict
**UA sniffing involvement:** Yes / No / Likely / Unlikely / Inconclusive
**Confidence:** High / Medium / Low
**Gate location:** Server-side / Client-side / Both / N/A

## Evidence

### Server-side (Phase 3)
<bulleted findings; "no UA-keyed differences found" is a valid finding>

### Client-side (Phase 4)
<bulleted findings with file:line citations; "no UA-sniffing patterns found in loaded JS" is valid>

### UA-override experiment (Phase 5)
<observed behavior with override, or note that this phase was skipped and why>

### Anti-pattern notes (Phase 6)
<any traps surfaced, or "none">

## Recommended fix
<one of the fix paths below>

## Open questions / follow-ups
<anything the user should verify before acting>
```

Use **Yes / Likely** when the evidence directly shows UA gating affecting the failure. Use **No / Unlikely** when the evidence is absent or the failure is clearly explained by something else. Use **Inconclusive** when you can't reproduce, or the page is too obfuscated to read.

Confidence calibration:
- **High** — direct evidence (server gate observed, or UA override fixes the failure)
- **Medium** — strong indirect evidence (sniffing code present and on the failing code path, but not confirmed end-to-end)
- **Low** — pattern hits without a clear link to the failure, or only one weak signal

### Recommended fix (pick one)

1. **UA override workaround** — site gates Firefox by UA; spoofing a specific other browser (Chrome/Safari/Edge) unblocks the failure. Specify the target UA, the affected URL pattern, and the Firefox surface (desktop, Android, both).
2. **JS shim workaround** — sniffing is buried in client JS that needs to be patched in-place (e.g., override `navigator.userAgent` getter, polyfill `navigator.userAgentData`, monkey-patch a sniffing library's output). Sketch what the patch needs to do.
3. **CSS-class workaround** — gate is in CSS (`html.is-firefox` or similar). A class-flip workaround can unblock.
4. **File with the site / outreach** — the gate is unfixable from the Firefox side (e.g., authenticated server-side block, Client-Hints-based gate with no spoofable bypass), or the right long-term fix is for the site to remove the check. Surface the verdict and evidence for site outreach.
5. **Not a UA issue — redirect investigation** — UA sniffing ruled out. Suggest the next likely root cause based on what was observed (feature gap, layout difference, JS exception, etc.).

## Notes on reproducibility and honesty

- If you skipped a phase (no MCP available, page didn't load, etc.), say so in the report. A triage that pretends to be complete when it isn't will get acted on incorrectly.
- If the reproduction is flaky (works sometimes, fails sometimes), say that too — it's a real finding, not a failure of the triage.
- If you find evidence that conflicts (server says no UA gate, but JS clearly branches on Firefox), report both. The recommendation can still be made; just be explicit about the picture.

## References

- `references/sniffing-patterns.md` — full catalog of UA-sniffing patterns to grep for, including library signatures and subtle gating styles
- `references/test-user-agents.md` — UA strings to use in Phase 3 / Phase 5 (Firefox desktop, Firefox Android, Chrome, Safari, Edge, older Firefox)
