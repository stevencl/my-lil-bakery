# Contributing to Sweet Dreams Bakery

Thanks for helping out. Follow this guide for every change so reviews stay quick and `main` stays green.

## How to group the issues

The GitHub Issues list shows issues **#1 through #6** individually — they are not grouped in GitHub. Work through them **in order**, combining each pair into **one branch and one pull request**:

| PR | Issues in this PR | Example branch name |
| --- | --- | --- |
| PR 1: Phone formatting | **#1** and **#2** | `fix/1-phone-formatting` |
| PR 2: Display fixes | **#3** and **#4** | `fix/3-display-fixes` |
| PR 3: Cart improvements | **#5** and **#6** | `feat/5-cart-improvements` |

**Key rule:** Complete the two issues in a pair **one at a time** (with a separate commit for each), then push **once** and open **one PR** that closes both issues. Do not open a separate PR for each issue.

## Step-by-step workflow (repeat for each pair)

1. **Start a fresh branch from `main`.**
   - Make sure `main` is up to date (`git checkout main && git pull`).
   - Create one branch for the pair named `<type>/<first-issue-number>-<short-slug>` (use `fix` for bugs, `feat` for new behavior, `chore` for tooling or docs).
2. **Work on the first issue in the pair (for example, #1).**
   - Keep changes strictly scoped to that issue. Do not refactor neighboring code, rename things, or reformat files you didn't need to touch. If you spot another problem, open a new issue instead.
   - Add or update tests:
     - Logic in `lib/` needs a unit test in `__tests__/` (Jest).
     - User-visible or interactive changes should be covered by component tests or Playwright tests in `e2e/` where practical.
     - Distinguish testing a helper from testing whether a page uses it (for example, unit tests cover `formatPhoneNumber`; component or Playwright tests cover its use on My Orders and Admin).
   - Run focused checks for this issue, review your diff, and **commit this issue on its own**.
   - **Do not push or open a PR yet.**
3. **Work on the second issue in the pair (for example, #2) on the same branch.**
   - Follow the same scope and testing rules.
   - Run focused checks for this issue, review your diff, and **make a second commit** for it.
4. **Run the full checks before pushing.**
   Run all four commands from the repo root in this order — all must pass:

   | Step | Command | What it checks |
   | --- | --- | --- |
   | 1 | `pnpm lint` | ESLint rules |
   | 2 | `pnpm typecheck` | TypeScript types |
   | 3 | `pnpm test` | Jest unit and component tests |
   | 4 | `pnpm test:e2e` | Playwright end-to-end tests (starts or reuses the dev server) |

   Useful commands:
   - Single Jest file: `pnpm test -- __tests__/utils.test.ts`
   - Headed Playwright run: `pnpm test:e2e -- --headed`
   - Missing Playwright browsers: `pnpm exec playwright install chromium`

5. **Push and open one PR for the pair.**
   - Push the branch: `git push -u origin <branch>`.
   - Open one PR against `main`.
   - In the PR description, include a **separate `Closes #<issue>` line for each issue** in the pair (for example, `Closes #1` and `Closes #2`), and complete the PR checklist.
   - Wait for the **CI** and **E2E** workflows. If either fails, push fixes to the same branch — do not open a new PR.
6. **Move on to the next pair from `main`.**
   - Switch back to `main` (`git checkout main`, and `git pull` if the PR merged) and create a new branch for the next pair.
   - If the previous PR is still waiting on review or CI, start the next pair from `main` anyway — do not branch off an unmerged PR.

## Local setup

1. Install dependencies if `pnpm-lock.yaml` changed: `pnpm install`.
2. Start the app: `pnpm dev`, then open http://localhost:3000.
3. The database is SQLite. If the app shows no products, run `pnpm db:push` and `pnpm db:seed`.
4. The seed script creates a local admin account (`test.admin@localhost.dev` / `admin123`) and a sample **Preparing** order for that account so you can inspect both **Admin** and **My Orders** right away.

## Verification rules

Use the prepared workspace and existing test configuration. Run focused checks after each issue and the full suite before pushing the pair. If verification is blocked by an environment problem, report the failed command and blocker and return control before creating alternative test infrastructure (such as a copied project, separate database, or alternate Playwright configuration). Do not report a blocked check as passing.

- **Preparing badge (#3):** Inspect the seeded Preparing order on My Orders and confirm its badge matches the orange styling on Admin, or run a focused component or browser test for it. The product-list and cart smoke tests do not check order badges; leave the full smoke suite until both #3 and #4 are complete.
- **Playwright server reuse:** Locally, Playwright reuses a responding app at http://localhost:3000, or starts `pnpm dev` if none responds. The smoke tests allow up to 30 seconds for the initial product list to load. If port 3000 is occupied by a different app or a stale server, report that rather than switching ports or stopping an unidentified process.

## Commit message format

- Use `<type>: <summary> (#<issue>)`, for example `fix: show Preparing badge color on My Orders (#3)`.
- Present tense, under 72 characters.
- One logical change per commit; do not mix unrelated changes.
