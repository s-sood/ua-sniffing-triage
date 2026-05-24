# UA-Sniffing Pattern Catalog

Use this catalog when grepping loaded JS/CSS for user-agent sniffing in Phase 4 of the triage. Patterns are grouped roughly by detection style; you don't need to check every group on every bug — start with the headline patterns and dig deeper if you're not seeing a clean signal.

## Table of contents

1. Direct `navigator.*` reads
2. Regex matches on UA strings
3. Browser-name keyed structures
4. Sniffing libraries
5. CSS-side gating
6. Server-hint headers (Client-Hints)
7. Subtle / indirect patterns

---

## 1. Direct `navigator.*` reads

The bread-and-butter sniffing reads. Almost every UA gate touches one of these.

- `navigator.userAgent` — the classic. Grep: `navigator\.userAgent`
- `navigator.userAgentData` — newer, structured. Returns `undefined` in Firefox today, which itself is often the gate. Grep: `userAgentData`
- `navigator.vendor` — Chrome returns `"Google Inc."`, Safari `"Apple Computer, Inc."`, Firefox `""`. Sites use empty-vendor as a "is this Firefox" check. Grep: `navigator\.vendor`
- `navigator.platform` — older, often used to detect Windows/Mac/Linux but sometimes browser-conflated. Grep: `navigator\.platform`
- `navigator.appVersion` — legacy, still seen. Grep: `navigator\.appVersion`
- `navigator.product` — almost always returns `"Gecko"` everywhere now; if seen, the code is probably old and confused.

**Telling apart real gates from analytics:** if the result of the read is fed into an `if (...)`, a switch, a ternary, or an object-key lookup, it's a gate. If it's pushed into an analytics queue (`gtag`, `dataLayer`, `_paq`, `analytics.track`), it's probably benign.

## 2. Regex matches on UA strings

Anywhere a UA string gets tested with a regex, the result is almost always a gate.

Patterns to grep for (use case-insensitive grep):

