# Workflow: Testing and Quality

Build a test strategy around risk and behavior, not arbitrary coverage percentages.

## 1. Identify critical behavior

List acceptance criteria, user journeys, trust boundaries, data invariants, and likely failure modes.

## 2. Select test levels

- **Unit:** isolated business rules, parsing, validation, calculations.
- **Integration:** database, filesystem, queues, and external boundaries using controlled test doubles or test services.
- **End-to-end:** critical user journeys across the real application layers.
- **Contract:** compatibility between API producers and consumers.
- **Security:** authorization boundaries, input handling, session behavior, and abuse cases.

## 3. Make tests reliable

- Keep tests deterministic and isolated.
- Use synthetic data and controlled clocks where needed.
- Avoid depending on production services or shared mutable state.
- Clean up test resources.
- Test observable behavior rather than private implementation details.

## 4. Cover failure paths

Include invalid input, missing permissions, empty results, timeouts, retries, duplicate submissions, partial failures, and boundary values where relevant.

## 5. Run checks in useful order

Start with focused tests for changed behavior, then run lint/format/type checks and broader suites. Run the production build when appropriate.

## 6. Report accurately

For every check, report the command, outcome, and any environment limitation. Distinguish:
- Passed
- Failed
- Not run
- Blocked by environment

A passing test suite is evidence, not proof of zero defects. Do not invent coverage numbers or test output.
