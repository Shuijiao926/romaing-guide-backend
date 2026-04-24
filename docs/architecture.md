# Architecture

## Product Goal

Human Roaming Guide is an AI companion system centered around a single virtual persona. The persona is the user-facing shell. Behind it, multiple Helper services collaborate through an orchestrator and a shared protocol.

## Core Layers

- Flutter App: voice, text, UI, local state.
- API Gateway: auth, rate limiting, WebSocket and HTTP ingress.
- Core Helper: intent routing, dialogue state, personality rendering, proactive triggers.
- Helper Services: Talk, Store, Data, Running, Monitor, and future domain agents.
- Shared Layer: starters, contracts, SDKs, protocol definitions, common models.
- Infrastructure: message bus, storage, observability, deployment configs.

## Current Monorepo Strategy

This repository now focuses on the reusable base shared by all services:

- Spring Boot starters for LLM, TTS, storage, and observability.
- A BOM that lets downstream services import shared dependencies consistently.
- Protocol files and SDK placeholders to decouple service implementation from service consumption.
- Service skeleton directories to guide the next extraction steps.

## Recommended Next Steps

1. Build `services/store-helper` first as the first shared backend capability.
2. Define the Agent request-response schema in `shared/proto` and version it early.
3. Publish the starters and BOM into a local/private Maven repository.
4. Refactor TalkHelper to consume `com.roamingguide` artifacts instead of local modules.
5. Introduce Java and Flutter SDKs after the first two Helpers have stable APIs.
