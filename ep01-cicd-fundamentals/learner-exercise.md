# Episode 1 Learner Exercise — Map Your Mobile App's CI/CD Pipeline

## Objective
Translate Episode 1's conceptual 9-stage mobile pipeline to a real mobile application you work on (or plan to build) and pinpoint every manual step that currently slows down or endangers your releases.

## Time Needed
15–20 minutes (no cloud account, paid developer account, or YAML writing required yet).

## Instructions

### Step 1 — Inventory Your Current Release Process
Write down every single step you currently take to go from **"I fixed a 1-line bug on my laptop"** to **"Testers can install the updated app on their phones."**

Be honest and granular—include every small step:
- Pulling the latest branch
- Checking Xcode / Gradle / Flutter versions
- Running unit tests (or noting when they get skipped)
- Incrementing version or build numbers
- Selecting signing certificates, provisioning profiles, or keystores
- Archiving `.ipa` or building `.aab`
- Uploading to TestFlight or Google Play Console
- Writing release notes and notifying testers

### Step 2 — Draw Your Target 9-Stage Pipeline
Using paper, a whiteboard, or Mermaid/SVG (see `architecture-diagram.mmd` for a template), map your app onto the 9 stages taught in Episode 1:

1. Developer
2. Git commit
3. GitHub repository
4. GitHub Actions workflow (specify runner OS: macOS for iOS, Linux for Android)
5. Build and automated tests
6. Fastlane
7. Signing
8. TestFlight / Google Play Internal Testing
9. Release approval

### Step 3 — Tag Ownership & Risk
Next to every step in your diagram, add two tags:
- **Owner:** `[Manual Today]` → `[GitHub Actions]` or `[Fastlane]` or `[Human Approval Gate]`
- **Failure Risk:** Write one specific thing that goes wrong when a human performs that step under deadline pressure.

## Worked Mini-Example (PulseNotes — iOS & Android)

| Current Manual Step | Target Pipeline Stage | Future Owner | Failure Risk Today |
| :--- | :--- | :--- | :--- |
| Remember to run unit tests in Xcode / Android Studio | Stage 5: Build & Tests | GitHub Actions (macOS / Linux runner) | Skipped during hotfixes; broken build reaches QA |
| Manually increment iOS and Android build numbers | Stage 6: Fastlane | Fastlane | Upload rejected for duplicate build number |
| Export signing certificate & provisioning profile from teammate's Mac | Stage 7: Signing | Fastlane (automated signing + App Store Connect API `.p8` key) | Build fails when teammate is on vacation or certificate expires |
| Drag Android App Bundle (`.aab`) into Play Console Internal track | Stage 8: Beta Distribution | Fastlane (Google Play upload) | Wrong build flavor (`debug` vs. `staging`) uploaded |
| Decide whether QA build is ready for App Store users | Stage 9: Release Approval | Human Approval Gate | Never fully automated without sign-off; stays deliberate |

## Expected Outcome / Self-Check Rubric
Your completed exercise is ready for Episode 2 when:
- [ ] Every step from code edit to tester device is accounted for.
- [ ] You clearly separated **GitHub Actions** (triggers, clean runners, jobs, secrets, approval gates) from **Fastlane** (mobile build, signing, and store upload automation).
- [ ] You identified at least **3 manual steps** that are high-risk today and **1 deliberate human gate** that should remain manual before public release.
- [ ] You did not store or copy any real passwords, signing certificates, API keys, or release keystores into your notes or repository.
