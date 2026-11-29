# Security and Data Handling

## Never commit
- API keys, authorization headers, OAuth access/refresh tokens.
- n8n credential exports, encryption keys, session cookies, webhook secrets.
- personal email addresses, private account IDs, approval links containing tokens.
- raw payloads with private data or environment dumps.
- generated master WAVs, MP4s, thumbnails, or licensed source media.
- unredacted machine paths, private network details, or local configuration.

## Required controls
1. Store credentials in n8n encrypted credential storage or a secrets manager.
2. Keep renderer on a trusted private Docker network.
3. Restrict filesystem access to the intended workspace.
4. Retain and protect the n8n encryption key.
5. Use short-lived, execution-bound approval signals.
6. Apply least-privilege OAuth scopes.
7. Sanitize exports and logs before Git commits.
8. Keep `.env`, local manifests, credentials, and media out of version control.

## Public repository checklist
- Search files for token/key patterns, bearer strings, email addresses, private IDs, and absolute paths.
- Inspect every n8n credential object and remove credential IDs/names where unnecessary.
- Verify no binary media, private research exports, or third-party copyrighted material.
- Re-check repository visibility before each push.
