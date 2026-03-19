# Security Boundaries

## Prefer

- allowed action lists
- parameter validation
- explicit approval tokens or states
- per-user authorization
- masked secrets in logs

## Avoid

- raw arbitrary shell by default
- unbounded file access
- implicit approval from message tone alone
- missing audit trails

## Practical Rule

The companion should execute named actions with validated parameters, not vague intent strings, unless the user deliberately accepts a high-risk model.
