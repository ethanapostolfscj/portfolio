# Ethan Apostol | Portfolio

Live site: https://ethanapostolfscj.github.io/portfolio/

Repository: https://github.com/ethanapostolfscj/portfolio

## About
A simple, responsive portfolio site that introduces me, lists my projects, and shows how to contact me.

## Built With
HTML, CSS, and Google Fonts (Bricolage Grotesque and Source Sans 3). No frameworks.

## Run Locally
```bash
git clone https://github.com/ethanapostolfscj/portfolio.git
cd portfolio
```
Open `index.html` in your browser.

## Deployment Steps (GitHub Pages)
1. Push the project to GitHub (`git push -u origin main`).
2. In the repo, go to **Settings > Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then click **Save**.
5. Wait 1-2 minutes. The site is live at the URL above.

Every new push to `main` redeploys the site automatically.

## Design Decisions
- **Colors:** deep teal ink on a cool off-white background with one gold accent, used only for buttons and focus outlines so the call to action stands out. Text meets WCAG AA contrast, and a dark mode follows the visitor's system setting.
- **Typography:** two fonts. Bricolage Grotesque for headings and Source Sans 3 for body text at 18px with a 1.65 line height. Text lines are capped near 55 characters for readability.
- **Spacing:** an 8px-based scale (8, 16, 24, 32, 48, 96) used through CSS variables.
- **Responsiveness:** flexible grid and flexbox layouts, with breakpoints at 768px and 480px. Project rows and the About section stack on small screens.
- **Accessibility:** skip link, visible keyboard focus, semantic HTML, and reduced-motion support.
