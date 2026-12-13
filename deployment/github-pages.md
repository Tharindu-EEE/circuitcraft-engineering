# GitHub Pages Deployment

## Recommended Setup

1. Create a private GitHub repository named `circuitcraft-engineering`.
2. Add the project files and commit to the `main` branch.
3. Open repository Settings, then Pages.
4. Set Source to **GitHub Actions**.
5. Keep the workflow in `.github/workflows/pages.yml`.
6. Add a GitHub Pages custom domain only if one is purchased.
7. Verify the deployed pages and all internal links.

## Local Preview

```powershell
cd "D:\vs code projects\CircuitCraft_Engineering"
python -m http.server 8080 --directory website
```

Visit `http://localhost:8080/`.

## Update

```powershell
git add .
git diff --stat
git diff --check
git commit -m "Update CircuitCraft Engineering website"
git push origin main
```

Do not commit API keys, form credentials, .env files or private client documents.
