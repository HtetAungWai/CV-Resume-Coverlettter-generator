# TechBridge CV Builder

An interactive workshop site and document builder for **CVs, resumes and cover letters**, built for a TechBridge university tech club workshop. Plain HTML, CSS and JavaScript: no build step and no cost. The only server part is an optional Cloudflare Worker for the AI button.

**Live site: [htetaungwai.github.io/CV-Resume-Coverlettter-generator](https://htetaungwai.github.io/CV-Resume-Coverlettter-generator/)**


## What it does

| Tab | Purpose |
|---|---|
| Overview | CV vs resume vs cover letter, length guide |
| CV anatomy | The five standard CV sections and formatting rules |
| Write it well | Action verbs, duty-to-result bullets, cover letter structure |
| Dos and don'ts | Per-document checklists |
| Good vs bad | Side-by-side example documents |
| Build yours | Live document builder (below) |

## Builder features

| Feature | Details |
|---|---|
| Templates | Resume, CV, cover letter |
| Section ordering | Move sections up or down, switch them on or off (resume and CV) |
| Personal information | Edit every field and choose which ones appear |
| Photo | Optional. Upload, auto-crop to a square, include or remove with one click |
| Style | Arial by default at 11 pt (12 pt option), as recommended for CVs; accent colour; serif option; left or centred header; 0.75 in print margins |
| Export | PDF (print dialog), Word `.doc`, HTML, plain text, Markdown |
| Projects | Save and load your work as `.json`; autosaves in your browser |
| AI (optional) | "Improve with AI" polishes your notes. No login and no API key for users |

Photos suit some countries and not others, so the photo is off by default. For documents with a photo, use the **PDF** export; Word may not display embedded photos.


## Enable the AI assistant

No login and no API key for users. The page sends the request to a small Cloudflare Worker that holds the key.

```
Browser --(prompt)--> Cloudflare Worker --> limits check --> OpenRouter free model --> text back
```

The Worker allows **8 AI requests per visitor per day** and **300 per day in total**, with prompts up to 6,000 characters (set at the top of `worker/worker.js`).

To set it up for your own copy:

1. Get a free API key from [OpenRouter](https://openrouter.ai/keys).
2. Deploy the Worker from the `worker/` folder:
   ```bash
   cd worker
   npx wrangler deploy
   npx wrangler secret put OPENROUTER_KEY
   ```
3. Put your Worker URL in `js/config.js`:
   ```js
   AI_ENDPOINT: "https://tb-cv-ai.YOUR-SUBDOMAIN.workers.dev/"
   ```
4. Optional: add your site's address to `ORIGINS` in `worker/worker.js` so only your site can use the Worker.
5. Optional: for daily limits that survive Worker restarts, create a KV namespace (`npx wrangler kv namespace create LIMITS`) and paste its id into `wrangler.toml`. Without it, limits are kept in memory on a best-effort basis.

If `AI_ENDPOINT` is empty, the rest of the site still works; the AI button just shows a "not configured" message.


## Project structure

```
index.html        page markup
css/styles.css    styles (TechBridge palette, dark mode)
js/site.js        workshop content tabs
js/builder.js     document builder, ordering, photo, exports, AI
js/config.js      public settings (AI Worker URL)
worker/           Cloudflare Worker that holds the AI key (worker.js, wrangler.toml)
```

## Tech stack

| Layer | Choice |
|---|---|
| Markup, styles, logic | HTML, CSS, vanilla JavaScript |
| Hosting | GitHub Pages (free) |
| AI proxy (optional) | Cloudflare Worker (free plan), OpenRouter free model router |

## Privacy

Everything you type, including your photo, stays in your browser (local storage and exported files). Only the optional AI button sends text, through your Cloudflare Worker to OpenRouter; your IP address is used for the daily limit.

## Credits

CV vs resume guidance is adapted from Med School Insiders ([video](https://youtu.be/tHQXZJ2f00Y), [article](https://medschoolinsiders.com/pre-med/cv-vs-resume/)). Cover letter and tech-student tips are original to this project.

## License

MIT
