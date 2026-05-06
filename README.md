# My Story — Legal Pages

Static GitHub Pages site for the App Store-required Privacy Policy and Terms of Use.

## Files

- `index.md` — landing page with EN/RU links.
- `privacy.md`, `terms.md` — English (primary).
- `privacy.ru.md`, `terms.ru.md` — Russian.
- `_config.yml` — Jekyll config (Cayman theme, built-in on GitHub Pages).

## Publishing to GitHub Pages

One-time setup, ~5 minutes:

```bash
cd legal
git init
git checkout -b main
git add -A
git commit -m "Initial legal pages"

# Create a public repo and push (replace OWNER if needed):
gh repo create mystory-legal --public --source=. --push
```

Then in the browser:

1. Open <https://github.com/OWNER/mystory-legal/settings/pages>.
2. **Source** → "Deploy from a branch".
3. **Branch** → `main` / `(root)`.
4. Save. After ~1 minute the site is live at:

   - <https://OWNER.github.io/mystory-legal/>
   - <https://OWNER.github.io/mystory-legal/privacy.html>
   - <https://OWNER.github.io/mystory-legal/terms.html>

These three URLs are what you paste into App Store Connect (Privacy Policy URL field) and the App's `auth.termsDisclaimer`.

## Updating

Edit the `.md` files locally, commit, push. GitHub Pages rebuilds in ~30 seconds.

## Notes

- Bump the **Effective date** in each document when you make material changes.
- This is a starting template based on standard ASC requirements; review the wording before submitting.
- The site is intentionally minimal — no JS, no analytics, no cookies — to make ASC privacy reviews trivial.
