# voicememo-oauth-branding

Static pages for the Google Auth Platform **Branding** fields of the Android app
**Voice Memos** (Japanese name: ボイスメモ).

These pages exist to explain the app and provide the public home page, privacy policy, and
terms of service required for Google OAuth branding and verification. They are plain static
HTML/CSS with no JavaScript, analytics, external fonts, or third-party requests.

## Pages

| File | Google Auth Platform field |
| --- | --- |
| `index.html` | Application home page |
| `privacy.html` | Application privacy policy link |
| `terms.html` | Application terms of service link |
| `icon.png` | App logo (120 × 120 px; same as `docs/branding/voicememo-oauth-logo-120x120.png`) |
| `styles.css` | Shared stylesheet |

## Suggested Branding settings

- **App name**: `Voice Memos` (match the app label and page title)
- **App logo**: `icon.png` (120 × 120 px, PNG, under 1 MB)
- **Application home page**: the public URL of `index.html`
- **Application privacy policy link**: the public URL of `privacy.html`
- **Application terms of service link**: the public URL of `terms.html`
- **Support email** / **Developer contact**: `naofum@gmail.com`
- **Authorized domain**: the domain that hosts these pages (for example `naofum.github.io` when published with GitHub Pages). Add it under **Authorized domains** in Google Auth Platform; all three page URLs must be on an authorized domain.

## Hosting

Publish the contents of this directory together (keep `styles.css` and `icon.png` next to the
HTML files). For example, with GitHub Pages serving this repository's `docs/` folder, the pages
are available under:

- `https://<user>.github.io/VoiceMemo/voicememo-oauth-branding/`
- `https://<user>.github.io/VoiceMemo/voicememo-oauth-branding/privacy.html`
- `https://<user>.github.io/VoiceMemo/voicememo-oauth-branding/terms.html`

`.nojekyll` is included so files are served as-is. Relative links are used throughout, so the
pages also work under any other HTTPS path or domain.

## Notes

- The privacy policy describes the actual behavior of Voice Memos: audio and transcripts stay
  on device by default; Google Drive backup is optional and off by default; the app requests
  `openid`, `email`, and `drive.file`; OAuth tokens are encrypted with Android Keystore; the
  developer does not receive recordings or transcripts.
- Page dates: 2026-12-31. Update the “Last updated” date in `privacy.html` and `terms.html`
  whenever their content changes.
- Contact: [naofum@gmail.com](mailto:naofum@gmail.com)
