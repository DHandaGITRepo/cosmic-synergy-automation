# Operations Runbook

## Local startup
1. Start Docker Desktop and confirm the daemon is healthy.
2. Confirm n8n and renderer containers are running on the intended private network.
3. Check the renderer health endpoint from the host and from n8n's network.
4. Confirm shared workspace mounts and free disk capacity.
5. Confirm credentials are configured inside n8n without exporting them.

## Before a release
- Confirm release code is unique.
- Validate audio inputs or generation mode.
- Verify renderer health and target duration.
- Check metadata, thumbnail, rights evidence, and disk space.
- Confirm Google OAuth and generation provider credentials are present in n8n.
- Ensure upload is configured as private.

## After private upload
- Capture the video ID from the current run.
- Confirm processing status is successful.
- Review audio/video playback and metadata in YouTube Studio.
- Approve or reject using the configured approval step.
- Verify resulting visibility after the decision.

## Failure handling
- Generation failure: do not assemble; retain job IDs and provider response codes.
- Assembly/render failure: preserve diagnostic logs, do not upload.
- Upload failure: inspect resumable session and avoid creating duplicate uploads blindly.
- Processing failure: do not send approval.
- Approval rejection/timeout: retain private visibility.
- Publish failure: report and retry only the visibility update for the same video ID after inspection.

## Recovery
Use the release manifest and n8n execution history to identify completed stages. Reuse validated artifacts. Never rerun the entire pipeline without checking for existing upload IDs and output files.
