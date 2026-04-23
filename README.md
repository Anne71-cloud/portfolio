# Saranne Ndamba — Portfolio

Live site: https://saranne-portfolio.netlify.app *(update with your actual URL)*

## How to add a new project

1. Build your new Netlify project and get the live URL.
2. Open [`projects.json`](./projects.json) in this repo.
3. Copy an existing project block (everything between `{` and `},`).
4. Paste it at the position you want it to appear in the list.
5. Edit these fields:
   - `category` — short tag shown on the card (e.g. `"Treasury"`)
   - `name` — first half of the project name (e.g. `"Trésor"`)
   - `nameAccent` — second half, shown in gold italic (e.g. `"IQ"`)
   - `tagline` — single-sentence subtitle
   - `description` — 2–3 sentence paragraph
   - `tags` — array of 3–4 short tech/concept pills
   - `url` — the live Netlify URL
6. Commit the change. Netlify auto-deploys in ~30 seconds. ✨

## Notes

- The **first project in the list** can be marked featured by adding `"featured": true,` as the first line inside its `{}`. Featured projects span the full width with a large decorative letter.
- The `index.html` file never needs to be edited — all project data lives in `projects.json`.
- Be careful with JSON syntax: every field needs a comma after it except the last one in each block. If the site breaks after an edit, you likely have a trailing comma or a missing quote. Validate at [jsonlint.com](https://jsonlint.com) if unsure.

## Stack

- Plain HTML / CSS / vanilla JavaScript
- Fonts: Fraunces (display), Inter (body), JetBrains Mono (technical)
- Hosted on Netlify with auto-deploy from this GitHub repo
