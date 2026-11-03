**Security**

This page lists the security rules WAYWO follows, how each one is met today, and what is still missing or could be improved. 

## 1. No credentials committed

**What has been done**
- All secrets (database URL, JWT signing key, Cloudflare R2 keys) are read from environment variables. Locally they live in `backend/.env`, which is listed in `.gitignore` and never committed.
- The CI workflow (`.github/workflows/ci-tests.yml`) uses throwaway values like `ci-only-jwt-secret` and `ci-test-secret-key`. They only work for the CI database, so they give no access to anything real.
- Test files use fake passwords such as `password123` for test users only.

**Planned improvements**
- Turn on GitHub secret scanning with push protection so a push that contains a key is blocked before it reaches GitHub.

---

## 2. Authentication enforced server-side 

**What has been done**
- Users sign in with `POST /auth/login` and receive a short-lived **access token** (30 minutes) and a **refresh token** (30 days). Both are signed JWTs (HS256).
- Every protected endpoint depends on `get_current_user` (`backend/app/accounts/users/dependencies.py`), which:
  - requires an `Authorization: Bearer <token>` header,
  - checks the signature and expiry,
  - checks the token type, so a refresh token cannot be used as an access token, and the other way round,
  - checks that the user in the token still exists.
  
  Any failure returns `401 Unauthorized`.
- Public pages (a published project, a public profile) use an optional login. 
- Changing email or password requires current password.

**Planned improvements**
- No limit on login attempts. 
- Tokens are stored in `localStorage`/`sessionStorage`. *Plan:* moving the refresh token to an `HttpOnly`, `Secure`, `SameSite` cookie, and add a Content-Security-Policy header in production.

---

## 3. Authorization checked server-side 

**What has been done**
- **Projects** (`backend/app/projects/project/service.py`): edit, autosave, save draft, publish, unpublish, status change and delete all load the project and check that `project.author_id` matches the signed-in user before changing anything. Otherwise they raise `ProjectNotOwnedError` (HTTP 403).
- **Private projects** (drafts and unpublished projects) can only be viewed by their owner. Everyone else gets `404 Not Found`, so the project's existence is not revealed.
- **Updates** (`backend/app/projects/updates/service.py`):
  - Only the project owner can post an update.
  - Only the update's author can edit or delete it, and the update must belong to the project in the URL. This stops users from reaching another project's update through a mismatched URL.
  - Private updates are only listed for their author.
  - Updates on a private project are always created as private.
- **User accounts:** every `/users/me` endpoint acts only on the signed-in user, taken from the token. There is no endpoint that takes another user's ID for writing.
- **Public profiles** only return public fields. Email is only returned by `/users/me`.
- **Profile pictures** are stored under a key built from the user's own ID (`profile-pictures/<user_id>.<ext>`), so one user cannot overwrite another user's picture.
- Tests cover ownership checks for projects and updates (`backend/tests/projects/...`).

**Planned improvements**
- Moderation will need **admin/moderator roles**, which do not exist yet. Roles will be checked server-side.

---

## 4. Safe database operations 

**What has been done**
- All database access goes through **SQLAlchemy ORM / Core**.
- No SQL is built with string formatting. The only raw SQL is the fixed `SELECT 1` health check in `backend/app/main.py`.
- Schema changes are done with Alembic migrations.
- Request bodies are validated with Pydantic before they reach the database, including length limits (username 3–50, email ≤ 255, bio ≤ 500, password 8–128).

---

## 5. No user input in dangerous operations 

**What has been done**
- **Profile picture uploads** (`backend/app/media/service.py`, `backend/app/accounts/users/router.py`):
  - only `image/jpeg`, `image/png` and `image/webp` are accepted,
  - the file is opened with Pillow to confirm it really is that image type (a renamed file is rejected),
  - tiny files that expand into huge images are rejected,
  - files are limited to 5 MB, and the server stops reading after that size,
  - the storage file name is built by the server, never taken from the uploaded file name.
- Usernames cannot contain `/` and cannot be `me`, so they cannot clash with routes like `/users/me`.

---

## 6. Password hashing 

**What has been done**
- Passwords are hashed with **Argon2**, through `pwdlib`'s `PasswordHash.recommended()` (`backend/app/accounts/auth/security.py`). Every hash gets its own random salt.
- Plain-text passwords are never stored or logged. Password fields in request models are marked `repr=False`.
- Passwords are kept in a separate `credentials` table, not on the user record.
- Login returns the same error ("Invalid login credentials") whether the account doesn't exist or the password is wrong, so attackers cannot tell which accounts exist.
- Passwords must be 8–128 characters.

---

## 7. Sensitive configuration not hardcoded 

**What has been done**
- `backend/app/core/config.py` loads every setting with `pydantic-settings`, from environment variables or `.env`. The settings have no defaults, so the app refuses to start if a secret is missing instead of quietly using a weak value.
- The JWT key, database password and R2 keys only exist in each environment's settings (local `.env`, CI variables, the hosting provider's secret store in production).
- The frontend contains no secrets. It only knows the API's address.

---

## 8. Project-specific security requirements 

These come from user stories, acceptance criteria and external services.

TBD

---

## 9. Repository and CI safeguards 

**What has been done**
- **CI** (`.github/workflows/ci-tests.yml`) runs on every pull request:
  - Backend: Pylint and Pytest against a real PostgreSQL database. The tests include authentication and ownership tests.
  - Frontend: Vitest, TypeScript build and oxlint.
  - API types: checks that the frontend's generated API types match the backend, so request and response shapes cannot drift apart.
- The workflow only has read access to the repository (`permissions: contents: read`).
- A `main-protection` ruleset exists. It requires pull requests with 2 approvals and resolved review threads, and blocks force-pushes and deleting the branch.

**Missing / improvements**
- The `main-protection` ruleset does not target any branch. 
- CI is not required to merge.
- No code scanning.
- Secret scanning push protection.

---

## 10. Node.js Security Vulnerabilities (October 2026) and Dependency Updates

Following the Node.js security vulnerabilities disclosed in October 2026, we plan to regularly review and update the Node.js version used in WAYWO to ensure we are using patched versions that address known security vulnerabilities. This will help us reduce the risk of security issues caused by outdated dependencies.