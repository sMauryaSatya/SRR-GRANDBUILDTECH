# SRR Grand BuildTech — Website

Scroll-driven, cinematic landing page for **SRR Grand BuildTech**, building contractors in Kolapakkam, Chennai. As you scroll, a 242-frame film of a blueprint turning into a finished tower plays on a canvas, followed by About, Services, Projects and Contact sections.

## Features

- Scroll-scrubbed canvas animation (242 WebP frames, 1600×900), preloaded in the background with a loading bar
- Six animated chapters: Plan → Prepare → Build → Finish → Fit out → Handover
- Dark theme with amber accents, responsive down to mobile
- Quote form with no backend: sends the enquiry via WhatsApp or email
- Respects `prefers-reduced-motion`
- Zero build step, no dependencies (only the Inter Tight Google Font)

## Project structure

```
.
├── index.html            # the whole site (HTML + CSS + JS)
├── frames/               # f_0001.webp … f_0242.webp animation frames
├── assets/og-image.jpg   # social share preview
├── favicon.svg
└── .github/workflows/    # GitHub Pages deploy
```

## Run locally

Frames load via `<img>`, so any static server works:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this repo to GitHub (branch `main`).
2. Go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The included workflow publishes the site on every push. It will be live at `https://<username>.github.io/<repo>/`.

All asset paths are relative, so it works under a repo sub-path or a custom domain.

## Customising

- **Contact details / copy:** edit the Contact section and footer in `index.html`. The form's WhatsApp number and email are set at the bottom of the `<script>`.
- **Chapter text:** the `CH` array in the script.
- **Animation:** replace the files in `frames/` keeping the `f_0001.webp` naming. If the frame count changes, update `N` in the script. `#film{height:640vh}` controls the scroll length.

## License

All rights reserved. See [LICENSE](LICENSE).
