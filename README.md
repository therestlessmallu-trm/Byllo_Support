# Byllo — Legal & Support

Public information repository for **Byllo** (working name), a calm, local-first bills & money companion.

This repo hosts the documents required by the Apple App Store and Google Play, served via GitHub Pages.

## Contents

| File | Purpose | Required by |
|---|---|---|
| `PRIVACY.md` | Privacy policy | Both stores (URL field) |
| `TERMS.md` | Terms of use / EULA | Both stores (recommended; required if you have subscriptions) |
| `SUPPORT.md` | Support page + FAQ | App Store (support URL field) |
| `DATA_DELETION.md` | How to delete your data | Google Play (data deletion URL) |
| `PROMO_TERMS.md` | Launch referral offer terms | Needed before running the launch promotion |
| `SECURITY.md` | How to report a vulnerability | Good practice for a finance app |

## Setup (once)

1. Push these files to the repo (`main` branch).
2. **Settings → Pages → Deploy from branch → main / root.** GitHub renders the markdown automatically.
3. Your URLs become:
   - `https://<username>.github.io/<repo>/PRIVACY`
   - `https://<username>.github.io/<repo>/SUPPORT`
   - `https://<username>.github.io/<repo>/DATA_DELETION`
4. Paste those URLs into **App Store Connect** (Privacy Policy URL, Support URL) and **Play Console** (Privacy policy, Data deletion).

## Before publishing — placeholders to fill

Search for `[REPLACE` across all files. Every bracket must be resolved:
contact email, legal entity/developer name, jurisdiction, offer dates and cap, and the
third-party services checklist in `PRIVACY.md` (verify against the actual app build).

## Status

⚠️ These are **working drafts, not legal advice**. Have them reviewed by a qualified
professional (India DPDP Act 2023; GDPR/CCPA if distributing in the EU/US) before launch,
and re-verify every claim against the shipped app.
