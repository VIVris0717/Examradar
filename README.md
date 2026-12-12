# EXAMRADAR AI — v1.0

A zero-budget, local-first current-affairs and revision PWA for Android and desktop.

## What's included

- Responsive dashboard and navigation
- Public news discovery through GDELT DOC API
- Headline categorization and search
- SSC and UPSC preparation areas
- Bookmarking
- Personal question-and-answer revision cards
- Local practice generator
- Quiz history and accuracy tracking
- JSON data export and local data deletion
- PWA manifest and service worker

## Important limitations (v1.0)

1. News discovery uses GDELT's public DOC API. Coverage, availability, CORS access and returned results depend on that service. The app does not guarantee complete coverage of all current affairs.
2. The quiz generator is a transparent local practice generator. Article questions test category recognition; personal revision-card answers are for self-review and are not automatically graded. It is not yet a genuine LLM-powered SSC/UPSC mock-test engine.
3. Exam alerts are official portal shortcuts, not an automated notification crawler.
4. User data is stored in browser localStorage. It does not sync between devices. Clearing browser data can remove it; use Export my data regularly.
5. The service worker caches the app shell, not all live news. Open the app once online before expecting offline access to the interface.
6. Google Fonts are optional external assets; system fonts remain available if offline.

## Run locally

You need Python 3 installed. From this folder run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Do not open `index.html` directly with `file://` if you want PWA/service-worker features.

## Deploy free

You can deploy this static folder using GitHub Pages or Cloudflare Pages free static hosting.

### GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, select deployment from the main branch and root folder.
4. Open the generated HTTPS URL.
5. On Android Chrome, use menu → Add to Home screen / Install app.

### Cloudflare Pages
1. Create a Pages project.
2. Connect the GitHub repository or upload the static files.
3. Use no build command; output directory is the repository root.
4. Open the HTTPS deployment URL and install it from the browser.

## Privacy

This first version has no user account or cloud database. Saved articles, notes, bookmarks and quiz history remain in the current browser profile. Do not use a shared/public device for private study data.

## Next development milestones

- Add verified official RSS/source registry and server-side aggregation.
- Add optional Supabase sync only if needed.
- Add optional free-tier LLM provider adapter, with secure server-side key storage.
- Generate factual MCQs only from verified source-backed notes.
- Add official SSC/UPSC notification monitoring.
- Add data import/restore and cross-device sync.
