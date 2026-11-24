## Testing strategy

Testing on WAYWO covers four areas: the backend API, the frontend interface, end-to-end user flows, and the documentation-generation pipeline. Alongside these automated tests, we run usability tests with real users. Tests are written alongside features rather than after them, and a feature is not "done" until its tests are merged with it.

| Level | Tool | Where it lives | Runs in CI |
|---|---|---|---|
| Backend unit, integration and API tests | Pytest | `backend/` | Yes, on every PR and push to `main` |
| Frontend component tests | Vitest + React Testing Library | `frontend/tests/` (`*.test.ts`) | Yes, on every PR and push to `main` |
| End-to-end tests | Playwright | `frontend/e2e/` (`*.spec.ts`) | Being added ([#308](https://github.com/WAYWO-capstone/WAYWO/issues/308)) |
| Documentation-generation evaluation | Pytest + scoring script | backend | Manual / scheduled |
| Usability testing | Maze (design), live sessions (product) | [[Usability Testing]] | No, run with participants |

## Backend Testing

Pytest runs all backend tests. We use three levels:

- **Unit tests** check individual functions and services on their own. Examples are permission checks (only a project's owner can post updates or mark it complete), validating project state changes (active to completed), and the helpers that parse and organize project content before documentation is generated. Unit tests mock external dependencies so they run quickly.
- **Integration tests** check how the backend works with PostgreSQL through SQLAlchemy. They run against a real PostgreSQL test database, not an in-memory substitute, so that constraints, relationships, cascading deletes and transactions behave as they will in production. Pytest fixtures create a fresh database schema for each test session and roll back each test's changes, so tests stay independent and repeatable.
- **API tests** use FastAPI's TestClient to send real HTTP requests to the endpoints. They check status codes, response shapes, authentication and authorization (for example, an unauthenticated user cannot create a project, and one user cannot edit another user's update), and error handling for invalid input. These tests cover the main MVP flows: registration and login, creating and managing projects, posting updates and discussions, uploading resources, following and saving projects, search, and completing a project.

Shared fixtures supply reusable test data such as users, projects with update histories, and discussion threads. This keeps tests short and keeps test data consistent across the suite.

## Frontend Testing

Frontend tests use Vitest with React Testing Library. These test components the way a user interacts with them, such as filling in the new-update form, submitting a comment, or following a project, rather than testing internal implementation details. Unit tests go in `frontend/tests/` and end in `.test.ts`.

The TypeScript compiler is also part of testing: the production build runs `tsc -b` before `vite build`, so a type error fails the build in CI before it can reach runtime. The frontend's API types are generated from the backend's OpenAPI schema, so a renamed route, wrong method, missing parameter or invalid body also shows up as a TypeScript error.

## End-to-End Testing (Playwright)

End-to-end (E2E) tests open the app in a real browser and click through it the way a user would. They catch problems that unit and API tests miss, such as a broken route, a form wired to the wrong endpoint, or a frontend and backend that no longer agree.

### Tool choice

We use **[Playwright](https://playwright.dev/)**. The options were compared in [Discussion #196 – End to end testing tools](https://github.com/WAYWO-capstone/WAYWO/discussions/196) and decided by poll in [Discussion #255 – Choosing Our E2E tool](https://github.com/WAYWO-capstone/WAYWO/discussions/255).

| Option | Why we did or didn't pick it |
|---|---|
| **Playwright** (chosen) | Supports TypeScript, which matches our frontend stack. Runs Chromium, Firefox and WebKit (Safari) with one API. Waits for elements automatically, which reduces flaky tests. Several team members already used it in internships. |
| Cypress | Supports TypeScript and saves page snapshots for debugging, but the team had more experience with Playwright. |
| Selenium | Widely used, but often needs explicit waits to avoid flaky tests. |
| Maestro | Used in the mini-capstone, but it is built for mobile apps, hard to set up, and was unreliable for us. |

All E2E work is tracked in [#210 – E2E testing](https://github.com/WAYWO-capstone/WAYWO/issues/210).

### Current setup

The initial setup was completed during Release 1 ([#216](https://github.com/WAYWO-capstone/WAYWO/issues/216), PR [#266](https://github.com/WAYWO-capstone/WAYWO/pull/266)):

- Configuration in `frontend/playwright.config.ts`. Playwright starts the Vite dev server itself, so there is no need to run `bun dev` first.
- Chromium, Firefox and WebKit projects are configured. Local runs use Chromium by default (`bun run test:e2e`). `bun run test:e2e:all` runs all three browsers.
- In CI, tests retry up to 2 times, `test.only` fails the run, and traces, screenshots and videos are kept for failed tests.
- Starter specs: `login.spec.ts`, `smoke.spec.ts` and `update-reference-navigation.spec.ts`.
- Setup instructions and commands are in [`frontend/e2e/README.md`](https://github.com/WAYWO-capstone/WAYWO/tree/main/frontend/e2e).

### Conventions

- **Folders:** `frontend/e2e/<area>/<scenario>.spec.ts`. Areas: `auth`, `projects`, `updates`, `resources`, `profiles`, `discovery`, `social`, `saved`, `moderation`.
- **Tags in test titles:** `@smoke` (fast and safe to run against production), `@permission`, and `@regression` (the default for everything else). CI selects tests with `--grep`.
- **Traceability to user stories:** each test names the stories it covers in an annotation, for example `test.info().annotations.push({ type: 'story', description: 'US-15' })`. This makes story coverage visible in the report.
- **Selectors:** `getByRole` and `getByLabel` first. Use `data-testid` only when an element has no accessible name.
- **Test data:** users and projects are created through the API in fixtures, not through the UI. Each test creates its own data, so tests can run in parallel.
- **Sessions:** log in once per role (maker, other maker, guest) and reuse the session with `storageState`.
- **Definition of done for a test:** it passes in CI 3 times in a row, has no `waitForTimeout`, and is reviewed in a PR.

### When E2E tests run

| Stage | Trigger | What runs | Browsers |
|---|---|---|---|
| PR check | Every PR and push to `main` | All tests except `@smoke`-only tests | Chromium |
| Smoke | After each deploy and nightly | `@smoke` tests against the live site | Chromium |
| Regression | Before a release and weekly | Everything | Chromium, Firefox, WebKit and a mobile viewport |

### Roadmap (Release 2)

| Work | Issue |
|---|---|
| Read the base URL from an environment variable | [#303](https://github.com/WAYWO-capstone/WAYWO/issues/303) |
| Start the backend during E2E runs | [#304](https://github.com/WAYWO-capstone/WAYWO/issues/304) |
| Add a test database reset and seed | [#305](https://github.com/WAYWO-capstone/WAYWO/issues/305) |
| Write fixtures for users and projects | [#306](https://github.com/WAYWO-capstone/WAYWO/issues/306) |
| Log in once per role and reuse the session | [#307](https://github.com/WAYWO-capstone/WAYWO/issues/307) |
| Add the E2E job to CI | [#308](https://github.com/WAYWO-capstone/WAYWO/issues/308) |
| Require the E2E check and add the README badge | [#309](https://github.com/WAYWO-capstone/WAYWO/issues/309) |
| Test sign up, log in and log out | [#310](https://github.com/WAYWO-capstone/WAYWO/issues/310) |
| Test create, draft, autosave and publish a project | [#311](https://github.com/WAYWO-capstone/WAYWO/issues/311) |
| Test adding a progress update and reading the history | [#312](https://github.com/WAYWO-capstone/WAYWO/issues/312) |
| Test editing and deleting an update | [#313](https://github.com/WAYWO-capstone/WAYWO/issues/313) |

## Testing the Documentation Generation

Generating documentation from a project's history is WAYWO's core technical goal, so it gets its own testing approach. Its output is not a simple pass/fail result, so it is tested in two ways:

**1. Automated correctness tests** (Pytest tests that check properties that must always hold)

- Every generated section links back to at least one real update, discussion or resource in the original project. This gives traceability.
- None of the links point to content from another project or to content that doesn't exist.
- Edge cases are handled cleanly, for example a project with a single update.

**2. Evaluation against a reference dataset** (comparison against a small set of hand-written "expected" documentation for sample projects)

A script scores the generated documentation on how well it matches the reference documentation:

- **Coverage:** how much of the expected information is present.
- **Accuracy:** how much of the extracted information is correct and relevant.
- **Traceability:** the percentage of generated items correctly linked to their source content.

These scores are recorded over time, so the team can tell whether a change to the model or pipeline actually improves results or makes them worse.

## Usability Testing

Automated tests show that the app works. They can't show whether users can find their way around it or whether the generated documentation is useful to them. For that, we test with real users.

### Tool choice

Design usability tests run on **[Maze](https://maze.co/)** using clickable Figma prototypes. Options were compared in [Discussion #189 – Usability Testing Tool](https://github.com/WAYWO-capstone/WAYWO/discussions/189) and decided by poll in [Discussion #203 – Choosing Our Usability Testing Tool](https://github.com/WAYWO-capstone/WAYWO/discussions/203).

| Option | Why we did or didn't pick it |
|---|---|
| **Maze** (chosen) | Tests Figma prototypes directly. The free plan allows one active study with up to 30 responses, which fits our 10 to 20 testers in one study, so results and heatmaps aren't split across accounts. Quick to set up. |
| Lyssna | Familiar from the mini-capstone, but the free plan's response limit would have split our test across accounts. |
| Userbrain | The free trial covers only 5 sessions, and tests are unmoderated. |
| Microsoft Clarity + Google Forms, Hotjar | Need a tracking script in the app's code, so they don't suit testing a Figma design. Hotjar's free plan records only 5% of sessions. |

The work is tracked in [#187 – Usability Testing on design](https://github.com/WAYWO-capstone/WAYWO/issues/187) (sub-issues: make the design clickable [#212](https://github.com/WAYWO-capstone/WAYWO/issues/212), create the Maze test [#213](https://github.com/WAYWO-capstone/WAYWO/issues/213), share and analyze results [#214](https://github.com/WAYWO-capstone/WAYWO/issues/214), user consent [#215](https://github.com/WAYWO-capstone/WAYWO/issues/215)). Every participant agrees to a consent form before starting; see [[User consent and end‐user license agreement]].

### Process

1. Turn the Figma designs into a clickable prototype.
2. Build the Maze study: prototype tasks for the main flows plus survey questions. Questions raised by the stakeholder go in too (for example, relative vs. exact dates for updates, from the Nov 4 stakeholder meeting).
3. Recruit 10 to 20 participants who match our [[Personas]].
4. Analyze the results. Since a click-only prototype makes almost every task completable, we compare tasks by **misclick rate** and time, not just success rate.
5. Turn findings into GitHub issues using the improvement issue template, link them to the affected user story, and record everything on [[Usability Testing]].
6. Update the design and test again in the next round.

### Round one (Nov 14) – summary

Full results, task-by-task analysis and limits of the data are on the **[[Usability Testing]]** results page.

- 26 people consented and 18 to 20 completed each block of 10 prototype tasks, 3 multiple-choice questions, 1 rating scale and 2 open questions.
- 9 of 10 tasks had a 100% success rate. "Update your email" had 94.4% because one person dropped off.
- Five tasks had misclick rates above 50%: viewing your projects, updating your email, registration, updating your bio and viewing your public profile. The problem is finding where to click, not finishing the task.
- Ease of finding where to update a project: 4.3 / 5 on average.

Resulting action items:

| Change | Issue | Story |
|---|---|---|
| Make timestamps relative instead of absolute in the update history | [#178](https://github.com/WAYWO-capstone/WAYWO/issues/178) | US 20 |
| Label draft visibility on the Drafts tab and the publish step | [#321](https://github.com/WAYWO-capstone/WAYWO/issues/321) | US 13 |
| Make an update's title and text open edit mode, and show a visible edit icon to the owner | [#322](https://github.com/WAYWO-capstone/WAYWO/issues/322) | US 17 |
| Make profile fields open edit mode on click | [#323](https://github.com/WAYWO-capstone/WAYWO/issues/323) | US 3 |
| Rework the avatar menu | [#325](https://github.com/WAYWO-capstone/WAYWO/issues/325) | US 3 |

### Next rounds

- Re-test the changed flows to confirm the misclick rates go down.
- Near the end of development, run feedback sessions on the working app. Participants document a project on the platform or review generated documentation for an existing project. They then rate how understandable and useful it is, and whether it would help them reproduce the project.

## Continuous Integration Strategy

GitHub Actions automatically checks every change to the codebase before it can be merged. The pipeline is defined in [`.github/workflows/ci-tests.yml`](https://github.com/WAYWO-capstone/WAYWO/blob/main/.github/workflows/ci-tests.yml).

### Triggers

- **On every pull request:** the full lint, type-check and test pipeline runs.
- **On every push to `main`:** the same pipeline runs again, confirming the merged result still works.
- **Manually** (`workflow_dispatch`): the pipeline can be re-run from the Actions tab.
- **Manually or on a longer schedule (planned):** the documentation-generation evaluation. It is slower than the regular tests and reports scores rather than a strict pass/fail, so it doesn't block normal development.
- **After deploys, nightly and weekly (planned):** the Playwright smoke and regression stages described in [When E2E tests run](#when-e2e-tests-run).

### Pipeline Jobs

**Backend – Pylint and Pytest**

- Install Python 3.12 and the project dependencies, with pip caching to keep runs fast.
- Start a PostgreSQL 18 service container.
- Apply database migrations with `alembic upgrade head`, so a broken migration fails the build.
- Lint with Pylint.
- Run the Pytest suite.

**Frontend – TypeScript, Tests and Build**

- Install Bun and dependencies.
- Run the Vitest test suite.
- Build the production bundle (`tsc -b && vite build`), so a type error or a broken build fails the check.
- Lint with oxlint.

**API Types – OpenAPI Schema in Sync**

- Export the backend's OpenAPI schema and regenerate the frontend API types.
- Fail if `frontend/openapi.json` or `frontend/src/api/schema.gen.ts` differ from what is committed, with a message explaining how to fix it (`bun run api:sync`).

**E2E – Playwright (planned, [#308](https://github.com/WAYWO-capstone/WAYWO/issues/308))**

- Start the backend and a seeded test database, then run the Playwright PR-check tests on Chromium.
- Upload the HTML report, traces, screenshots and videos as artifacts when a test fails.
- Once stable, this becomes a required check ([#309](https://github.com/WAYWO-capstone/WAYWO/issues/309)).

## Reviews

### Review Requirements

Every pull request must be reviewed and approved before it gets merged into the main branch. The requirements are:

- Each pull request requires at least one approval from another team member, ideally two.
- Reviewers should aim to review within 48 hours to avoid blocking development.
- All requested changes and unresolved review comments must be resolved before the pull request is merged.
- If a new commit is pushed after the pull request has been approved, the approval is considered outdated and the pull request must be reviewed again before merging.
- Large features should be split into smaller pull requests when possible, so they stay focused and clear.
- Work in progress can be opened as a draft pull request to get early feedback, then marked "Ready for review" once complete.
- A pull request template asks the author for:
  - Summary of the change
  - Linked GitHub issue
  - How the change was tested
  - Risk assessment
  - Screenshots for UI changes

### What Reviewers Check

Reviewers must check the following areas before approving a pull request:

- **Correctness:** the code does what the feature requires, and important edge cases are handled.
- **Tests:** tests are added or updated when needed (unit, API or E2E, depending on the change), and all existing tests still pass.
- **Security:** user input is validated, and authentication and authorization rules are respected. A user should not be able to access or modify resources they don't have access to.
- **Database changes:** any change to models includes the required migrations, and changes to relationships and constraints don't harm existing data.
- **Readability and consistency:** the code is clear, maintainable and consistent with the project's naming conventions and structure, without duplicated logic or unnecessary complexity.

## Merging

Once a pull request has been approved, all review comments have been resolved and all GitHub Actions checks have passed, it can be merged into the main branch. Pull requests use squash-merge, which combines all the commits from a feature branch into a single commit on `main`. This keeps the Git history easier to read. Afterwards, the feature branch should be deleted so old branches don't pile up in the repo.

Direct pushes to `main` should be avoided. Changes should normally enter the main branch through an approved pull request.
