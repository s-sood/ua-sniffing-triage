# Test User-Agent Strings

Reference set of UA strings for Phase 3 (server-response comparison) and Phase 5 (Firefox UA override experiment). Update these as Firefox / Chrome / Safari roll new versions — these are starting points, not gospel.

## How to choose which to test

At a minimum, test **the reporter's Firefox UA** vs **a current Chrome UA**. If the bug is on a mobile flow, also test **Firefox Android** vs **Chrome Android**. Add others when the failure mode suggests them (e.g., test Safari if the site looks iOS-targeted).

## Desktop UAs

### Firefox Desktop (current stable, macOS)
```
Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:128.0) Gecko/20100101 Firefox/128.0
```

### Firefox Desktop (current stable, Windows)
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:128.0) Gecko/20100101 Firefox/128.0
```

### Firefox Desktop (current stable, Linux)
```
Mozilla/5.0 (X11; Linux x86_64; rv:128.0) Gecko/20100101 Firefox/128.0
```

### Chrome Desktop (recent, macOS)
```
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36
```

### Chrome Desktop (recent, Windows)
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36
```

### Safari Desktop (recent, macOS)
```
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.5 Safari/605.1.15
```

### Edge Desktop (recent, Windows)
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36 Edg/126.0.0.0
```

## Mobile UAs

### Firefox Android (current stable)
```
Mozilla/5.0 (Android 14; Mobile; rv:128.0) Gecko/128.0 Firefox/128.0
```

### Firefox iOS (current stable, on iPhone)
```
Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) FxiOS/127.0 Mobile/15E148 Safari/605.1.15
```

> Note: Firefox iOS uses Apple's WebKit under the hood — many "Firefox-specific" bugs on iOS are actually iOS-WebKit bugs and shouldn't be triaged as UA sniffing.

### Chrome Android (recent)
```
Mozilla/5.0 (Linux; Android 14; Pixel 8) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Mobile Safari/537.36
```

### Safari iOS (recent, iPhone)
```
Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.5 Mobile/15E148 Safari/604.1
```

## Older / edge-case UAs (use when relevant)

### Older Firefox (ESR-style, for "minimum version" gates)
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:115.0) Gecko/20100101 Firefox/115.0
```

### Firefox Focus Android
```
Mozilla/5.0 (Android 14; Mobile; rv:128.0) Gecko/128.0 Firefox/128.0
```
(Focus uses the same UA as Firefox Android by default.)

## Using these with curl

```bash
curl -s -o /tmp/firefox.html -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:128.0) Gecko/20100101 Firefox/128.0" "<URL>"
curl -s -o /tmp/chrome.html  -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36" "<URL>"
diff /tmp/firefox.html /tmp/chrome.html | head -100
```

Useful follow-ups:
- Compare status codes and headers, not just bodies: `curl -sI -A "<UA>" "<URL>"`
- If the site sets cookies on first load, use `-c cookiejar.txt -b cookiejar.txt` to follow a session
- If the site requires login, the UA gate is often on an authenticated endpoint — replay the same fetch with both UAs and the session cookie

## Using these with Firefox's UA override (Phase 5)

Pick a mechanism (Phase 5 in SKILL.md lists them in preferred order). For the `about:config` route specifically:

1. Navigate to `about:config`
2. Search for `general.useragent.override`
3. If the pref exists, set its value to one of the strings above; if not, add it as a String pref.
4. Reload the target page.
5. **Reset the pref** (right-click → Reset) after the experiment — leaving it set globally affects every site the user visits.

For per-site overrides without touching prefs, use the Chrome Mask add-on (linked in SKILL.md Phase 5) — that's almost always cleaner than the global pref.
