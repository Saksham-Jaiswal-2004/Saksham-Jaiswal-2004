# Setup — Saksham-Jaiswal-2004 GitHub profile

## Repository layout

Copy these files into the repository named exactly `Saksham-Jaiswal-2004`:

```text
Saksham-Jaiswal-2004/
├── .github/
│   └── workflows/
│       └── metrics.yml
├── assets/
│   └── header.gif
├── README.md
└── github-metrics.svg       # created by the workflow
```

## 1. Upload the files

1. Open `https://github.com/Saksham-Jaiswal-2004/Saksham-Jaiswal-2004`.
2. Upload `README.md`, the `assets/header.gif` file, and `.github/workflows/metrics.yml`.
3. Keep the paths and filenames exactly as shown.

## 2. Create the metrics token

GitHub Metrics recommends a personal access token because the workflow reads account-level information that the automatically supplied repository token cannot access.

1. Open GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic).
2. Generate a token. For public profile metrics, start with no scopes; the Metrics documentation says no scopes are generally required. Add only the minimum additional scope if a selected feature reports that it needs one.
3. In the profile repository, open Settings → Secrets and variables → Actions → New repository secret.
4. Name it `METRICS_TOKEN` and paste the token as its value.

Do not put the token in README, workflow YAML, or a committed file.

## 3. Enable Actions and run

1. Open the repository's Actions tab.
2. If prompted, enable GitHub Actions.
3. Select **Update GitHub Metrics** and choose **Run workflow**.
4. Wait for the run to complete. It should commit `github-metrics.svg` to the repository.
5. Refresh your profile page.

The workflow also runs daily. If the SVG is not created, inspect the failed job log and check that the secret is named exactly `METRICS_TOKEN` and that Actions are enabled.

## Notes

- The external GitHub Readme Stats, Streak Stats, Activity Graph, and Profile Trophy image endpoints have been removed from the README to avoid depending on those live image services.
- GitHub Metrics now provides the profile dashboard, language breakdown, full-year contribution calendar, and its own GitHub achievements panel. This is an achievements-based replacement, not a pixel-for-pixel copy of the separate GitHub Profile Trophy service.
- Holopin remains linked to your existing Holopin username.
- The GIF is stored in your repository, so it is served from your own profile repository rather than a third-party image host.
