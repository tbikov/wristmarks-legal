# WristMarks — Legal

Public hosting for the WristMarks iOS app's **Privacy Policy**, **Support**, and **Terms** pages.

- **Live URL:** https://tbikov.github.io/wristmarks-legal/ (GitHub Pages, source: `main` / root)
- **In-app link:** Settings → Privacy Policy (points to the URL above)
- **App Store Connect:** paste the same URL into the app's Privacy Policy URL field
- **Terms:** https://tbikov.github.io/wristmarks-legal/terms.html (Apple's Standard EULA plus the scan-pack terms, since version 2.0)
- **Contact:** tsvyatkobikov@gmail.com

## ⚠️ Keep the policy in sync with the app

Whenever a feature changes **what data the app handles or where it goes**, update `index.html` (and `terms.html` / `support.html` where they repeat the same fact) here and commit (GitHub Pages redeploys automatically). Update the **Effective** date when you do.

What to add, and where in the policy, for common changes:

| Change in the app | What to add to the policy |
|---|---|
| **AI photo recognition** | **Covered since 2026-12-29 (version 2.0):** the "AI Watch Scan", "Scan packs and your wallet" and "Server logs" sections of `index.html`, the scan-pack rules in `terms.html` and the scan questions in `support.html`. Update all three when the scan flow, the server's records, the retention periods or the limits change. |
| **Any analytics / crash reporting SDK** | A "Analytics" section naming the SDK + what it collects; and flip the App Store "App Privacy" label to match (Apple auto-rejects mismatches). |
| **Accounts / login / cloud backend** | A section on what account data is stored and where. |
| **New third-party network service** (beyond MET Norway weather) | Add it to the "Third-party services" list with a link to its policy. |
| **New on-device permission** (e.g. Camera, Contacts) | State what it's used for and that data stays on-device unless otherwise noted. |
| **Purchases / subscriptions** | Scan packs are covered since 2026-12-29. For anything new: purchases are handled by Apple; the developer doesn't receive payment details. |

Rule of thumb: if a change makes data **leave the device** or adds a **third party**, it must be reflected here *before* that version ships.
