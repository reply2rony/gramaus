# GRAMAUS SUITE Web Tool

Light, mobile-first, Bengali-first web tool for **Grameen Manobic Unnayan Sangstha (GRAMAUS)** — members, loans, kisti collection, savings, passbook, collection sheets, reports, approvals and bulk SMS.

**Live page:** https://reply2rony.github.io/gramaus-suite-web-tool/ (GitHub Pages, `main` branch)

## How it works

- The page stores nothing itself. Every read and write goes to the live Google Sheet through the GRAMAUS SUITE Apps Script JSONP API (`/exec` endpoint, `?fn=<name>&arg=<json>&token=<token>&callback=<cb>`).
- No login screen — it opens directly as Admin (Admin01) while the login bypass is on. The bypass token is embedded in the page's JavaScript: anyone with the live link can act as Admin on the live sheet until the token is rotated or login is re-enabled.
- Kisti math (locked): total = principal + flat interest; Weekly 46 kisti (45+1) / Monthly 12 (11+1); first (n−1) kisti at the round figure, last kisti = remainder.
- Photo upload is not in v1 (no upload path over JSONP) — members are added without a photo.

## Updating the live page

1. Edit the tool in Muse (artifact `gramaus-suite-web-tool`), or edit `index.html` directly.
2. Export the artifact (`artifact.export`) to get the fresh HTML.
3. Apply the two Blogger-compat fixes if they are not already in (status-message + "more" title use `innerHTML`, not `textContent`, so Bengali renders correctly where the page is embedded).
4. Push `index.html` to this repo's `main` branch — GitHub Pages republishes automatically within a minute or two. No separate deploy step.

Full API spec: `~/workspace/microcredit-app/webtool/API-SPEC.md` (not in this repo).
