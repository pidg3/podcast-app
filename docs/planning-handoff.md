# Morning Feed: context from the planning session

Covers only what is not in `docs/morning-feed-spec.html` (v0.2). No secrets are included.

## Who it's for and the constraints
- Toy/learning project. The user is user #1. Get the pipeline working for them first; the waitlist is a parallel goal from day one. The user rejected the idea that these goals conflict.
- The core differentiator is the **channel**: a private RSS feed that drops into the user's normal podcast app (Pocket Casts) every morning. NotebookLM and similar tools give nothing persistent.
- Solo builder. The user expected "a couple of evenings" for a first cut and wants Claude to build and iterate autonomously in the cloud while the laptop is closed.
- No stack preference. They accepted the suggested stack (Python + ADK, Firestore, Cloud Run, Next.js later, Firebase Auth).
- Learning GCP agents (ADK + Vertex AI Agent Engine) is an explicit goal, even where a simpler option exists.
- Must not run up a big bill.

## Decisions, reasons and rejected options
- **Email ingestion dropped.** Gmail's `gmail.readonly` is a restricted scope: the paid security assessment is needed for external users, and refresh tokens expire after 7 days while the app is in Testing mode. The user called the security assessment "a total ball ache". Newsletters come from web pages instead, e.g. `https://tldr.tech/ai/2026-11-30` (date-templated URL). A forwarding/hosting service might come later.
- **Paywalled content:** personal use only; use whatever Exa returns.
- **Content format:** headlines + brief summary + analysis/discussion, to be tuned as we go.
- **Memory:** dedupe + follow-up threads only. Feedback and interest learning are post-MVP. Fact-checking is post-MVP.
- **Hosts:** reduced from 1–3 to **1–2** at the user's request, to avoid the Gemini (2-speaker cap) vs ElevenLabs split. **Gemini TTS only** for now; ElevenLabs is an optional later A/B adapter. The TTS comparison found ElevenLabs v3 more expressive and Gemini much cheaper with good turn-taking.
- **Length:** max **15 min** (user request, cost).
- **Personas:** 8 fixed personas, drafted by Claude (Margo, Dev, Juno, Rex, Priya, Sam, Nova, Ollie). The user hasn't reviewed them in detail.
- **Agent boundary:** the user pushed back that gather/edit/write should all be in the ADK agent, and that was agreed. Research is a loop; edit and write are single LLM steps in an ADK workflow. Audio/publish stays in the Cloud Run Job.
- **Memory write timing:** the user pointed out memory should be updated only after the feed is live, which became step 7 "Remember". The agent reads memory only.
- **Storage:** the user asked why config would be YAML blobs. Agreed on **Firestore from day one**; YAML is just a local editing file pushed by `make seed`. Cloud Storage holds MP3s only.
- **Exa integration:** the user chose **Option B even for the first cut**: in-process ADK function tools wrapping the `exa_py` SDK. **Not** Exa's hosted MCP server. Reasons:
  - the time window is set by our code, not the model
  - compact results with stable source IDs for show notes
  - call caps via `before_tool_callback`
  - tools read/write session state through `ToolContext`, which an MCP server can't reach

  Keep the Exa logic in a thin module so it can be wrapped in an MCP server (FastMCP) later if wanted. Exa's own research API was considered and rejected because it would skip the ADK learning.
- **Models:** tunable behind the scenes, with per-user admin overrides. Default: Gemini Flash for research, Gemini Pro or Claude on Vertex for writing. Phase 1 can be Gemini-only (Claude on Vertex needs Model Garden terms accepted by the user).
- **Agent Engine vs running ADK in-process:** Agent Engine is mainly for learning. Keep the deploy as a Phase 1 stretch goal, and run locally with `adk web` first.

## Open questions / not yet decided
- **Tone vs depth:** the spec defines tone (straight / conversational / playful). Claude offered to swap it for "depth" (many short stories vs fewer longer ones). The user hasn't answered.
- Persona review; product name, cover art, intro sting; weekends.
- Apple Podcasts on iPhone may limit private feeds added by URL; test it. Spotify/YouTube Music can't add private feeds.
- Gemini TTS preview pricing is listed to double from 1 Jan 2027.
- ADK 2.0 has graph workflows; most tutorials predate it. Follow adk.dev.
- Measure how long Pocket Casts takes to pick up new episodes.

## Setup plan proposed (status unknown from this session)
Nothing here has been confirmed as done. Claude offered to write the scripts; the user hadn't answered before this handoff.
- New GCP project. Suggested **$50 budget** with alerts at 25/50/90% and a **billing kill switch** at 100% (budget → Pub/Sub → function that disables billing; GCP has no native hard cap and alerts can lag).
- Bootstrap script, run by the user in Cloud Shell: enable APIs (Vertex AI, Cloud Run, Scheduler, Firestore, Storage, Secret Manager, Artifact Registry, Cloud Build, Billing Budgets); create the Firestore database and audio bucket; create a runtime service account and a narrow Claude build service account.
  - Claude's roles: Cloud Run admin, Scheduler admin, Vertex AI user, Firestore user, Storage admin, Artifact Registry writer, Cloud Build editor, Secret accessor, Logs viewer, permission to act as the runtime service account.
  - **Not** Owner/Editor/IAM admin/billing.
- Exa account with a small prepaid credit; key goes in Secret Manager.
- Claude Code cloud environment:
  - Custom network allowlist: PyPI/npm, `*.googleapis.com`, `accounts.google.com`, `dl.google.com`, `api.exa.ai`.
  - Env vars: `GCP_PROJECT`, `GCP_REGION`, `EXA_API_KEY`, base64 service-account key. Values are visible to environment users, so keep the environment private and delete the key after the build.
  - Setup script installs gcloud, ffmpeg and uv, then signs in as the service account.
- Region not decided. The user is probably UK-based (the examples used Europe/London), but that isn't confirmed. Use the user's timezone setting for delivery.

**Keys:** none were created or shared in this session. Ask the user, or check the environment / Secret Manager.

## Cost guardrails to build in
Per-run cost cap; a dev mode (one topic, 3-minute episode, cached Exa results) so test runs cost cents; no daily schedule until a manual run works.

## Files created in the planning session
Only the spec (`morning-feed-spec.html`, already in the repo) and this note. No code, prompts or config.

## Agreed next step
Phase 0, then Phase 1 from the spec: bootstrap + kill switch + cloud setup script, then an ADK research → writer agent with Exa function tools, Gemini TTS single host, ffmpeg, MP3 to a bucket, `feed.xml`, and subscribing in Pocket Casts. Done when an episode built from the user's topics plays in Pocket Casts.

ADK resources given to the user: adk.dev (quickstart, workflow patterns, sequential agents), the "Getting started with Agent Development Kit" video, the "Orchestrating Agent Workflows" codelab, and the Agent Engine deploy videos.
