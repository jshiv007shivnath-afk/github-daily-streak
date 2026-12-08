# GitHub Daily Contribution Streak Keeper

Automated daily commit, pull request, and code review repository designed to keep your GitHub contribution graph active and dark green with **100 to 500 contributions every single day**, running entirely in the cloud via GitHub Actions.

## Features
- **100 to 500 Commits Daily**: Automatically creates a randomized batch of 100 to 500 commits every day at 9:00 AM IST on a dedicated branch.
- **Automated Pull Requests & Code Reviews**: Opens a Pull Request for every daily batch, runs an automated diff check, submits a formal PR review, and merges with `--merge` so all commits are preserved in `main`.
- **Full Activity Breakdown (Commits + PRs + Code Reviews)**: When `GH_PAT` is configured, your personal account opens the daily streak PR (counting toward PRs & Pull Shark) and formally approves the bot's daily summary PR (counting toward Code Reviews).
- **Safe & Blazing Dark Green**: Maximizes streak intensity while staying within GitHub's optimal safety thresholds.
- **Personalized Attribution**: Configured for `jshiv007shivnath-afk` (`jshiv007.shivnath@gmail.com`).
- **Manual Trigger**: Option to trigger on-demand via `workflow_dispatch` with a custom commit count whenever desired.

---

## Setup Instructions

### 1. Enable GitHub Actions Write & PR Permissions
In your GitHub repository:
1. Go to **Settings** > **Actions** > **General**.
2. Scroll down to **Workflow permissions**.
3. Select **Read and write permissions**.
4. Check **Allow GitHub Actions to create and approve pull requests**.
5. Click **Save**.

### 2. Optional (Recommended): Add `GH_PAT` Secret for Personal PR & Code Review Credit
By default, `GITHUB_TOKEN` credits PRs and reviews to `github-actions[bot]`. To credit **Pull Requests** and **Code Reviews** directly to your personal GitHub profile:
1. Go to GitHub **Settings** > **Developer settings** > **Personal access tokens** > **Tokens (classic)** (or Fine-grained tokens).
2. Generate a token with **`repo`** scope (or `Contents: Read and write` + `Pull requests: Read and write` on this repo).
3. In this repository, go to **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
4. Name it `GH_PAT` and paste the token.

### 3. Triggering Manually
You can test the workflow anytime without waiting for the 9:00 AM schedule:
1. Go to the **Actions** tab on your GitHub repository: [Actions](https://github.com/jshiv007shivnath-afk/github-daily-streak/actions).
2. Select **Daily Contribution Streak Keeper** from the workflows list on the left.
3. Click the **Run workflow** dropdown (optionally specify any custom count like `150`) and press the green **Run workflow** button.
