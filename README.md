# Jeyankondar

Personal legal website — law, courts and constitutionalism.

## Current version
A lightweight, responsive static website built with semantic HTML, CSS and vanilla JavaScript. The project uses no runtime framework or paid dependency.

## Pages
- `/` — Homepage
- `/articles/` — Articles and analysis
- `/news/` — Court and legal news
- `/about/` — Personal profile
- `/contact/` — Contact page

## Local preview
Open `index.html` in a browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Hosting
The repository is configured for GitHub Pages using GitHub Actions. In GitHub, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source. Each push to `main` triggers deployment.

## Editorial controls
Do not publish legal allegations as established facts. Clearly distinguish pleadings and submissions, judicial observations, findings, and operative directions. Verify case names, citations, dates and orders before publication.

## ChatGPT-assisted maintenance
The GitHub connector can read and update files in this repository. Future instructions can request edits to navigation, page copy, design tokens, page layouts and new publication pages. Review changes before deployment.

## Publishing articles and news

All public posts are stored in `content/posts.json`. Each entry uses this structure:

```json
{
  "slug": "example-case-analysis",
  "type": "article",
  "category": "Constitutional Law",
  "date": "2026-12-13",
  "title": "A sample title",
  "excerpt": "A short summary shown in the listing.",
  "body": "First paragraph.\\n\\nSecond paragraph.",
  "published": false
}
```

Use `"type": "article"` for analysis or `"type": "news"` for updates. Set `published` to `true` only after the text, dates, case details and source references have been checked. The homepage and the relevant listing page update automatically from this file. Each post opens on its own reading page. ChatGPT can add, revise or unpublish entries by editing this JSON file in GitHub.
