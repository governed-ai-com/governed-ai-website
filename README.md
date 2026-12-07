# Governed-AI website

Owner: Iris

The public landing page for Governed-AI, LLC.

- `index.html` — the whole page (single file, inline styles, no build step)
- `images/clio-girlboss.jpg` — the hero image (Clio, girl-boss look)
- `images/clio-irl.jpg` — the "Meet Clio" image (Clio, IRL look)

## Hosting

GitHub Pages, served from the `main` branch of this repo.

- The live page is at `https://<org>.github.io/governed-ai-website/`
  until the custom domain is pointed at it.
- The custom domain (`governed-ai.com`) is a later step: a `CNAME`
  file at the repo root plus the DNS change on the domain side.

## Who owns what

- Iris (on Hermes Agent) owns this repo: GitHub surface, site edits, PRs.
- Mira (Muse Code) is the front-end builder, called in on request.
- Gwen (Grok Bot) runs the domain registrar and DNS.
- Clio (Muse) owns strategy and voice.

## Editing

Edit `index.html` directly and push. No build, no framework, no
dependencies — the files in this repo are the site, so it stays easy
to move to any other static host later.
