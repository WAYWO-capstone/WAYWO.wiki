**Testing strategy**

Testing on WAYWO covers three areas: the backend API, the frontend interface, and the documentation-generation pipeline. Each is tested differently. Tests are written alongside features rather than after them, and a feature is not “done” until its tests are merged with it.

**Backend Testing**

Pytest runs all backend tests. We use three levels:

- Unit tests check individual functions and services on their own. Examples are permission checks (only a project’s owner can post updates or mark it complete), validating project state changes (active to completed), and the helpers that parse and organize project content before documentation is generated. Unit tests mock external dependencies so they run quickly.
- Integration tests check how the backend works with PostgreSQL through SLQAlchemy. They run against a real PostgreSQL test database, not an in-memory substitute, so that constraints, relationships, cascading deletes and transactions behave as they will in production. Pytest fixtures create a fresh database schema for each test session and roll back each test’s changes, so tests stay independent and repeatable.
- API tests use FastAPI’s TestClient to send real HTTP requests to the endpoints. They check status codes, response shapes, authentication and authorization (for example, an unauthenticated user cannot create a project, and one user cannot eeit another user’s update), and error handling for invalid input. Tests tests cover the main MVP flows: registration and login, creating and managing projects, posting updates and discussions, uploading resources, following and saving projects, search, and completing a project.

Shared fixtures supply reusable tests data such as users, projects with update histories, and discussion threads. This keeps tests short and keeps test data consistent across the suite.

**Frontend Testing**

Frontend tests use Vitest with React testing library. These test components the way a user interacts with them, such as filling in the new-update form, submitting a comment, or following a project, rather than testing internal implementation details. The TypeScript compiler is also part of testing: type checking (tsc --noEmit) runs on every change and catches type errors before runtime. 

If time allows, a small set of end-to-end tests using Playwright will run the critical user path in a real browser: sign up, create a project, post updates, mark it complete, and view the generated documentation. 

**Testing the Documentation Generation**

Generating documentation from a project’s history is the core technical goal WAYWO, so it gets its own testing approach. Its output is not a simple pass/fail result, so it is tested in two ways:

**1. Automated correctness tests (Pytest tests that check properties that must always hold).**

- Every generated section links back to at least one real update, discussion or resource in the original project. Gives traceability.
- None of the links point to content from another project or that doesn’t exist.
- Edge cases are handled cleanly: ex. a project with a single update.

**2. Evaluation against a reference dataset (Comparison against a small set of hand-written “expected” documentation for sample projects).**

- A script scores the generated documentation based on how well it matches with the given reference documentation.
- Look at coverage, which is how much of the expected information was present.
- Look at accuracy, which is how much of the extracted information is correct and relevant.
- Look at traceability, which is the percentage of generated items correctly linked to their source content.

These scores are recorded over time, so the team can tell whether a change to the model or pipeline actually improves results or makes them worse. 

**User and Stakeholder Testing**

The documentation must be useful to makers, which automated tests can’t measure, therefore, we will run feedback sessions with a small group of users near the end of development. Participants could document a project on the platform or review generated documentation for an existing project and then rate how understandable and useful it is, and whether it would help them reproduce the project. 

**Continuous Integration Strategy**

GitHub Actions automatically checks every change to the codebase before it can be merged. 

**Triggers**

- **On every pull request to main:** the full lint, type-check and test pipeline runs.
- **On every push to main:** the same pipeline runs again, confirming the merged result is still in working order.
- **Manually or on a longer schedule:** the documentation-generation evaluation runs. It is slower than the regular tests and reports scores rather than a strict pass/fail, so it doesn’t block normal development.

Path filters skip unrelated work. A change that only touches the frontend doesn’t run the backend job, and vice versa.

**Pipeline Jobs**

**Backend job**

1. Install Python and the project dependencies, with dependency caching to keep runs fast. 
2. Lint and check formatting with ruff. 
3. Start a PostgreSQL service container. 
4. Apply database migrations, so a broken migration fails the build.
5. Run the Pytest suite with coverage reporting.

**Frontend job**

1. Install Node and dependencies, with caching.
2. Lint with ESLint. 
3. Type-check with tsc --noEmit.
4. Run the Vitest test suite. 
5. Build the production bundle, so a broken build fails the check. 

**Reviews**

**Review Requirements**

Every pull request must be reviewed and approved before it gets merged into the main branch. The requirements include:

1. Each pull request requires at least one approval from another team member. Ideally, two approvals.
2. Reviewers should aim to provide a review within 48H to avoid development blocks.
3. All requested changes and unresolved review comments must be resolved before the pull request is merged.
4. If a new commit is pushed after the pull request has been approved, the approval is considered outdated and the pull request must be reviewed again before merging.
5. A CODEOWNERS files will be used where appropriate to automatically request reviews from the team members who are familiar with the specific parts of the code.
6. Large features should be split into smaller pull requests when possible, so they remain focused and clear.
7. Work in progress can be opened as draft pull requests to get early feedback. Marked “Ready for review” once complete.
8. A pull request template asks the author to fill in the following information:
   1. Summary of change
   2. Linked GitHub issue
   3. How the change was tested
   4. Risk assessment
   5. Screenshots for UI changes

**What Reviewers Check**

Reviewers must check the following areas before approving a pull request:

1. Correctness: The reviewer should check whether important edge cases are handled properly. The code should do what the feature requires.
2. Tests: The reviewer should check that tests are added or updated when needed and that all existing tests continue to pass.
3. Security: The reviewer should check that user input is validated, authentication and authorization rules are respected as well. That is, a user should not be able to access or modify resources they should not have access to. 
4. Database changes: The reviewer should check that any changes to models include the required migrations. They should check the relationships and the constraints changes could negatively affect the data.
5. Readability and consistency: The reviewer should ensure the code is clear, maintainable and consistent with the project’s existing naming conventions and structure. They should also check for code duplication logic or unnecessary complexity.

**Merging**

Once a pull request has been approved, all review comments have been resolved and all the GitHub Actions checks have passed, it can be merged into the main branch. Pull requests will use Squash-Merge, which combines all the commits from a feature branch into a single commit on the main branch. This will keep the Git History easier to read. Afterwards, the feature branch should be deleted to avoid an accumulation of old branches in the repo. 

As for direct pushes to main, they should be avoided. Changes should normally enter the main branch through an approved pull request.