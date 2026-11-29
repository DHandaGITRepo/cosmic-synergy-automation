# End-to-End Release Workflow

## 0. Configure
Set unique release code, series, title, target duration, musical direction, metadata, workspace, and generation mode. Verify the intended channel and credentials in the local n8n instance. Keep workflow inactive until testing is complete.

## 1. Research
Search broad genre and mood queries across discovery regions. Fetch video/channel stats in batches, deduplicate IDs, and explain scoring. Capture title, IDs, duration, publish date, views, available engagement, channel size, views/day, score, and inclusion/exclusion rationale. Do not infer revenue, CTR, retention, or audience geography from public API data.

## 2. Compose an original brief
Abstract demand signals into broad attributes: energy arc, tempo range, mood, section flow, duration, and listening context. Use a unique title and original musical vocabulary. Never copy or closely imitate source tracks.

Suggested six sections:
1. Cinematic intro
2. Progressive build
3. Hypnotic drive
4. Emotional lift
5. Euphoric peak
6. Cinematic outro

## 3. Generate or reuse
When reuse mode is enabled, validate expected WAV files and skip provider generation. When generation mode is enabled, submit distinct prompts and retain provider job IDs. Poll boundedly, save outputs atomically, and validate readability, format, duration, and sound quality.

## 4. Assemble
Validate inputs, crossfade sections, and produce the target-duration master WAV. Verify duration, codec, sample rate, bit depth, channels, clipping, and audible defects.

## 5. Render
Render visualizer with release identity and meaningful visual variation. Validate resolution, frame rate, H.264 video, AAC audio, duration, and audio/video synchronization.

## 6. Package validation
Verify files exist and are readable; audio/video durations agree within tolerance; no unexpected silence, black-screen, malformed container, or clipping; metadata/artwork are correct; rights evidence is complete.

## 7. Private upload
Create a resumable upload session with private visibility. Upload binary to the returned session URL and capture the video ID from this execution only.

## 8. Processing verification
Poll YouTube processing/upload status with bounded intervals and a maximum elapsed time. Only successful processing may proceed to approval. Failure blocks publication.

## 9. Human approval
Send title, video ID, review link, and approve/reject choices. Approval must be authenticated and bound to the current workflow execution and video ID; avoid reusable public webhook tokens.

## 10. Publish or retain private
On affirmative approval, update visibility for the exact current video ID. On rejection, timeout, malformed response, or API error, leave video private and report status. Persist a release manifest.
