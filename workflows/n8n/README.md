# n8n Workflows

Place sanitized workflow exports here.

Before committing an export:
1. Remove credential IDs and credential names if they identify personal accounts.
2. Remove email addresses, tokens, webhook IDs, account/channel IDs, and hardcoded video IDs unless intended as public configuration.
3. Replace host-specific paths with workspace-relative paths or configurable values.
4. Remove pinned execution data and sample payloads containing private data.
5. Check that OAuth is selected through credential references rather than literal bearer headers.
6. Validate JSON and import into a test workflow before use.

Workflow export filenames should include a semantic version and date. Never commit n8n's encrypted credential store.
