# Local PII Scrubber

A free, local-only Microsoft Edge (Manifest V3) extension that masks emails, phone numbers, credit cards, API keys, and custom keywords **before** pasting into AI chats, with optional on-screen restore.

Everything runs locally in memory. No backend server, no analytics, no external network requests, and no build step required.

**Supported sites:** `chatgpt.com`, `claude.ai`, `www.perplexity.ai`, `copilot.microsoft.com`

---

## Key Features

- **Automatic paste scrubbing:** Intercepts pasted text and replaces detected items with placeholders like `[EMAIL_1]`, `[PHONE_1]`, `[CARD_1]`, `[API_KEY_1]`, and `[CUSTOM_1]`.
- **Undo banner:** Shows an inline notification with **Undo Paste** and **Dismiss** buttons.
- **Custom keywords & allowlist:** Add sensitive project/client names or excluded addresses in the **Options** page.
- **Luhn-validated card check:** Reduces false positives on random digit strings.
- **Optional Auto-Restore in Replies:** Visually swaps placeholders back to originals on screen, with a quick toggle to re-mask for screen sharing.
- **Local counter:** Tracks total masked items in `chrome.storage.local` without storing the masked text itself.

## Privacy & Limitations

- **Local only:** Placeholder-to-original pairs live only in an in-memory `Map` inside each tab and vanish when you reload or close the tab.
- **Permissions:** Uses `storage` (local toggles, lists, and counter), `activeTab` (to show whether the current site is supported), and host access strictly limited to the four supported AI sites.
- **Paste only:** Text typed by hand or inserted via drag-and-drop is not scanned.
- **Pattern-based detection:** Common formats are caught, but edge cases and false positives are possible. Always review prompts before sending.
- **Auto-Restore caveat:** Restoring values on screen makes them readable to scripts running on that page. Leave it off if you prefer placeholders to stay masked.
- **Privacy Policy:** https://Coldstatement.github.io/local-pii-scrubber/privacy-policy.html



## Feedback & Issues

If pasting stops being intercepted on a supported site, please open an issue in this repository: https://github.com/Coldstatement/local-pii-scrubber/issues
