# gh-deployment-workflow

A minimal CI/CD project that automatically deploys a static website to **GitHub Pages** using **GitHub Actions** — every time `index.html` is updated on the `main` branch.

## Live site

```
https://<your-username>.github.io/gh-deployment-workflow/
```

---

## Project structure

```
gh-deployment-workflow/
├── .github/
│   └── workflows/
│       └── deploy.yml   # GitHub Actions workflow
├── index.html           # The static website
└── README.md
```

---

## How it works

The workflow in `.github/workflows/deploy.yml` is triggered **only when `index.html` changes** on the `main` branch, keeping the pipeline lean and purposeful.

```
Push to main  ──►  index.html changed?
                        │
                   Yes ─┤
                        ▼
              Checkout code
                        │
                        ▼
              Configure GitHub Pages
                        │
                        ▼
              Upload site artifact
                        │
                        ▼
              Deploy to GitHub Pages  ──►  Live at <username>.github.io/...
```

### Workflow steps

| Step | Action used | Purpose |
|---|---|---|
| Checkout | `actions/checkout@v4` | Pull latest code |
| Setup Pages | `actions/configure-pages@v5` | Prepare GitHub Pages environment |
| Upload artifact | `actions/upload-pages-artifact@v3` | Bundle the site |
| Deploy | `actions/deploy-pages@v4` | Publish to Pages |

---

##  One-time setup

1. **Fork or clone** this repository.
2. Go to **Settings → Pages** in your repo.
3. Under *Build and deployment*, set the **Source** to **GitHub Actions**.
4. Push any change to `index.html` on `main` — the workflow fires automatically.

---

## Concepts covered

- **GitHub Actions** — event-driven automation pipelines
- **GitHub Pages** — free static site hosting from a repo
- **Continuous Deployment** — code ships to production on every qualifying push
- **Path filtering** — workflows run only when relevant files change (`paths:` key)
- **Environments & permissions** — scoped `id-token` + `pages: write` permissions for secure deployments

---

## Related Projects

- [server-stats.sh](https://github.com/Gbolahan28/server-stats) — server performance analysis script
- [log-archive](https://github.com/Gbolahan28/log-archive) — automated log archiving with cron support
- [nginx-log-analyser](https://github.com/Gbolahan28/log-archive) - simple CLI tool that compresses log files into a timestamped .tar.gz

---

## Project Url

Sample log file sourced from the [roadmap.sh DevOps projects] https://roadmap.sh/projects/github-actions-deployment-workflow.