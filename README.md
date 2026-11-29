# Cosmic Synergy Automation

**COSMIC SYNERGY — BEYOND THE FREQUENCY**

A research-led, human-approved production system for original long-form trance releases. It combines market intelligence, composition planning, AI-assisted audio generation, audio assembly, visual rendering, private YouTube upload, processing verification, and an explicit publication approval gate.

> This repository contains public-safe design material and implementation examples. Never commit API keys, OAuth tokens, n8n credential exports, personal addresses, private account identifiers, generated release media, or copyrighted source material.

## Objectives

- Produce distinctive long-form progressive and uplifting trance experiences.
- Use public market signals to understand broad demand without copying protected works.
- Automate research, composition planning, audio assembly, rendering, metadata preparation, upload, and post-upload checks.
- Preserve one deliberate human intervention: approve or reject publication after private upload processing succeeds.
- Reuse validated assets to control operating cost.

## Architecture

See [Architecture](docs/ARCHITECTURE.md), [Design Principles](docs/DESIGN_PRINCIPLES.md), and [End-to-End Workflow](docs/END_TO_END_WORKFLOW.md).

## Repository layout

- `docs/`: architecture, principles, strategy, security, runbooks.
- `workflows/n8n/`: sanitized n8n workflow exports.
- `services/renderer/`: FastAPI/FFmpeg renderer source.
- `infrastructure/`: local Docker topology and deployment examples.
- `config/`: non-secret example configuration only.

## Current implementation

The local system has used n8n, Docker Desktop/WSL2, a FastAPI/FFmpeg renderer, an audio-generation API, Google OAuth for YouTube Data API, and Gmail approval. A 30-minute release pipeline has been exercised locally. Workflow exports must be validated against the installed n8n version and credentials after import.

The canonical workflow should run manually and remain inactive until tested. It uploads privately, verifies processing, and waits for explicit approval before publication.

## Rights and quality

Use original compositions and visuals, retain proof of generation and licenses, and review similarity and rights risks. Do not reproduce competitor melodies, arrangements, recordings, artwork, names, or branding. AI generation does not itself establish ownership or clearance.
