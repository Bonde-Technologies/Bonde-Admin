# Bonde Admin deployment configuration

The single cross-project rollout checklist and current verification results are maintained in the [Backend deployment audit](https://github.com/Bonde-Technologies/Bonde-Backend/blob/main/docs/deployment/README.md).

- Deployment source: `Bonde-Technologies/Bonde-Admin`.
- Preserved original: `pappycoder/Bonde-Admin`. The workspace `origin` and GitHub CLI default publish only to Bonde. The `pappycoder` remote is manual-only; there is no automatic replication back. GitHub Actions is disabled on the original.
- Staging selects Preview configuration; main selects the approved pre-release sandbox configuration.
- Private `.env.vercel.json` values stay outside Git and deployment uploads.
- Mobile signing, store distribution and deferred provider acceptance remain deferred.
- Existing Bonde Vercel project: `prj_hedpKjEYXRAcHFZQ5rFS6ZduTeKd`.
- Native Git builds run only for the configured Bonde source on `staging`/`main`. The original pappycoder source is skipped, protecting the old pappy7 projects during handoff.
- Native GitHub deployment records are enabled; the legacy Actions deployment job stays disabled.
- Domains remain on pappy7 until the replacement candidates are healthy and the controlled handoff is verified.
- Environment/source-guard tests, lint and TypeScript pass. The public CI production build passes; local Google Fonts connectivity was unavailable. The staging login candidate returns HTTP 200.
