# gha-concurrency-probe

A/B experiment on GitHub Actions concurrency-group semantics under a burst of PRs.

- **Concurrency A (control):** one repo-wide concurrency group, `cancel-in-progress: false`.
  GitHub keeps at most one *pending* run per group, so when several PRs arrive in a burst,
  every queued run except the last is cancelled before its job is created. Because no job
  ever runs, no check run is attached to those PRs' head commits, and the required check
  shows **"Expected — Waiting for status to be reported"** forever.
- **Concurrency B (treatment):** concurrency group keyed by PR number. Burst members never
  share a queue slot, so every PR's check reports.

Both checks are required on `main` via branch protection. Each job just sleeps 120 s to
hold its group. Safe to delete this repo at any time.
