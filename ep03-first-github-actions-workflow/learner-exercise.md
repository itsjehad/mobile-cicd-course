# Episode 3 Exercise — Your First GitHub Actions PR Check & Ruleset Rule 2

- **Estimated Time:** 20 minutes
- **Prerequisites:** Git installed locally (`git --version`) and a free GitHub account with a **public** practice repository (standard GitHub-hosted runners are free on public repositories)
- **Provided Files Used:** `examples/pr-checks.yml` and `examples/check-secret-files.sh` (no external code or private credentials required)

---

## Where Each File Goes in Your Practice Repository

| Provided File | Exact Destination Path in Your Repo |
| :--- | :--- |
| `examples/pr-checks.yml` | `.github/workflows/pr-checks.yml` |
| `examples/check-secret-files.sh` | `scripts/check-secret-files.sh` |

> **First-time Git setup:** If `git commit` asks for your identity (`Author identity unknown`), run:
> ```bash
> git config user.name "Your Name"
> git config user.email "you@example.com"
> ```

---

## Part 1 — Add the Workflow and Script on `main` (5 minutes)

1. Clone your public practice repository (or initialize a new public GitHub repo) and copy both provided files into their exact paths (replace `/path/to/examples` with the folder where you downloaded this episode's `examples/` files):
   ```bash
   mkdir -p .github/workflows scripts
   cp /path/to/examples/pr-checks.yml .github/workflows/pr-checks.yml
   cp /path/to/examples/check-secret-files.sh scripts/check-secret-files.sh
   chmod +x scripts/check-secret-files.sh
   ```
2. Test the script locally before committing:
   ```bash
   bash scripts/check-secret-files.sh
   echo "Exit code: $?"
   ```
   Expected output: `No signing files are tracked by Git.` with exit code `0`.
3. Commit both files to `main` and push:
   ```bash
   git add .github/workflows/pr-checks.yml scripts/check-secret-files.sh
   git commit -m "Add PR checks workflow and secret file check script"
   git push origin main
   ```
   > **Note (if continuing from Episode 2):** If your Episode 2 `main` ruleset already requires pull requests (without admin bypass), commit these two files on a branch such as `chore/add-pr-checks`, open a pull request on GitHub, and merge it into `main` instead of pushing directly.
4. Open the **Actions** tab on GitHub and confirm the `PR checks` workflow ran on `main` and the **`secret-files`** job passed with a green checkmark.

---

## Part 2 — Trigger a Real Failure on a Pull Request & Fix It (10 minutes)

1. Create a short feature branch and commit a **fake** `.p8` file (NEVER use a real key — use only `FAKE_KEY_FOR_DEMO`):
   ```bash
   git switch -c test/trigger-secret-check
   printf 'FAKE_KEY_FOR_DEMO\n' > AuthKey_DEMO.p8
   git add -f AuthKey_DEMO.p8
   git commit -m "Test PR check with fake key file"
   git push -u origin test/trigger-secret-check
   ```
2. Open a pull request on GitHub from `test/trigger-secret-check` into `main`.
3. Watch the **`secret-files`** check fail with a red X. Click **Details** → open the **`secret-files`** job → expand the **`Look for signing files`** step and read the error:
   ```text
   Signing files are tracked by Git:
   AuthKey_DEMO.p8
   ```
   > **Real-world reminder:** If you ever push a real signing key or API key, **revoke or rotate it first**. A pull request check runs *after* `git push`, so the key has already left your laptop.
4. Untrack the fake file locally, commit, and push the fix:
   ```bash
   git rm --cached AuthKey_DEMO.p8
   git commit -m "Stop tracking AuthKey_DEMO.p8"
   git push origin test/trigger-secret-check
   ```
5. Return to the pull request on GitHub. Confirm `PR checks` automatically runs again (`synchronize` event) and **`secret-files`** turns green.

---

## Part 3 — Turn On Rule 2 in Your `main` Ruleset (5 minutes)

1. In your practice repository on GitHub, open **Settings → Rules → Rulesets** and edit the ruleset protecting `main` from Episode 2 (or create a new ruleset targeting the **Default branch**).
2. Enable **Require status checks to pass**.
3. Click **Add checks**, search for **`secret-files`**, and select it. (It appears because it completed successfully in this repository within the last 7 days.)
4. Save changes. Your four core rules for `main` are now all turned **ON** (`4 / 4 rules ON`):
   - **ON:** Require a pull request before merging (`0` required approvals on a solo project)
   - **ON:** Require status checks to pass (`secret-files`)
   - **ON:** Block force pushes
   - **ON:** Restrict deletions

---

## Honest Limits & Hardening Roadmap

- `scripts/check-secret-files.sh` checks **tracked file names only**. It does **not** detect secrets pasted inside source files, does **not** search older commits in Git history, and does **not** replace GitHub push protection.
- On case-sensitive Linux runners (`ubuntu-24.04`), `git ls-files` globs are case-sensitive by default (lowercase extensions in this beginner script).
- This Episode 3 workflow references `actions/checkout@v7` by major tag for beginner readability. Pinning actions to full 40-character commit SHAs and additional CI hardening are covered in **Module 7**.
- On multi-developer repositories, combine this workflow with at least `1` required reviewer approval and `CODEOWNERS` so a pull request cannot weaken the check script without review.

---

## Self-Check List
- [ ] `.github/workflows/pr-checks.yml` and `scripts/check-secret-files.sh` are in their exact paths.
- [ ] Local `bash scripts/check-secret-files.sh` exited `0` on a clean branch and `1` when `AuthKey_DEMO.p8` was tracked.
- [ ] The pull request failed on the **`Look for signing files`** step and printed `AuthKey_DEMO.p8`.
- [ ] Pushing `git rm --cached AuthKey_DEMO.p8` re-ran `secret-files` automatically and turned the check green.
- [ ] Rule 2 (**Require status checks to pass**) is turned **ON** with **`secret-files`** selected (`4 / 4 rules ON`).
