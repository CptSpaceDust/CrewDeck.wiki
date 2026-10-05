# Contributing

## Reporting issues

Use GitHub Issues for reproducible bugs and focused enhancement requests. Search existing issues before opening a duplicate.

Security concerns follow the repository's Security Policy and must be reported privately.

## Development checks

Before proposing a change:

1. Install dependencies from the committed lockfile.
2. Run the automated test suite.
3. Build the production renderer.
4. Run the dependency security audit.
5. Verify affected desktop behavior, especially tray, notifications, updater, calls, screen sharing, deep links, and app lock.

## Change quality

- Preserve the Space Glass design system and accessibility settings.
- Keep website and desktop community behavior compatible.
- Do not expose service-role keys, access tokens, private messages, or personal data.
- Use in-app dialogs instead of native browser prompts.
- Add or update tests for behavior changes.
- Keep release notes human-readable under Added, Changed, and Removed.

The default branch blocks deletion and force pushes. Dependency and GitHub Actions updates are monitored through Dependabot.
