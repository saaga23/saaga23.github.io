# saaga23.github.io

Personal research portfolio of **Sunday Aspita Abraham** — AI Researcher (Computer Vision, NLP & LLM Evaluation).

**Live site:** https://saaga23.github.io

## Stack

- Pure HTML/CSS/JS (no build step, no dependencies)
- Deployed via GitHub Pages from the `master` branch
- Mobile-first responsive design

## Structure

```
├── index.html          # Homepage (news, research summary, selected publications & projects, now, connect)
├── research.html       # Research themes and evidence
├── publications.html   # Publications, manuscripts in preparation, presentations, submissions
├── projects.html       # Research and engineering projects with honest statuses
├── talks.html          # Conferences, talks, community roles, summits
├── cv.html             # Web-based CV
├── contact.html        # Contact information and collaboration interests
├── css/
│   └── style.css       # Global styles
├── js/
│   └── main.js         # Minimal JS (mobile nav toggle, aria-expanded, Escape to close)
├── assets/
│   ├── cv/
│   │   └── Sunday_Aspita_Abraham_CV.pdf  # Downloadable CV (updated December 2026)
│   ├── certificates/
│   │   └── neurips-2026-ml-intern-repro-participation.png
│   └── img/
│       ├── profile.jpg                   # Hero portrait
│       ├── og-card.png                   # Social sharing card (1200×630)
│       ├── favicon.svg                   # SA monogram favicon
│       └── apple-touch-icon.png          # iOS home-screen icon
├── 404.html            # Custom 404 page (served automatically by GitHub Pages)
├── robots.txt          # Crawler rules + sitemap reference
├── sitemap.xml         # Page index for search engines
└── screenshot-homepage.png  # Homepage preview image
```

## Updating Content

All content is static HTML. To update:

1. **Publications / Projects / Talks:** Edit the corresponding HTML file directly. Content is curated from primary sources (papers, GitHub, official pages), and status badges must match the verified state of each item.
2. **CV PDF:** Replace `assets/cv/Sunday_Aspita_Abraham_CV.pdf` with the latest version and update the "Last updated" line in `cv.html` and the footers.
3. **News:** Add newest items to the top of the list in `index.html`, and bump the footer date when content changes.
4. **Styling:** Edit `css/style.css`. Variables are defined in `:root`.
5. **Deploy:** Commit and push to the `master` branch. GitHub Pages deploys automatically.

## Content Sources

Website content is curated from:
- Published papers and official proceedings (PMLR 319, ICMLDE 2026, LAUTECH 2026)
- Public GitHub repositories and Hugging Face Spaces
- Official conference pages and programmes
- Fellowship and honour confirmations
- Latest resumes (December 2026) and public scholar profiles (Google Scholar, Hugging Face, Zindi, LinkedIn)

## Privacy

- No residential address or phone number on public pages
- No private application materials
- No API keys or secrets
- No unverified claims: work in progress is labelled as such, and items with no results yet say so
