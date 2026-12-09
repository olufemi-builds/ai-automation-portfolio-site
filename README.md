# AI Automation Portfolio Website

Personal portfolio website for Olufemi Olamoyegun, focused on workflow automation, AI-assisted business processes and application integrations.

**Live site:** https://olufemi-builds.github.io/ai-automation-portfolio-site/

## About

This is a separate website from the [AI Automation Projects repository](https://github.com/olufemi-builds/ai-automation-portfolio) and the [Data Analytics and Data Engineering portfolio](https://olufemiolamoyegun.github.io).

The site presents seven documented builds covering n8n workflows, AI-assisted content, business application integrations, customer operations prototypes and API development.

## Built with

- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Pages
- GitHub Actions

No framework, build step, package installation or paid hosting service is required.

## Run locally

Clone the repository:

```bash
git clone https://github.com/olufemi-builds/ai-automation-portfolio-site.git
cd ai-automation-portfolio-site
```

Open `index.html` in a browser, or start a local static server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

The GitHub Actions workflow in `.github/workflows/deploy-pages.yml` publishes the repository root to GitHub Pages whenever changes are pushed to `main`.

In the repository settings, confirm **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Portfolio projects

Projects link to their source folders in the separate [ai-automation-portfolio](https://github.com/olufemi-builds/ai-automation-portfolio) repository.

Project descriptions distinguish working workflow exercises from browser prototypes and development-stage API work. Planned capabilities are not presented as completed integrations.

## Responsible automation

- Do not commit API keys, passwords, tokens or other credentials.
- Sanitise workflow exports and screenshots before publishing.
- Do not expose personal, customer or confidential business information.
- Keep human review in place for consequential AI-generated outputs.
- Describe project scope, testing and limitations accurately.

## License

The repository includes an MIT license.