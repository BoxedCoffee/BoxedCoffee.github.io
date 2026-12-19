# BoxedCoffee.github.io

Personal software engineering, ML, and data engineering portfolio for **Hamza Awan**.

- Live URL (once pushed to `BoxedCoffee/BoxedCoffee.github.io`): `https://boxedcoffee.github.io/`
- LinkedIn: [linkedin.com/in/hamza-awan-dev](https://linkedin.com/in/hamza-awan-dev)
- GitHub: [github.com/BoxedCoffee](https://github.com/BoxedCoffee)
- Live Web App: [boxed-gg-ten.vercel.app](https://boxed-gg-ten.vercel.app)

## Deployment Checklist

1. Extract this ZIP directly into your `BoxedCoffee.github.io` repository root (`index.html`, `.nojekyll`, and `README.md` sit at the top level — no extra subfolder).
2. **Add your resume PDF:** Copy `Hamza_Awan_Resume.pdf` into the same repository root folder so the **`Resume (PDF)`** button (`./Hamza_Awan_Resume.pdf`) works immediately.
3. Commit and push to GitHub:

```bash
git init -b main
git add index.html .nojekyll README.md Hamza_Awan_Resume.pdf
git commit -m "Update portfolio (v2 hiring-conversion pass)"
git remote add origin https://github.com/BoxedCoffee/BoxedCoffee.github.io.git
git push -u origin main
```

4. Confirm **Settings → Pages → Build and deployment** is set to deploy from `main` (`/ (root)`).

## Built-In Features
- Outcome-first layout with **Resume (PDF)**, **Print / Save PDF** (`@media print` ATS-friendly stylesheet), **GitHub**, **LinkedIn**, and one-click email copy.
- Domain filter tabs (`All`, `ML & RL`, `Backend & Systems`, `Full-Stack & Tooling`) and expandable **Architecture & Details** modals.
- Zero 404s: `LoLDraft`, `SpireZero`, `boxed-gg-ten.vercel.app`, and `neetcode-submissions` link directly; private repos (`Chess Coach`, `LoL RawAccel Tuner`) use `Demo on request` email links.
- Open Graph / Twitter metadata, inline SVG favicon, light/dark toggle, `:focus-visible` keyboard styles, `Esc` modal close, and `prefers-reduced-motion` support.
