# Episode 4 Exercise — Parallel Jobs, Artifacts, Summaries, and Auto-Cancel

- **Estimated Time:** 20 minutes
- **Prerequisites:** Your public practice repository from Episode 3 (with `scripts/check-secret-files.sh` and the `main` ruleset already set up).
  - **Skipped Episode 3?** Grab the Episode 3 starter files and setup instructions here first: https://github.com/itsjehad/mobile-cicd-course/tree/main/ep03-first-github-actions-workflow
- **Provided Files Used:** `examples/pr-checks.yml` and `examples/check-large-files.sh`

---

## Where Each File Goes in Your Practice Repository

| Provided File | Exact Destination Path in Your Repo | Action |
| :--- | :--- | :--- |
| `examples/pr-checks.yml` | `.github/workflows/pr-checks.yml` | Replace the Episode 3 workflow |
| `examples/check-large-files.sh` | `scripts/check-large-files.sh` | Add new script (`chmod +x`) |
| *(unchanged from Episode 3)* | `scripts/check-secret-files.sh` | Keep as-is |

> **First-time Git setup:** If `git commit` asks for your identity (`Author identity unknown`), run:
> ```bash
> git config user.name "Your Name"
> git config user.email "you@example.com"
> ```

---

## Step 1 — Add the Updated Workflow and Large-File Script on a Branch (4 minutes)

1. From an up-to-date `main`, create a short branch:
   ```bash
   git switch main
   git pull origin main
   git switch -c feat/add-large-file-check
   ```
2. Replace `.github/workflows/pr-checks.yml`, add `scripts/check-large-files.sh`, and add `large-files.txt` to `.gitignore` so local test runs stay untracked:
   ```bash
   cp /path/to/examples/pr-checks.yml .github/workflows/pr-checks.yml
   cp /path/to/examples/check-large-files.sh scripts/check-large-files.sh
   chmod +x scripts/check-large-files.sh
   printf '\nlarge-files.txt\n' >> .gitignore
   ```
3. Run the script locally to confirm it passes cleanly:
   ```bash
   bash scripts/check-large-files.sh
   echo "Exit code: $?"
   ```
   Expected output: `Tracked files over 10 MB:` followed by `- none` and exit code `0`.
4. Commit and push the branch:
   ```bash
   git add .github/workflows/pr-checks.yml scripts/check-large-files.sh .gitignore
   git commit -m "Add parallel large-files job, summary report, and concurrency"
   git push -u origin feat/add-large-file-check
   ```

---

## Step 2 — Inspect Parallel Jobs, Artifact, and Summary on a Green PR (4 minutes)

1. Open a pull request on GitHub from `feat/add-large-file-check` into `main`.
2. Open the workflow run under the **Actions** tab and verify:
   - `secret-files` and `large-files` ran in parallel.
   - `pr-summary` waited until both finished.
   - On the run summary page, you see the **Artifacts** section with `large-files-report` and the Markdown **`PR checks`** summary.
3. Once all checks are green, **squash merge** the pull request into `main` and pull `main` locally.

---

## Step 3 — Trigger a Real Failure with a 12 MB Demo File & Fix It (6 minutes)

1. Create a new branch and commit a 12 MB zero-filled demo file:
   ```bash
   git switch main
   git pull origin main
   git switch -c feat/add-onboarding-video
   head -c 12582912 /dev/zero > demo-video.mov
   git add demo-video.mov
   git commit -m "Add onboarding video"
   git push -u origin feat/add-onboarding-video
   ```
2. Open a pull request into `main` and inspect the workflow run:
   - `secret-files` passes.
   - `large-files` **fails** and prints `- demo-video.mov (12 MB)`.
   - `pr-summary` **still runs** (thanks to `if: ${{ !cancelled() }}`) and shows `large-files: failure` plus `- demo-video.mov (12 MB)` on the summary page.
3. Untrack the large file, commit, and push the fix:
   ```bash
   git rm --cached demo-video.mov
   git commit -m "Stop tracking demo-video.mov"
   git push origin feat/add-onboarding-video
   ```
4. Confirm `large-files` re-runs and turns green.
   > **History note:** Untracking `demo-video.mov` in a new commit does not erase it from that branch's history. Use **Squash and merge** so the 12 MB blob never enters `main`.

---

## Step 4 — Test Auto-Cancel with Two Quick Pushes (3 minutes)

1. On your open pull request branch, push two small commits about 5 seconds apart:
   ```bash
   printf 'note 1\n' > notes.txt && git add notes.txt && git commit -m "Quick note 1" && git push
   sleep 5
   printf 'note 2\n' >> notes.txt && git add notes.txt && git commit -m "Quick note 2" && git push
   ```
2. Open the **Actions** tab and look for the first run marked **Cancelled** while the second run completes.
   > **Short-job note:** Because `secret-files` and `large-files` are very fast, the first run may finish before the second push arrives. If both completed, try again with a shorter wait. If the first commit has no run at all, the pushes were too close together, so try again with a longer wait.

---

## Step 5 — Add `large-files` as a Second Required Check (3 minutes)

1. Open **Settings → Rules → Rulesets** and edit your `main` ruleset.
2. Under **Require status checks to pass** (already **ON** from Episode 3), click **Add checks**, search for **`large-files`**, and select it. (It appears because it passed in this repository within the last 7 days.)
3. **Do NOT add `pr-summary`** as a required check — it only writes a report and can succeed even when `large-files` fails.
4. Save changes. Rule 2 remains **ON** and now enforces two required checks: **`secret-files`** and **`large-files`**.

---

## Honest Limits & Hardening Roadmap

- Removing a large file in a later commit does not remove it from that branch's Git history; squash merging keeps it out of `main`.
- On a public repository, **any signed-in GitHub user** can download workflow artifacts. Never upload signing keys, tokens, or private data as an artifact.
- Running more jobs in parallel can finish sooner, but each job has its own runner start-up time and consumes its own runner minutes (which can cost money on private repositories).
- Actions in this beginner workflow use major tags (`@v7`, `@v8`) for readability; pinning actions to full 40-character commit SHAs is covered in **Module 7**.

---

## Self-Check List
- [ ] `.github/workflows/pr-checks.yml`, `scripts/check-large-files.sh`, and `large-files.txt` in `.gitignore` are in place.
- [ ] On a clean PR, `secret-files` and `large-files` ran in parallel, `pr-summary` waited for both, and `large-files-report` + the summary appeared.
- [ ] Tracking `demo-video.mov` (`12 MB`) made `large-files` fail while `pr-summary` still wrote the report, and `git rm --cached demo-video.mov` turned it green.
- [ ] Pushing two commits quickly showed an older run cancelled (or you tried again with a different wait).
- [ ] Your `main` ruleset requires **`secret-files`** and **`large-files`**, and does **not** require `pr-summary`.
