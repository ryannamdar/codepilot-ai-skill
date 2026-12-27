# Example: Review a Pull Request

## User request

"Review these changes before I merge."

## Review priorities

1. **Correctness:** Does the change meet requirements? Are edge cases handled?
2. **Security:** Are authorization, validation, secrets, and trust boundaries correct?
3. **Data integrity:** Can concurrent requests, retries, or partial failures corrupt data?
4. **Compatibility:** Are API contracts, migrations, and existing behavior preserved?
5. **Performance:** Are there unbounded queries, expensive loops, or avoidable network calls?
6. **Accessibility and UX:** Are controls usable by keyboard and assistive technology? Are errors clear?
7. **Maintainability:** Is the implementation understandable and appropriately tested?

## Finding format

For each actionable finding, include:

- **Severity:** Critical / High / Medium / Low
- **Location:** file and line or the smallest identifiable code region
- **Problem:** what is wrong
- **Impact:** a concrete failure or risk
- **Suggested fix:** a practical correction

Prioritize confirmed defects over style preferences. Do not report speculative issues as facts.

## Review summary

Conclude with:
- Highest-priority findings
- Areas reviewed
- Missing tests or context
- Merge recommendation with rationale

If no findings are identified, say "No actionable findings identified in the reviewed scope" rather than claiming the code is bug-free or secure.
