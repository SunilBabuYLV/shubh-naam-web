# Shubh Naam — Web

Public site for the **Shubh Naam** mobile app, hosting the privacy policy and (eventually) other legal / marketing pages.

**Live site:** https://sunilbabuylv.github.io/shubh-naam-web/

**App:** https://play.google.com/store/apps/details?id=com.shubhnaam.app

---

## What's here

| File | Purpose |
|---|---|
| `index.html` | Privacy Policy (linked from inside the app + Play Store Data Safety) |

## Deploying changes

Edit `index.html`, commit to `main`, push. GitHub Pages re-deploys in ~1 minute.

```bash
git add index.html
git commit -m "docs: update privacy policy date"
git push
```

## Why a separate repo

The main app repo (`shubh-naam`) is **private**. GitHub Pages on private repos requires a paid GitHub plan. This `-web` repo is **public** and free to host indefinitely.

---

Built and maintained alongside [Shubh Naam](https://play.google.com/store/apps/details?id=com.shubhnaam.app).
