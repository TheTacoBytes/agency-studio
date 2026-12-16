# Studio worker registry

This is the proposed worker catalog that AgencyHQ can use to route episode tasks. It is a design contract, not a claim that these agents or machines are deployed. Each worker has one main deliverable and a review gate. Do not start the deferred 9–12 series during phase 1.

## Phase 1 agent roster

Build **five studio-specific agents**: Episode Coordinator, Preschool Story Writer, 5–8 Story Writer, STEM Learning Designer, and Child Audience Reviewer. Adapt **four roles** from [Agency Agents](https://github.com/msitarzewski/agency-agents): Studio Producer, Visual Storyteller, Brand Guardian, and Reality Checker. Inspect each source prompt before importing. The Video Optimization Specialist is adapted only when preparing the first upload; other production specialists below are possible later additions. Rendering itself is a machine job, not a conversational agent. If the approved visual style uses animated characters, add one conditional **Character Rig & Animation Specialist** to operate Blender through a tested local MCP connection; this is separate from the nine-agent editorial roster. See [ANIMATION.md](ANIMATION.md).

| Worker | Input → deliverable | First model/runtime candidate | Execution host | Gate |
| --- | --- | --- | --- | --- |
| Episode Coordinator (create) | Creator brief → assignments by capability and audience, approval status, next handoff | Eligible provider-backed orchestration agent; choose model after integration test | RTX 5090 desktop control plane; inference may be hosted or local | Human selects concept and approves each stage |
| Studio Producer (adapt) | Approved episode scope → schedule, asset checklist, production status | Tested hosted or local model; task role, not autonomous SwarmClaw orchestrator | RTX 5090 desktop routes work | Human approves production plan |
| Preschool Story Writer | Approved problem → age 2–4 outline and dialogue | Hosted Claude or OpenAI model for strongest writing, via supported authenticated route | Provider hosts inference; RTX 5090 desktop routes work | Human reads script aloud and approves |
| 5–8 Story Writer | Approved problem → 5–8 outline and dialogue | Hosted Claude or OpenAI model; compare pilot drafts | Provider hosts inference; RTX 5090 desktop routes work | Human approves script |
| STEM Learning Designer | Script + demonstration → learning goal, test plan, claims and caveats | Strong hosted reasoning model; independent source checking for factual claims | Provider hosts inference | Human verifies the real demonstration |
| Child Audience Reviewer | Script/animatic → age-fit notes and revision requests | Distinct prompt/role; hosted or tested local text model | Provider or RTX 5090 Ollama endpoint | Human decides which notes to accept; real child/caregiver pilot later |
| Visual Storyteller | Approved script → shot list, storyboard, animatic directions | Hosted reasoning model for planning; optional local image tools for concept frames | Model remotely or on RTX 5090; editable storyboard in studio repo | Creator approves character and shot consistency |
| Brand Guardian | Character bible + assets → consistency report | Tested local vision model or hosted vision model | RTX 5090 or provider | Human reviews final art |
| Production Director | Approved storyboard → asset and render job manifest | Hosted or local reasoning model with task-specific tools | RTX 5090 desktop issues local jobs | Human approves animatic before final render |
| Character Rig & Animation Specialist (conditional) | Approved character sheet and storyboard → rigged editable scene, UV/material checks, keyed motion test | MCP-capable agent with [MCP for Blender](ANIMATION.md) or reviewed Blender Python; choose model after tool test | Blender and tool server on RTX 5090 desktop | Creator approves deformation, seams, materials, motion preview |
| Render Worker (non-LLM job) | Scene or workflow + approved assets → frames/clips, logs, artifact paths | Blender, ComfyUI, encoding tools selected per shot; not a text model | RTX 5090 Ubuntu desktop | Human checks sample frames and final clip |
| Voice / Sound Editor | Approved dialogue and voice direction → recorded or generated takes, mix plan | Human performance preferred for character voice; optional licensed TTS or local audio model after audition | MacBook for review/edit; RTX 5090 or provider if generation is needed | Creator listens to each voice and final mix |
| Video Editor | Approved clips and audio → timed rough cut and final candidate | Timeline tools / FFmpeg; AI can assist with cuts and QC | MacBook or RTX 5090 depending on project and render benchmarks | Creator watches full cut |
| Reality Checker | Final cut → claim, continuity, and asset checklist | Independent hosted reasoning/vision model plus manual inspection | Provider and local playback | Human fixes and signs off |
| Video Optimization Specialist | Approved cut → title, description, thumbnail suggestions | Tested local text model first; hosted model if quality needs it | RTX 5090 Ollama or provider | Creator approves metadata and upload |

A worker's **model** is replaceable. Prompts, reference art, episode plans, and approval records should be versioned separately from the model ID. Record exact model versions, limits, rights, and cost only after testing. No automatic publishing in the pilot.

## Production handoff

`creator brief → Episode Coordinator → Studio Producer → age-specific writer → STEM check → child-audience review → human script approval → visual storyteller → human animatic approval → (character rig/animation specialist if needed) → render worker → editor → reality check → human full-cut and upload approval`.

Each handoff includes: episode ID, audience band, source version, input artifacts, output paths, model/tool version, cost or runtime, and approval state. A render worker receives an approved job manifest; it does not decide educational claims or rewrite the script.

## Phase 1 versus later roles

The first nine agent rows (Episode Coordinator through Brand Guardian, plus Reality Checker) form the phase 1 roster. Character Rig & Animation Specialist is conditional on an approved animated-character style and a Blender tool test. Production Director, Voice / Sound Editor, and Video Editor are proposed later specializations; those tasks can initially be directed by the human creator and Studio Producer. Video Optimization Specialist joins at first upload preparation. The RTX 5090 Render Worker is an executable service or job queue, never an AI persona. No age 9–12 writer or reviewer is active in phase 1.

## What "hosted model" means here

A hosted text or reasoning model lives on its provider's servers. Its agent definition and task state live in SwarmClaw on the RTX 5090 desktop; credentials remain in its runtime secret store, not in Git. The desktop sends a request and gets text, decisions, or tool instructions back. The RTX 5090 GPU is used for **local** inference, graphics, video generation, or rendering; the same desktop CPU also hosts the control plane. A hosted video-generation service could later return clips for editing, but it is optional and must be explicitly budgeted and approved.

A local Ollama model on the RTX 5090 is a different route from a hosted model. Do not assume switching between them preserves image fidelity, tool behavior, character consistency, or prompt outputs.

## Launch scope

Preschool (YouTube Kids 4 and under, initial creative target roughly 2–4) and Younger (5–8) are active. Older (9–12) stays documented but unstaffed and unproduced until a later decision.
