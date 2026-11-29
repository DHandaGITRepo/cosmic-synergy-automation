# Artifact recovery and n8n import

Large source artifacts are committed as gzip files (or ordered gzip parts) so the GitHub connector can publish the complete bytes without truncation.

## Master n8n workflow

On Linux/macOS:
```bash
cat cosmic-synergy-master-release-workflow.json.gz.part01 cosmic-synergy-master-release-workflow.json.gz.part02 > cosmic-synergy-master-release-workflow.json.gz
gzip -dk cosmic-synergy-master-release-workflow.json.gz
```

On Windows PowerShell:
```powershell
cmd /c copy /b cosmic-synergy-master-release-workflow.json.gz.part01+cosmic-synergy-master-release-workflow.json.gz.part02 cosmic-synergy-master-release-workflow.json.gz
```
Then decompress the resulting `.gz` file with 7-Zip or another gzip-compatible utility. The output is a n8n JSON export.

## Renderer and component references

Decompress the following with gzip/7-Zip:
- `services/renderer/app.py.gz` → `app.py`
- `workflows/n8n/cs-01-longform-market-intelligence-reference.json.gz` → CS-01 reference export
- `workflows/n8n/cs-03-research-led-composition-reference.json.gz` → CS-03 reference export

The CS-01 and CS-03 files are retained as component design references. The intended operating model is one master release workflow; do not activate the archived component workflows separately unless deliberately designing a multi-workflow deployment.

## Rebinding the sanitized master workflow

After import into n8n:
1. Select your local Google OAuth credential on YouTube search, statistics, upload, processing-check, and publish nodes.
2. Select your local Stable Audio Header Auth credential on generation submit and poll nodes.
3. Select your local Gmail credential on the approval node.
4. Replace `YOUR_APPROVAL_EMAIL` and `YOUR_YOUTUBE_CHANNEL_ID` in Release Configuration.
5. Confirm the renderer hostname and shared `/workspace` mount are reachable from n8n.
6. Keep the workflow inactive until an end-to-end test completes. Verify private status and successful processing before the approval gate.

No credentials are included in this repository. The sanitized export has not been tested against a different n8n instance.
