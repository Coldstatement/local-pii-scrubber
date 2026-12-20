# Local PII Scrubber (Microsoft Edge, Manifest V3)

Masks emails, phone numbers, credit cards, API keys and your own keywords **before** they are pasted into an AI chat.
Everything runs locally in memory. No servers, no analytics, no network requests, no build step.

Supported sites: chatgpt.com, claude.ai, www.perplexity.ai, copilot.microsoft.com

## Files

| File | Purpose |
|---|---|
| `manifest.json` | MV3 manifest (permissions: `storage`, `activeTab`, 4 scoped hosts) |
| `scrubber.js` | Detection and reversible masking engine |
| `content.js` | Paste interception, undo banner, optional on-screen restore |
| `popup.*` | Toggles and counter |
| `options.*` | Custom keywords, allowlist, support links |
| `icons/` | `icon16.png`, `icon48.png`, `icon128.png`, `icon.svg` (source) |
| `privacy-policy.html` | Host this on GitHub Pages for the Partner Center URL |

## Before you publish: replace the placeholders

1. `options.html`: replace `YOUR_USERNAME` in the Buy Me a Coffee and GitHub Sponsors links.
2. `privacy-policy.html`: replace `YOUR_EMAIL@example.com`.

## 1. Load unpacked in Edge

1. Open `edge://extensions`.
2. Turn on **Developer mode** (left sidebar or bottom left).
3. Click **Load unpacked** and select this folder (the one containing `manifest.json`).
4. The shield icon should appear in the toolbar. Pin it from the puzzle-piece menu if needed.
5. After editing any file, click the reload arrow on the extension card, then refresh the chat tab.

## 2. Test it

Open ChatGPT, Copilot, Claude (and Perplexity). Paste this text into the chat box:

```
Email jane.doe@example.com or call +1 (415) 555-0132.
Card: 4111 1111 1111 1111
AWS: AKIAIOSFODNN7EXAMPLE
OpenAI: sk-proj-abcdEFGH1234abcdEFGH1234abcdEFGH
GitHub: ghp_abcdefghijklmnopqrstuvwxyz0123456789
Google: AIzaSyA1234567890abcdefghijklmnopqrstuv
```

Expected:

- The box receives `[EMAIL_1]`, `[PHONE_1]`, `[CARD_1]` and four `[API_KEY_n]` placeholders.
- A banner appears near the box: "Masked 7 sensitive items" with **Undo Paste** and **Dismiss**.
- The popup counter goes up by 7. **Reset** sets it back to 0.
- `4111 1111 1111 1111` is a standard test card number that passes the Luhn check. `4111 1111 1111 1112` is not masked.

More checks:

- **Custom keywords**: open Options, add `Project Falcon`, save, paste "Project Falcon launches Friday". Expect `[CUSTOM_1]`.
- **Allowlist**: add `jane.doe@example.com` (or `@example.com`) and paste the email again. It stays unmasked.
- **Toggles**: switch off *Emails* in the popup and paste an email. It pastes unchanged. Switch off *Protection Active* and nothing is masked.
- **Auto-Restore**: turn on *Auto-Restore in Replies*. Send a chat message that contains `[EMAIL_1]` (for example, ask the assistant to repeat it). Placeholders on screen show your real value. A small button at the bottom right ("Originals shown. Hide") re-masks them on screen, for screen sharing. Turning the setting off also re-masks.
- **Network**: right-click the popup, choose Inspect, and open the Network tab. You should see no requests. The extension has no background script and no `fetch` or `XMLHttpRequest` calls.

### Verify the icons

On `edge://extensions` the card should show the blue shield. The toolbar button shows the 16 px / 48 px version, and the 128 px version is used by the store.

To regenerate PNGs from `icons/icon.svg`: open the SVG in Edge, or use Inkscape (`inkscape icons/icon.svg -w 128 -h 128 -o icons/icon128.png`) or any SVG-to-PNG converter, at 16, 48 and 128 px. The Partner Center listing also asks for a 300x300 PNG store logo. Export the same SVG at 300x300 and upload it in the listing form (do not add it to the package).

## 3. Create the zip for Partner Center

The zip must have `manifest.json` at its **root**, not inside a subfolder.

**Windows (PowerShell), run inside the extension folder:**

```powershell
Compress-Archive -Path .\* -DestinationPath ..\local-pii-scrubber-1.0.0.zip -Force
```

**macOS / Linux, run inside the extension folder:**

```bash
zip -r ../local-pii-scrubber-1.0.0.zip . -x "*.DS_Store" -x ".git/*"
```

Check it: open the zip and confirm you see `manifest.json`, `scrubber.js`, `icons/` directly at the top level.

## 4. Submit to the Microsoft Edge Add-ons store

1. Sign in at the Partner Center Edge program: https://partner.microsoft.com/dashboard/microsoftedge
2. Create a new extension and upload the zip.
3. **Properties**: choose a category, and paste your privacy policy URL (see below).
4. **Store listing**: description, 300x300 logo, and screenshots (check Partner Center for the currently required sizes).
5. **Notes for certification** (suggested text):
   - *storage*: saves the user's toggles, keyword/allowlist and a numeric counter locally.
   - *activeTab*: lets the popup show whether the current tab is a supported site.
   - *host permissions*: the four AI chat sites, needed to intercept paste events in their input boxes.
   - No remote code, no network requests, no analytics. Code is unminified.
   - How to test: paste the sample text above into chatgpt.com.
6. Submit for review.

### Host the privacy policy on GitHub Pages

1. Create a public repo (for example `local-pii-scrubber`) and add `privacy-policy.html`.
2. Settings > Pages > deploy from the `main` branch, root.
3. Your URL will look like `https://YOUR_USERNAME.github.io/local-pii-scrubber/privacy-policy.html`.

## How it works and what to know

- **Paste only.** Text you type by hand, or text inserted by drag and drop, is not scanned.
- **Masking is pattern based.** It catches common formats, not everything. Names and addresses are only masked if you add them as custom keywords. Review before you send.
- **Phone detection** requires 10-15 digits with typical separators, or a plain 10/11-digit number, to limit false positives.
- **Session map.** Placeholder-to-original pairs live in a JavaScript `Map` inside each tab. They are never saved and vanish on reload.
- **Auto-Restore** changes only what is displayed. The website's own scripts can read the page, so restored values are visible to them. Leave the feature off if that matters to you.
- **Site changes.** Chat sites update their editors often. If a paste ever stops being intercepted on a site, reload the extension and tell the maintainer which site.
