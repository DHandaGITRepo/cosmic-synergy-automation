# Renderer Service

FastAPI/FFmpeg service used by the local release pipeline.

Expected internal endpoints in the deployed implementation:
- `GET /health`
- `POST /assemble-release`
- `POST /render-release`

The renderer processes files under the mounted workspace. Keep it on a private Docker network and do not expose it to the public internet without authentication and request validation.

The executable `app.py` implementation should be copied from the maintained local renderer source after a final code/security review. The original local implementation is not embedded in this public-safe baseline because it has not yet been independently re-materialized and scanned in this session.
