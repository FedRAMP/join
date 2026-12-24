## About

This site introduces candidates to engineering and security assessment work in the FedRAMP Cybersecurity Service. It is built with [Zensical](https://zensical.org/).

## Quick Start

### Prerequisites
- Python 3.11 or later
- Zensical (installed via pip)

### Building the Site

```bash
# Install dependencies
pip install zensical

# Build the site
zensical build
```

The `html/` directory contains the site, `llms.txt`, `llms-full.txt` and an `index.md` next to each content page's `index.html`.

### Local Preview

```bash
zensical serve
```

Then open http://localhost:8000 in your browser.

## Project Structure

```
├── content/           # Markdown pages and page assets
│   └── index.md       # Main landing page
├── overrides/         # Theme customizations
│   ├── partials/      # Custom HTML partials
│   └── stylesheets/   # Custom CSS
├── html/              # Generated static site
├── zensical.toml      # Site configuration
└── DEV.md             # This file
```

## Configuration

The site is configured in `zensical.toml`. Key settings include:

- **Site metadata**: Name, description, author
- **Navigation**: Menu structure and links
- **Theme**: Material theme with custom features
- **Styling**: Custom CSS for typography and layout

## Customization

### Adding Pages

1. Create a new `.md` file in `content/` with a unique 120–160 character description in the front matter.
2. Update `nav` and `[project.plugins.llmstxt.sections]` in `zensical.toml`.
3. Run `zensical build --clean --strict` and check the rendered page and its Markdown export.

### Styling

Custom CSS is in `overrides/stylesheets/custom.css`. This file customizes typography (Merriweather font) and heading weights.

## Deployment

The generated `html/` directory contains the complete static site and can be deployed to any web hosting service (GitHub Pages, AWS S3, etc.).

## Contact

For questions about the FedRAMP Cybersecurity Service recruiting program, reach out to pete@fedramp.gov
