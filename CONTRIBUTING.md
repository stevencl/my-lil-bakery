# Contributing to Sweet Dreams Bakery

Thanks for helping out. This guide covers how we work on issues in this repo. Please follow it for every change, however small. It keeps reviews quick and `main` green.

## Before you start

1. Make sure your clone is up to date: `git checkout main && git pull`.
2. Install dependencies if `pnpm-lock.yaml` has changed: `pnpm install`.
3. Make sure the app runs: `pnpm dev`, then open http://localhost:3000.

If you're new to the repo, read the [README](README.md) first. The database is SQLite. Run `pnpm db:push` and `pnpm db:seed` if the app shows no products.

## Working on an issue

1. **Pick the next group of issues and assign them to yourself.** Work in this order: phone formatting (#1 and #2), display fixes (#3 and #4), then cart improvements (#5 and #6). Each group gets one branch and one PR. Comment on an issue if you're unsure what it asks for.
2. **Create a branch from `main` for that group.** Name it `<type>/<first-issue-number>-<short-slug>`, for example `fix/1-phone-formatting` or `feat/5-cart-improvements`. Use `fix` for bugs, `feat` for new behavior and `chore` for tooling or docs.
3. **Work on one issue at a time within the group.** Inspect its diff and test results before starting the next issue. Keep changes scoped to the group's issues. Don't refactor neighboring code, rename things or reformat files you didn't need to touch. If you spot something else that needs fixing, open a new issue for it instead.
4. **Add or update tests.**
   - Logic in `lib/` needs a unit test in `__tests__/` (Jest).
   - A change that a user can see or click should be covered by the Playwright tests in `e2e/` where practical.
   - Distinguish testing a helper from testing whether a page uses it. For phone formatting, unit tests cover the formatter; component or Playwright tests can cover its use on My Orders and Admin.

After each issue, run the relevant tests, review the change and make a separate commit. Run the full checks below once the group is complete, before pushing. Don't push or open a PR after each individual issue.

## Focused verification

Use the prepared workspace and existing test configuration. Run focused checks after each issue and the full suite before pushing the group. If verification is blocked by an environment problem, report the failed command and blocker and return control before creating alternative test infrastructure (such as a copied project, separate database or alternate Playwright configuration). Do not report a blocked check as passing.

For the Preparing badge change, inspect a Preparing order on My Orders and confirm its badge matches the orange styling on Admin, or run a focused component or browser test that checks that behavior. The product-list and cart smoke tests do not verify order badges. Leave the full smoke suite until the display-fixes group is complete.

Locally, Playwright reuses a responding app at http://localhost:3000, or starts the dev server if none responds. Reusing the server does not guarantee that client-side products have loaded; the smoke tests allow up to 30 seconds for the initial product list. If the port is occupied by a different app or a stale server, report that rather than switching ports or stopping an unidentified process.

## Full checks to run before you push

Run these from the repo root, in this order, before pushing the group's commits. All of them must pass.

| Step | Command | What it checks |
| --- | --- | --- |
| 1 | `pnpm lint` | ESLint rules |
| 2 | `pnpm typecheck` | TypeScript types |
| 3 | `pnpm test` | Jest unit and component tests |
| 4 | `pnpm test:e2e` | Playwright end-to-end tests (starts the dev server for you) |

If Playwright says the browsers are missing, run `pnpm exec playwright install chromium` once.

To run one Jest test file: `pnpm test -- __tests__/utils.test.ts`. To watch the Playwright run: `pnpm test:e2e -- --headed`.

## Commits

- Use the form `<type>: <summary> (#<issue>)`, for example `fix: show Preparing badge color on My Orders (#12)`.
- Write the summary in the present tense and keep it under 72 characters.
- One logical change per commit. Don't mix unrelated changes.

## Pull requests

1. Push your branch: `git push -u origin <branch>`.
2. Open one PR against `main` for the group. In the description, write a separate `Closes #<issue>` line for each issue resolved, so both issues close when the PR merges. For example, the phone-formatting PR needs `Closes #1` and `Closes #2`.
3. Fill in the checklist in the PR template.
4. Wait for CI. The **CI** workflow runs lint, typecheck, unit tests and the build. The **E2E** workflow runs the Playwright tests. If CI fails, fix the problem on the same branch and push again. Don't open a new PR.
5. Once CI is green, the PR is ready for review. Merge only when review requirements are satisfied.

## After your PR

After the group's PR merges, switch back to `main`, pull, and start the next group on a new branch. If review is still pending, start the next independent group from `main`; don't build it on top of the unmerged branch. Issues within a group share a branch, so #2 can use #1's formatter before that PR merges.
