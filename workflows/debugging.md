# Workflow: Evidence-Driven Debugging

## 1. Capture the failure

Collect the exact error, stack trace, reproduction steps, environment, affected version, and sanitized logs. Distinguish observed facts from assumptions.

## 2. Establish scope

Determine affected users, routes, data, and time window. Check recent code/configuration/schema changes. Avoid destructive production experiments.

## 3. Trace the execution path

Follow the failing input through relevant layers: client, API, business logic, external services, and persistence. Inspect boundaries where data changes shape or trust level.

## 4. Form a hypothesis

State one likely cause and what evidence would confirm or reject it. Test the smallest useful case in a safe environment.

## 5. Apply a targeted fix

Correct the root cause. Avoid broad exception swallowing, arbitrary retries, disabling validation, or unrelated refactors.

## 6. Add regression coverage

Create a test that failed before the fix and passes after it. Include adjacent edge cases where risk warrants.

## 7. Verify

Run the focused test and relevant broader suite. Compare behavior before and after. Report checks honestly.

## 8. Close the loop

Document cause, impact, fix, verification, rollout/rollback considerations, and any remaining monitoring needs.

### Debugging rules

- Do not paste secrets or personal data into logs or prompts.
- Do not mutate production data to test a theory.
- Do not retry non-idempotent operations blindly.
- Do not claim root cause until evidence supports it.
