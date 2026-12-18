# Zara — IT Operations Portfolio

A responsive, bilingual (Swedish/English), multi-page portfolio built with plain HTML, CSS and JavaScript. Designed for GitHub Pages; no build tools or paid services required.

## Included pages
- `index.html` — Home
- `about.html` — About
- `skills.html` — Skills
- `projects.html` — Project templates
- `education.html` — Education
- `contact.html` — Contact
- `project-details/` — Three separate project detail templates

## Before publishing
1. Replace the profile placeholder with your own photo. Put it in `assets/images/` and update the `.profile-placeholder` section in `index.html` to use an `<img>` element.
2. Confirm the role wording and education provider / dates in `education.html` and `js/language.js`.
3. On `skills.html`, remove every technology you have not personally used. Do not publish skill levels unless you can support them with examples.
4. Replace project templates with labs you have actually completed. Add screenshots only after removing usernames, IPs, domains, keys, tokens and other sensitive information.
5. Add your LinkedIn and GitHub profile URLs in `contact.html`.
6. Update SEO description and page titles if desired.

## Language and theme
The language switcher stores the selected language in `localStorage` and keeps the visitor on the same page. Translations are in `js/language.js`. Theme preference is stored in `localStorage` by `js/theme.js`.

## Local preview
Open `index.html` in a browser. For a more realistic local preview, run a simple static server from this folder:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub account at https://github.com if you do not have one.
2. Create a public repository, for example `zara-it-portfolio`.
3. Upload the contents of this folder to the repository root (not the enclosing ZIP).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for the deployment and open the Pages URL shown in Settings → Pages.
8. Test all six pages, the three project detail pages, language switcher, theme toggle, email and phone links, and images.

### GitHub Pages paths
All internal links and asset paths are relative. This supports a project site such as `https://USERNAME.github.io/zara-it-portfolio/`. If you later move files into a subfolder, update paths accordingly.

## Accessibility and performance
- Semantic HTML landmarks and keyboard-focusable controls
- Skip link, visible active navigation state and responsive mobile navigation
- `prefers-reduced-motion` support
- No external JavaScript dependencies
- Google Fonts are optional; system fallbacks are included
