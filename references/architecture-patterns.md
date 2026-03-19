# Architecture Patterns

## Simple Pattern

- Telegram or API request
- auth check
- approved task router
- local runner
- result reply

## Safer Pattern

- intake service
- approval store
- task queue
- worker
- audit log
- status surface

## Why Separate Layers

- cleaner authorization
- easier retries
- better auditability
- reduced accidental arbitrary execution
