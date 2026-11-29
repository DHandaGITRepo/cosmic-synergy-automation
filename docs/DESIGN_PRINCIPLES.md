# Design Principles

1. **Research-led, not derivative.** Use macro patterns to understand broad format demand, duration, pacing, and mood. Never copy competitor melodies, arrangements, samples, signature sound design, artwork, metadata expression, or identity.
2. **Human approval is the publication control.** Automation prepares a private review artifact. Public release requires an explicit affirmative human action.
3. **One master workflow.** Keep the release lifecycle in one understandable n8n master workflow; use subflows only when reuse or complexity justifies them.
4. **Strong stage contracts.** Research returns ranked candidates and limitations; planning returns a manifest; generation returns files and job IDs; assembly/rendering return verified media metadata; upload returns a video ID; approval returns an unambiguous decision.
5. **Idempotency and reuse.** A release code uniquely identifies a release. Detect existing validated outputs to avoid duplicate generation, renders, or uploads.
6. **Least privilege.** Store credentials in n8n or a secrets manager. Never commit tokens, keys, personal data, credential exports, or unredacted logs.
7. **Cost discipline.** Research before generation, reuse validated assets, bound retries, and monitor provider/API quotas.
8. **Originality and rights.** Preserve prompts, timestamps, applicable provider terms, third-party licenses, and human review evidence.
9. **Observability.** Record release code, execution ID, stage, timing, retry count, outcome, artifact metadata, API job/video IDs, approval, and publication result without secrets.
10. **Fail closed.** Missing validation, rights review, processing success, or approval must halt publication. Failed/rejected/expired approval leaves the video private.
