This page outlines the automated testing and deployment pipelines for the **Xplore NU** Android app using GitHub Actions.

---

## Overview

Our repository implements **CI/CD pipelines using GitHub Actions** to automate:

- Unit tests on every pull request to the `dev` branch
- Internal deployment to the **Play Store internal testing track** on pushes to the `qa` branch

We follow a **branching strategy** that aligns environments (Dev, QA, Prod) with workflows.

---

## Branching Strategy

![branchingstartegy](https://github.com/user-attachments/assets/7a63ea39-a3ee-4140-bc99-ebd1ea718138)

**Environments & Branches:**

| Environment | Branch    | Purpose |
|-------------|-----------|---------|
| Dev         | `dev`     | Active feature development |
| Beta/QA     | `qa`      | Internal testing & staging |
| Prod        | `main`    | Final production-ready builds |

---

## Unit Testing Workflow

**Trigger:** Pull Request opened or updated into `dev`

**Workflow File:** [`unit_testing.yml`](https://github.com/Ruthvikbr/Xplore-NU/blob/dev/.github/workflows/unit_testing.yml)

**Steps:**
1. Check out the repo (`actions/checkout`)
2. Set up Java 17 (`actions/setup-java`)
3. Generate `local.properties` with API keys from GitHub Secrets
4. Cache Gradle dependencies (`actions/cache`)
5. Run unit tests with `./gradlew test`

> All pull requests must pass this pipeline before merge to `dev`.

---

## Internal Testing Deployment Workflow

**Trigger:** Push to `qa` branch

**Workflow File:** [`internal_testing.yml`](https://github.com/Ruthvikbr/Xplore-NU/blob/dev/.github/workflows/internal_testing.yml)

**Steps:**
1. Checkout & set up Java
2. Run unit tests again
3. If successful:
   - Bump version code
   - Sign AAB using [`r0adkll/sign-android-release`](https://github.com/r0adkll/sign-android-release)
   - Deploy to **Google Play internal testing track** using [`r0adkll/upload-google-play`](https://github.com/r0adkll/upload-google-play)

> Uses encrypted credentials and secrets from GitHub for signing and publishing.

---

## Branch Protection

- `dev` branch: Requires CI unit tests to pass before merging.
- `qa` and `main` branches: Only maintainers can push.
- Deployment flows are only triggered by pushes to protected branches.

---

## Status Badges

Badges are added to the `README.md` to reflect current CI/CD status (build passing, deploy succeeded, etc.)

---