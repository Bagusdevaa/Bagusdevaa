# Bagusdevaa — Agent Notes

mode: solo
base branch: main

## Test checklist (must pass before release to main)

- Run the "Update README cards" workflow (`workflow_dispatch`) and confirm it succeeds
- Open `profile/stats.svg` and `profile/top-langs.svg` and check both render

## Hotspots (conflict-prone files — check before touching)

| File | Owner | Resolution precedent |
|------|-------|----------------------|

## Tech debt

## Repo-specific notes

- This is the GitHub profile README repo. `profile/*.svg` are generated daily by
  `.github/workflows/grs.yml` and committed by `github-actions[bot]`; never edit them by hand.
- Both cards use the `STATS_TOKEN` secret (a personal access token), so private repos owned by
  the account count. Repos owned by organizations never count: the top languages query is
  hardcoded to `ownerAffiliations: OWNER`.
- The README links the cards by relative path; GitHub serves them with a 5-minute CDN cache,
  so a fresh card can take a few minutes to show on the profile page.
