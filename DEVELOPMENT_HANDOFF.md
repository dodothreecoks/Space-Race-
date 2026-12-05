# Development handoff

Updated 2026-12-05. The repository, current tests and deployment results take precedence over this record.

## Maintenance procedure
- Before changing code, review this document, recent commits, source, tests and deployment workflows.
- Preserve unrelated features, save compatibility and account security. Implement in source; test, then use the configured deployment workflow. Report source and production status separately.
- Update this record or a linked changelog with each release: version, changes, commit, tests, deployment result, blockers and next work.
- Never place credentials, tokens, passwords or private account data in source control. Verify integration access independently.

## Current state
Space Race (older archives use Starbound Explorer). Latest observed 8041ae18cfc7d75c560db869dd690d60d3cb6d2a v0.20 adds multitouch power activation and live backup picker; v0.19 coin revives and unique power-up slots; v0.18 longer missions. Preserve 6 planets x 12 levels, increasing difficulty, bosses, portal checkpoints, independent movement/jump/power controls, three nonstacking power-up slots, same-location coin revival, and backup characters. Exclude removed Aegis Orb, Nova Charge and Gravity Coil. Verify build and deployed version through existing workflow. Production status not verified.