- `/Firefox/`
- `/Gecko/` (matches Firefox; can also accidentally match WebKit's `KHTML, like Gecko` — watch for this)
- `/Chrome/` (matches Chrome and Edge; Edge also includes `Edg/`)
- `/Edg/` or `/Edge/`
- `/Safari/` (matches Chrome too, since Chrome's UA includes "Safari")
- `/MSIE/` and `/Trident/` (IE)
- `/Mobile/`, `/Android/`, `/iPhone/`, `/iPad/`
- `/Opera/`, `/OPR/`

Also watch for `.indexOf("Firefox")`, `.includes("Firefox")`, `.match(/Firefox/)` — same gate, different syntax.

**Subtle trap:** `/(Firefox)\/(\d+)/` — captures version too, often used in "minimum version" gates that lock out older Firefox.

## 3. Browser-name keyed structures

Code that builds a name → behavior map, then dispatches.

- `const browsers = { chrome: ..., safari: ..., firefox: ... }` followed by `browsers[detectedName]`
- `switch(browser) { case "chrome": ... case "firefox": ... }`
- Allowlists: `if (["chrome", "safari", "edge"].includes(browser)) { ... }` — Firefox often missing from these
- Denylists: `if (["ie", "firefox"].includes(browser)) showWarning()` — Firefox explicitly excluded

When you find one of these, check whether Firefox is **absent from an allowlist** (effectively a gate) or **present in a denylist** (explicit gate).

### 3a. Named-browser enums + per-browser config overlays

A common SPA shape: a `Browser` enum (or equivalent constants object) is defined with explicit cases for each named browser, and per-browser config objects are conditionally merged into the active app config when the detected browser matches an enum case.

Enum-definition signatures to grep:

- Pairs of `="Firefox"`, `="Chrome"`, `="Safari"`, `="Edge"`, `="Chromium"` near each other — almost certainly enum member definitions.
- Minified form looks like: `p.FIREFOX="Firefox",p.CHROMIUM="Chromium",p.SAFARI="Safari",...` — multiple property assignments to short single-letter prefixes, all to capitalized string literals.

Once you find the enum, grep for its members in usage — e.g., `\.FIREFOX\b` will surface code like `j === s.dZ.FIREFOX`.

Config-overlay signatures:

- Variable named `firefoxConfig`, `chromeConfig`, `safariConfig`, `macSafariConfig` (combined browser+OS overlay)
- Conditional merge pattern: `<condition> && U(this.get().firefoxConfig)` or `Object.assign(config, browserConfigs[browser])`

The config overlay is where the actual gate flags live. The gate often isn't a literal `if (isFirefox) showWarning()` — it's the overlay flipping a state flag (e.g., `unsupportedState`, `nativeAppOnly`) that downstream code reads to decide whether to render a warning UI. So finding the overlay is finding the gate, even if the overlay file itself doesn't mention "Firefox" again after the merge.

### 3b. Server-rendered browser-flag globals

A server-side parallel of the named-browser enum: the server detects the UA and writes a global object into the page with hardcoded booleans for each browser/OS combination. Downstream client JS reads the globals.

Library/framework signatures:

- **Liferay** — emits `Liferay.Browser = { isFirefox: () => true, isChrome: () => false, isMac: () => true, ... }` directly into the page. Methods include `isFirefox`, `isChrome`, `isEdge`, `isIe`, `isOpera`, `isSafari`, `isWebKit`, `isGecko`, `isMozilla`, `isAir`, `isMac`, `isWindows`, `isLinux`, `isMobile`, `isIphone`, `getMajorVersion`, `getVersion`. Grep for `Liferay\.Browser\.is`.
- **Drupal** — older themes emit `Drupal.behaviors`-style flags or a `userAgent`-derived `html` class.
- **Custom enterprise CMS** — many write `window.<AppName>.Browser` or similar; look for `<script>var <CapitalizedName> = ... isFirefox` patterns in the inline `<head>` scripts.

The gate isn't in the global definition — it's in whatever client code reads the global. So when you find one of these, search the loaded bundles for usages of the global's methods (`Liferay\.Browser\.isFirefox`, `Liferay\.Browser\.isMac`, etc.).

## 4. Sniffing libraries

Common UA-parsing libraries. Their presence isn't a gate by itself — but the results almost always feed into one.

Library signatures to grep for:

- `bowser` — `bowser.parse`, `bowser.getParser`, `bowser.satisfies`. Returns `{ browser: { name: "Firefox" } }`.
- `ua-parser-js` — `UAParser`, `new UAParser()`. Returns similar shape.
- `platform.js` — `platform.name`, `platform.version`
- `detect-browser` — `detect()` returns `{ name, version, os }`
- `mobile-detect` — `MobileDetect`, `new MobileDetect(ua)`
- `react-device-detect` — exports like `isFirefox`, `isChrome`, `browserName`
- jQuery `$.browser` — `$.browser.mozilla`, `$.browser.firefox`. Deprecated since jQuery 1.9 but still alive in legacy code.
- `modernizr` — **feature detection, not UA**. But sometimes its `addTest` is misused with UA strings, and sometimes its CSS classes (`.no-flexbox` etc.) are used as a proxy for "this browser is bad".

When you find one of these, trace the variable holding its result and find where it's branched on.

## 5. CSS-side gating

Grep CSS as well as JS — class-based gates hide here.

- `html.is-firefox`, `html.firefox`, `body.browser--firefox` — class set by JS on detection, then CSS hides/shows elements based on it.
- `@-moz-document` — Firefox-only CSS rule. Legitimate use exists, but sometimes contains hacks.
- `@supports (-moz-appearance: none)` — Firefox-specific feature check. Often used as a Firefox proxy.
- `@supports (-webkit-appearance: none)` — Chrome/Safari proxy.
- Hidden-by-default elements that need a class flip to show — search for `.is-supported` or similar.

**Combined gate:** JS sets `html.is-firefox`, CSS has `html.is-firefox .login-button { display: none }`. The JS-only grep would miss the impact; you have to follow the class through to the CSS.

## 6. Server-hint headers (Client-Hints)

Modern sites may sniff via `Sec-CH-UA-*` request headers in addition to (or instead of) the User-Agent string. Firefox doesn't send most Client-Hints today, which can itself be the gate.

Look for:
- Server responses that vary based on `Sec-CH-UA`, `Sec-CH-UA-Mobile`, `Sec-CH-UA-Platform`
- HTML that includes `<meta http-equiv="Accept-CH" content="...">` (the site is asking for hints)
- JS that reads `navigator.userAgentData.getHighEntropyValues(...)`

If the gate is Client-Hints-based, a UA-string override won't help — the fix may need a `userAgentData` shim instead.

## 7. Subtle / indirect patterns

These miss the obvious greps but show up often enough to deserve a check.

- **`window.chrome` property check** — `if (window.chrome) { ... }`. Not a UA string check, but Firefox doesn't have `window.chrome` so it's a Firefox-exclusion gate in practice.
- **`window.InstallTrigger`** — Firefox-only global. `if (typeof InstallTrigger !== "undefined")` is a Firefox-specific check.
- **`document.documentMode`** — IE-only. `if (document.documentMode)` distinguishes IE. Sometimes used as part of "is this modern" gating that misclassifies Firefox.
- **Build-tagged bundles** — site loads `app.chrome.js` vs `app.firefox.js` from the server. The selection logic is in the HTML/server, the bundle itself may not contain sniffing.
- **`try { ... } catch` patterns where the catch shows an error** — sometimes the gate is "if Firefox throws on this Chrome-only API, show an unsupported message". The sniffing is implicit in the feature use.
- **Service worker / extension detection** — `if (!navigator.serviceWorker) ...` shouldn't catch Firefox (we support SW), but very old code may treat its absence as "not Chrome".

---

## Interpreting hits

For every hit, ask three questions before flagging it:

1. **Is the gate on the failing code path?** A `navigator.userAgent` read in a logging module is irrelevant to a failing login button. Trace from the failure site back to the gate, not the other way around.
2. **Does the gate's behavior match the reported failure?** If the gate hides a button and the report says "button doesn't work", check whether the button is hidden vs. visible-but-unresponsive.
3. **Could a UA override change the gate's outcome?** If yes, intervention is the likely fix. If no (e.g., the gate is based on `window.chrome` property), a UA override alone won't help — note this in the report.

---

## Grep recipes for minified bundles

SPAs ship multi-MB minified bundles. The patterns in this catalog still appear in minified form, but you can't read them in flow — you need to extract context windows around each hit. A few reliable recipes:

**80-char context window** (most useful):
```
grep -oE '.{40}<pattern>.{40}' bundle.js | sort -u | head -10
```
The `sort -u` dedupes repeated short snippets (common in minified code where the same identifier reappears) and `head` keeps the volume manageable.

**Wider asymmetric window for assignments / function bodies:**
```
grep -oE '.{60}<pattern>.{150}' bundle.js | head -5
```
Useful when the interesting code is *after* the pattern — e.g., when grepping for `firefoxConfig` and you want to see what gets merged when it's applied.

**Count-only first pass** (fast filter):
```
grep -coE 'navigator\.userAgent' bundle.js
grep -coE 'userAgentData' bundle.js
grep -coE 'Liferay\.Browser\.' bundle.js
```
A zero count rules out a whole category of gate without needing to read anything.

**Fast first-pass signals in any large bundle**, before chasing `navigator.*` directly:

1. **i18n / translation keys** — grep for `unsupported`, `notSupported`, `browserWarning`, `browserNotSupported`. Sites with "browser unsupported" warnings almost always have a translation key for the dialog text; the key is grep-visible even in minified code and is a much faster landing pad than tracing UA reads.
2. **Named-browser enum definitions** — grep for `="Firefox"` or `="Chrome"` to find pairs like `p.FIREFOX="Firefox",p.CHROMIUM="Chromium"`. Once you have the enum, search for its members in usage to find the gate.
3. **Per-browser config overlay names** — grep for `firefoxConfig`, `chromeConfig`, `safariConfig`, `macSafariConfig`. The overlay is where the actual gate flags live.

When the bundle is split across multiple files (`main.js`, `vendor.js`, lazy-loaded chunks), run the recipes against each file separately — the gate might not live in the file you'd expect. `vendor.js` typically contains third-party libraries (clayui, react, lodash, etc.) and is unlikely to host site-specific gates; `main.js` and lazy chunks (`<hash>.chunk.js`) are where the site's own gating code lives.
