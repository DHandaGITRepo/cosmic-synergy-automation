# Cosmic Synergy Automation

**COSMIC SYNERGY — BEYOND THE FREQUENCY**

A research-led, human-approved production system for original long-form trance releases. It combines market intelligence, composition planning, AI-assisted audio generation, audio assembly, visual rendering, private YouTube upload, processing verification, and an explicit publication approval gate.

> Public-safe project documentation and sanitized implementation sources. Never commit API keys, OAuth tokens, n8n credential exports, personal addresses, private identifiers, generated media, or copyrighted third-party material.

## Architecture and design

- [System architecture](docs/ARCHITECTURE.md)
- [Design principles](docs/DESIGN_PRINCIPLES.md)
- [End-to-end release workflow](docs/END_TO_END_WORKFLOW.md)
- [Content strategy](docs/CONTENT_STRATEGY.md)
- [Security model](docs/SECURITY.md)
- [Operations runbook](docs/OPERATIONS_RUNBOOK.md)

## Implementation artifacts

The implementation sources are held in compressed files to keep repository content safe and compact. See [artifact recovery and n8n import](workflows/n8n/ARTIFACTS.md).

Included:
- Sanitized 39-node master release workflow.
- CS-01 long-form market-intelligence component reference.
- CS-03 research-led composition engine reference.
- Actual FastAPI/FFmpeg renderer source.
- Renderer Dockerfile and local Docker Compose example.
- Non-secret example configuration.

Credential objects, credential IDs, private webhook IDs, personal email address, and channel identifier are intentionally removed from the workflow export. Reconnect credentials inside your own n8n instance and set local values before activation.

## Core flow

Manual start → research → ranked opportunities → original composition plan → reuse or generate audio → assemble WAV → render MP4 → validate → private YouTube upload → processing verification → human approve/reject → publish or keep private.

The workflow defaults to reusing validated audio and remains inactive until manually tested. Public upload is never automatic without approval.

## Rights and quality

Use original compositions and visuals, retain generation and license evidence, and review rights risks. Do not imitate named artists or copy third-party melodies, arrangements, recordings, artwork, names, or branding. AI generation alone does not establish ownership or clearance.

## Repository policy

No secrets, n8n credential exports, generated WAV/MP4s, private research payloads, local environment files, or licensed source media. The renderer is unauthenticated by default and must remain on a private Docker network.
