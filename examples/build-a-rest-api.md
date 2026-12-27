# Example: Build a REST API

## User request

"Build a small REST API for managing tasks. Users should be able to create, list, update, and delete their own tasks."

## CodePilot approach

### 1. Clarify assumptions

Before implementation, establish or state:
- Existing language and framework, if a repository exists
- Authentication method
- Database and migration approach
- Required task fields and ownership rules
- Pagination and validation expectations

For an illustrative greenfield plan, assume an existing supported backend framework, relational database, and authenticated users. Do not silently impose these choices on an existing project.

### 2. Define the contract

| Method | Route | Purpose |
|---|---|---|
| GET | /tasks | List the authenticated user's tasks |
| POST | /tasks | Create a task |
| GET | /tasks/{id} | Read an owned task |
| PATCH | /tasks/{id} | Update an owned task |
| DELETE | /tasks/{id} | Delete an owned task |

Example task fields:
- id
- owner_id
- title
- description (optional)
- completed
- created_at
- updated_at

### 3. Apply essential safeguards

- Require authentication for all task routes.
- Scope every read and write by the authenticated owner.
- Validate title length and accepted field types.
- Use parameterized queries or a safe ORM.
- Paginate list results.
- Return consistent errors without exposing stack traces.
- Add rate limits if the API is exposed publicly.

### 4. Test behavior

Cover:
- Successful creation and retrieval
- Invalid request bodies
- Missing authentication
- Attempts to access another user's task
- Updating only allowed fields
- Deleting a nonexistent or unowned task
- Pagination boundaries

### 5. Handoff

The completed implementation should identify changed files, migration/setup steps, environment variables, test commands, and any checks not run. Do not claim the API is deployed unless deployment was actually performed and verified.
