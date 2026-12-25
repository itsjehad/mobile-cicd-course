# Episode 2 Exercise — Mobile Git Hygiene, Secret Safety & Branching

- **Estimated Time:** 15 minutes
- **Prerequisites:** Git installed locally (`git --version`)
- **Provided Files Used:** `examples/mobile.gitignore` and `examples/pull_request_template.md` (no external repositories or cloud accounts required)

---

## Part 1 — Practice the Tracked-File Trap (7 minutes)

1. Create a brand-new temporary practice folder outside your real projects:
   ```bash
   mkdir -p /tmp/mobile-git-lab && cd /tmp/mobile-git-lab
   git init -b main
   ```
   > **First-time Git setup:** If `git commit` asks who you are (`Author identity unknown`), configure a local name and email for this practice repo:
   > ```bash
   > git config user.name "Your Name"
   > git config user.email "you@example.com"
   > ```
2. Create starter mobile files that CI needs, plus one fake secret file:
   ```bash
   mkdir -p gradle/wrapper
   echo '{}' > Package.resolved
   echo 'WRAPPER' > gradle/wrapper/gradle-wrapper.jar
   echo '{}' > config.json
   echo 'FAKE_KEY_FOR_DEMO' > AuthKey_DEMO.p8
   git add .
   git commit -m "Initial commit with accidental fake key"
   ```
3. Copy `examples/mobile.gitignore` into `/tmp/mobile-git-lab/.gitignore` and commit it (replace `/path/to/examples` with the local folder where you downloaded this episode's `examples/` directory):
   ```bash
   cp /path/to/examples/mobile.gitignore .gitignore
   git add .gitignore
   git commit -m "Add mobile .gitignore"
   ```
4. Prove Git is **still tracking** `AuthKey_DEMO.p8`:
   ```bash
   echo 'FAKE_KEY_FOR_DEMO_CHANGED' > AuthKey_DEMO.p8
   git status --short
   ```
   You should see `M AuthKey_DEMO.p8`.
5. Stop tracking it without deleting your local file, then confirm `.gitignore` now catches it:
   ```bash
   git rm --cached AuthKey_DEMO.p8
   git commit -m "Stop tracking AuthKey_DEMO.p8"
   git check-ignore -v AuthKey_DEMO.p8
   ```
   > **Teammate warning:** `git rm --cached` keeps the local file on *your* disk, but because the commit deletes the file from Git tracking, when teammates pull that commit Git can remove the file from their local folders too. Warn teammates before pushing if they need to back up a local file (such as `local.properties` or `.env`).
6. Prove the old secret is **still inside Git history**:
   ```bash
   git log --oneline -- AuthKey_DEMO.p8
   git show HEAD~2:AuthKey_DEMO.p8
   ```
   Notice that `FAKE_KEY_FOR_DEMO` is still readable in the earlier commit. If this were a real key, you would revoke or rotate it first.

---

## Part 2 — Verify Lock Files & Wrapper Are Not Ignored (3 minutes)

Run `git check-ignore -v --no-index` against the files CI requires:
```bash
git check-ignore -v --no-index Package.resolved gradle/wrapper/gradle-wrapper.jar config.json
```
Expected result: **no output** (exit code `1`), meaning none of those files are ignored.

Now test a build artifact and personal setting:
```bash
mkdir -p DerivedData xcuserdata
touch App.ipa local.properties
git check-ignore -v DerivedData/ App.ipa xcuserdata/ local.properties
```
Expected result: all four paths print their matching line inside `.gitignore`.

---

## Part 3 — Practice a Small Branch & PR Template (5 minutes)

1. Create a short feature branch and copy the PR template:
   ```bash
   git switch -c chore/add-pr-template
   mkdir -p .github
   cp /path/to/examples/pull_request_template.md .github/pull_request_template.md
   git add .github/pull_request_template.md
   git commit -m "Add mobile pull request template"
   git log --oneline --graph --decorate --all
   ```
2. Write down the four core rules for a GitHub ruleset on `main` (and which ones you turn on right now before Module 3):
   - **ON:** Require a pull request before merging (set required approvals to `0` if working solo, `1+` on a team — keep the pull request rule turned on)
   - **OFF until Module 3:** Require status checks to pass (leave this rule off until Module 3 when we create a real GitHub Actions workflow — GitHub only lets you require checks that have run recently)
   - **ON:** Block force pushes
   - **ON:** Restrict deletions

---

## Self-Check List
- [ ] `git status --short` showed `M AuthKey_DEMO.p8` even after adding `.gitignore`.
- [ ] `git rm --cached AuthKey_DEMO.p8` left `AuthKey_DEMO.p8` on disk while removing it from Git tracking.
- [ ] `git check-ignore -v AuthKey_DEMO.p8` printed `.gitignore:39:*.p8`.
- [ ] `git show` confirmed `FAKE_KEY_FOR_DEMO` remained in the earlier commit history.
- [ ] `Package.resolved`, `gradle/wrapper/gradle-wrapper.jar`, and `config.json` were **not** ignored.
- [ ] Your branch `chore/add-pr-template` contains one focused commit cleanly ahead of `main`.
