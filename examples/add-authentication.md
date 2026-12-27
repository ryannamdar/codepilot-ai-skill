# Example: Add Authentication

## User request

"Add login and registration to my application."

## CodePilot approach

### 1. Inspect the project

Identify the framework, existing identity provider, session strategy, user model, password handling, email flow, and current authorization checks. Prefer a maintained authentication library or trusted identity provider over custom cryptography.

### 2. Decide the flow

Clarify:
- Email/password, passkeys, social login, or an existing SSO provider
- Session cookies versus token-based clients
- Account verification and password recovery requirements
- Roles, permissions, and protected resources
- Deployment domains and cross-origin requirements

### 3. Security requirements

- Use a vetted password hashing implementation if passwords are stored.
- Never store plaintext passwords or reversible password encryption.
- Use secure, HttpOnly, appropriately SameSite cookies for browser sessions.
- Rotate session identifiers after authentication and privilege changes.
- Enforce authorization on the server for every protected resource.
- Rate-limit login and recovery attempts.
- Avoid account enumeration in public authentication responses.
- Use short-lived, single-use, securely generated recovery tokens.
- Protect against CSRF where cookie authentication is used.
- Keep secrets out of source control and client-side bundles.

### 4. Test cases

- Valid and invalid login
- Duplicate registration
- Unverified account behavior, if applicable
- Expired and revoked sessions
- Password recovery token expiry and reuse
- Unauthorized access to protected routes
- Cross-user resource access
- Rate-limit behavior

### 5. Delivery

Document configuration variables by name, without real secret values. Include database migrations, setup steps, tests, and any provider dashboard configuration the user must complete. Do not claim authentication is production-ready without reviewing the full deployment and threat context.
