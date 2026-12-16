# Agency Studio setup

This repository is the **source of truth for the shows**: age-specific briefs, worker responsibilities, scripts, storyboards, character references, and approved small source files. It does not contain the SwarmClaw server, live credentials, model weights, or rendered episodes. **This repository is currently public**: keep unreleased scripts, original character art, child footage, and private production notes outside it until you decide whether to make it private. A future public version can contain approved, shareable material. See the [AgencyHQ machine-by-machine setup guide](https://github.com/TheTacoBytes/agencyHQ/blob/main/SETUP.md) for installation order, private connectivity, provider authentication, and acceptance tests.

## Where to clone

| Machine | Path | Why |
| --- | --- | --- |
| Mac Mini M4 | `~/Projects/agency-studio` | Coordinator reads the worker contract and episode brief; also clone `~/Projects/agencyHQ` here. |
| Ubuntu RTX 5090 | `~/Projects/agency-studio` | Render worker reads approved source manifests and can track editable workflow files. |
| MacBook Pro | `~/Projects/agency-studio` | Creator edits scripts, storyboards, character references, and review notes. |
| iPhone | No clone | Review AgencyHQ dashboard over a private connection. |

Example on each machine that needs this repo:

```bash
mkdir -p ~/Projects ~/AgencyStudioData
git clone https://github.com/TheTacoBytes/agency-studio.git ~/Projects/agency-studio
```

If it already exists, use `git -C ~/Projects/agency-studio pull --ff-only` after saving or committing your local work. Avoid multiple people/machines editing the same episode file without Git branches and review.

## Media lives outside Git

Create these directories on the machines that work on an episode:

```bash
mkdir -p ~/AgencyStudioData/episodes ~/AgencyStudioData/renders ~/AgencyStudioData/previews
```

Suggested job layout:

```text
~/AgencyStudioData/
  episodes/<episode-id>/references/
  episodes/<episode-id>/recordings/
  episodes/<episode-id>/working/
  renders/<episode-id>/
  previews/<episode-id>/
```

Put versioned text briefs, scripts, approval records, storyboards, small reproducible project files, and sanitized job manifests in the repo. Put large audio/video, raw footage, generated frames, model checkpoints, and private footage in `~/AgencyStudioData` or a dedicated backed-up share. Those per-machine directories **are not automatically synchronized** just because the Git repo is cloned. Choose an SMB share or deliberate SSH/rsync transfer for the pilot and document the canonical copy of each asset before parallel production.

## Start with the documented roster

Read [WORKERS.md](WORKERS.md) and the [editorial brief](README.md). Phase 1 includes Preschool and 5–8 treatments only. The proposed nine-agent roster has human checkpoints and a separate RTX 5090 render job. SwarmClaw does not import the worker registry automatically; the coordinator's real agent records must be configured and tested in AgencyHQ. Ages 9–12 remain deferred.

Before rendering the first pilot, agree on:

- Episode ID and approved brief/script version.
- Character/reference art and approved storyboard/animatic.
- Media transfer path between MacBook and RTX desktop.
- Whether the pilot uses footage, Blender, ComfyUI, or a combination.
- The exact model/tool versions and licenses for the chosen workflow.
- The human who accepts the preview, final cut, metadata, and upload.

No channel upload, paid hosted media call, or full episode render is implied by cloning this repo.
