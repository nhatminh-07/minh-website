# Deploy to GitHub Pages

This project builds with Astro and can be deployed to GitHub Pages via the included GitHub Actions workflow.

Choose one of the options below:

1) Publish as a user site (recommended for a personal site): create a repository named `USERNAME.github.io` (replace `USERNAME` with your GitHub username). Push this repo's contents to that repository and GitHub Actions will build and publish to the site URL.

2) Publish as a project site: keep this repository name and use GitHub Pages in repository settings (the Pages action will publish to the repository site URL).

Local steps to push to a new repository (SSH):

```bash
git remote add origin git@github.com:USERNAME/REPO.git
git branch -M main
git add .
git commit -m "Initial site"
git push -u origin main
```

Or using HTTPS:

```bash
git remote add origin https://github.com/USERNAME/REPO.git
git branch -M main
git add .
git commit -m "Initial site"
git push -u origin main
```

Notes:
- The workflow triggers on pushes to `main`. If your default branch is `master` or another name, either rename the branch or update `.github/workflows/pages.yml`.
- For a user site (USERNAME.github.io), the repository must be named exactly `USERNAME.github.io`.
- GitHub will use the workflow's artifact (`dist`) as the Pages content. No secrets are required; the default `GITHUB_TOKEN` provides permissions to publish.

If you want, I can:
- create a new remote and push for you (you must provide the repository URL or grant credentials), or
- rename the branch used by the workflow to match your repo's default branch.
