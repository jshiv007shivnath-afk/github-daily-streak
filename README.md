# GitHub Daily Contribution Streak Keeper

Automated daily commit, pull request, and code review repository designed to keep your GitHub contribution graph active and dark green with **100 to 500 commits every day** and **25%–30% of that count as Pull Requests & Code Reviews** (e.g., 100 commits -> 25–30 PRs & reviews, capped at 60 PRs/day for GitHub rate-limit safety), running entirely in the cloud via GitHub Actions.

## Features
- **100 to 500 Commits Daily**: Automatically creates a randomized batch of 100 to 500 commits every day at 9:00 AM IST.
- **25%–30% PRs & Code Reviews Daily**: Splits the day's commits across `25%–30%` Pull Requests (capped at `60` PRs/day to stay safe from secondary rate limits). Each PR runs local diff hygiene checks, submits a formal Code Review, and merges via `--merge` so every individual commit stays in `main`.
- **Full Profile Activity Breakdown (with `GH_PAT`)**: When `GH_PAT` is set, odd PRs are opened by your account (**Pull Requests** + **Pull Shark**) and approved by `github-actions[bot]`, while even PRs are opened by `github-actions[bot]` and formally approved by your account (**Code Reviews**).
- **Direct-Merge Fail-Safe**: If PR permissions aren't enabled yet or rate limits hit, the workflow automatically falls back to direct merge into `main` so you never miss a green square.
- **Audit Log**: Records every day's commit count, PR count, and review mode in [`DAILY_SUMMARY.md`](./DAILY_SUMMARY.md).

---

## Setup Instructions

### 1. Enable GitHub Actions Write & PR Permissions (Required for PRs!)
In your GitHub repository:
1. Go to **Settings** > **Actions** > **General**.
2. Scroll down to **Workflow permissions**.
3. Select **Read and write permissions**.
4. **Check** **"Allow GitHub Actions to create and approve pull requests"**.
5. Click **Save**.

> Until step 4 is enabled (or `GH_PAT` is added below), GitHub blocks `gh pr create` and the workflow uses direct-merge fallback (commits show green, but 0 PRs are created).

### 2. Optional (Recommended): Add `GH_PAT` Secret for Personal PR & Code Review Credit
Default `GITHUB_TOKEN` attributes PRs and reviews to `github-actions[bot]`. To credit **Pull Requests** and **Code Reviews** directly to your personal GitHub profile:
1. Go to GitHub **Settings** > **Developer settings** > **Personal access tokens** > **Tokens (classic)** (or Fine-grained tokens).
2. Generate a token with **`repo`** scope (or `Contents: Read and write` + `Pull requests: Read and write` on this repository).
3. In this repository, go to **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
4. Name it `GH_PAT` and paste the token.

### 3. Triggering Manually
1. Go to the **Actions** tab: [Actions](https://github.com/jshiv007shivnath-afk/github-daily-streak/actions).
2. Select **Daily Contribution Streak Keeper**.
3. Click **Run workflow** (optionally set `commit_count`, e.g. `100`, and `pr_percent`, e.g. `25` or `30`).
