# Agency Studio setup

This public repository describes the shows, worker contracts, and approved shareable source files. **Keep unreleased scripts, original characters, private notes, child footage, credentials, model weights, and large scenes/renders outside this public repo** until you decide its visibility. The [AgencyHQ setup guide](https://github.com/TheTacoBytes/agencyHQ/blob/main/SETUP.md) is the canonical machine-by-machine bring-up plan.

## Pilot machine map

| Machine | Clone | Production role |
| --- | --- | --- |
| Ubuntu RTX 5090 desktop | `~/Projects/agency-studio` **and** `~/Projects/agencyHQ` | One SwarmClaw instance, local models, Blender, optional MCP for Blender, and local renders |
| MacBook Pro | `~/Projects/agency-studio` | Review, edit, audio, and light previews; no second SwarmClaw required |
| iPhone | None | Browser to desktop dashboard on trusted LAN or private VPN |
| Mac Mini M4 | None for pilot | Optional later control-plane host if the 5090 desktop cannot stay on or render load affects dashboard use |

On the desktop:

```bash
mkdir -p ~/Projects ~/AgencyStudioData/episodes ~/AgencyStudioData/renders ~/AgencyStudioData/previews
git clone https://github.com/TheTacoBytes/agencyHQ.git ~/Projects/agencyHQ
git clone https://github.com/TheTacoBytes/agency-studio.git ~/Projects/agency-studio
```

On the MacBook:

```bash
mkdir -p ~/Projects ~/AgencyStudioData
git clone https://github.com/TheTacoBytes/agency-studio.git ~/Projects/agency-studio
```

The private agencyHQ clone needs GitHub authentication. When a repo is already cloned, commit/stash local changes and then use `git -C ~/Projects/agency-studio pull --ff-only`; do not clone into an occupied directory.

## Media and scene files

Use a backed-up media directory on each production machine, outside Git. Suggested structure:

```text
~/AgencyStudioData/
  episodes/<episode-id>/references/
  episodes/<episode-id>/recordings/
  episodes/<episode-id>/working/
  renders/<episode-id>/
  previews/<episode-id>/
```

The same path on two machines does **not** sync data. Choose a backed-up file share or a deliberate SSH/rsync transfer for the first pilot and identify which copy is authoritative. A sanitized manifest in Git may reference private asset IDs, scene versions, tool versions, and approval state without publishing the media itself.

## Creative and tool order

1. Read the [editorial brief](README.md) and [worker registry](WORKERS.md). Only Preschool and ages 5–8 are active; 9–12 remains deferred.
2. Pick a short story problem and approve two age-specific scripts.
3. Make an art-direction test before deciding whether each show uses live footage, 2D Grease Pencil, stylized 3D, or a mix. See [ANIMATION.md](ANIMATION.md).
4. For a 3D character pilot, use Blender/Rigify for controls, check skinning, UVs, and materials, and test a few poses. An AI agent may operate Blender through locally tested MCP for Blender; it does not bypass character/rig approval. The render job remains separate from that agent.
5. Review a short animatic, render a sample clip on the RTX 5090, edit and review on the MacBook if useful, then record human approval of the full cut. No automatic upload.
6. Use the [AgencyHQ guide](https://github.com/TheTacoBytes/agencyHQ/blob/main/SETUP.md) for SwarmClaw/Ollama installation, local MCP connection, iPhone dashboard, and evidence to collect.

Existing Agency Agents definitions are starting material for selected editorial roles. They do not automatically install into SwarmClaw. Record the actual model/tool versions after testing.

## Pilot handoff

Before moving from script to animation, agree on episode ID, approved script version, character reference and asset rights, visual style, material/rig preview, and who accepts the animatic. Before rendering, approve the editable source scene, expected output path, and a short sample. The RTX desktop can host and render simultaneously, but schedule VRAM-heavy local inference and rendering so they do not compete for the same GPU.
