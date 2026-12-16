# Character animation pipeline (pilot)

This is a proposed workflow for **reusable characters and deliberately directed animation**. It is not installed or tested yet. Build one small character and a short motion test before committing either channel to a 2D or 3D visual style. Preserve distinct Preschool and 5–8 direction. The 9–12 series is deferred.

## Tools and locations

| Tool | Purpose | Pilot location |
| --- | --- | --- |
| [Blender](https://www.blender.org/) | Master scene, character rig, animation, materials, UVs, rendering | RTX 5090 Ubuntu desktop |
| [Rigify](https://docs.blender.org/manual/en/latest/addons/rigify/index.html) | Generate reusable character rig controls | Inside Blender |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | Let an AI agent inspect a scene and issue Blender Python commands for rigging, posing, keyframes, materials, and UV operations | MCP server and Blender addon on the **same** RTX 5090 machine for the pilot |
| Blender UV tools | Smart UV Project for appropriate props; deliberate seams and inspection for a hero character | Inside Blender |
| Blender shaders / texture painting | Stable, editable character colors and materials | Inside Blender |
| ComfyUI, Substance 3D Sampler, Mixamo | Optional asset, texture, or humanoid motion sources, only when the approved design calls for them | Evaluate separately; do not install by default |
| DaVinci Resolve or another approved editor | Assemble voice, animation, footage, sound, and final cut | MacBook or RTX desktop |

An AI assistant does **not** move a finished character simply by naming a bone. First the mesh needs an appropriate rig and skin weights. Rigify automates controls but [does not attach the mesh](https://docs.blender.org/manual/en/5.3/addons/rigify/introduction.html). Blender's [pose bones and animation API](https://docs.blender.org/api/main/info_gotchas_armatures_and_bones.html) then allow scripted poses and keyframes. Human inspection of deformations remains required.

## Character proof sequence

1. **Approve art direction:** reference sheet, proportions, expressions, palette, and whether the pilot uses 2D Grease Pencil or stylized 3D. A 2D pilot may not need a conventional 3D skeletal rig.
2. **Make one source asset:** create or import a character whose source and usage rights are recorded. Save a working copy of the original scene before letting an agent edit it.
3. **Rig and deformation test:** for a 3D character, fit the Rigify meta-rig, generate controls, bind the mesh, correct weights, and inspect arms, face, joints, and extreme poses. Approve the rig before animation.
4. **UV and material test:** use [Smart UV Project](https://docs.blender.org/manual/en/5.0/modeling/meshes/editing/uv.html) for suitable hard-surface props. For the main character, inspect seams, distortion, mirrored parts, and resolution. Use reusable Blender materials first; consider generated textures only when they match the character bible across shots.
5. **Motion test:** the character/animation specialist uses MCP for Blender or reviewed Python scripts to create a small set of poses, actions, and facial expressions. Review a turntable and a short walk/reach/talk scene.
6. **Short render:** render a few frames and a short clip locally on the RTX 5090. Record tool versions, GPU memory, time, scene file, and review notes. Only then consider a full episode pipeline.
7. **Reuse:** preserve approved rig, materials, action library, shot templates, and human corrections as production assets. Keep source versions and review decisions so a later episode can reproduce the look.

## How the agent connects

In the single-machine pilot, SwarmClaw, Blender, and MCP for Blender all run on the RTX 5090 desktop. SwarmClaw [supports stdio MCP servers attached to selected agents](https://www.swarmclaw.ai/docs/agents). The [current installer](https://www.mcp-for-blender.com/docs/installation) offers `uvx mcp-for-blender install-addon` after installing the `uv` tool. Enable the add-on in Blender, start its local connection, and confirm the addon and MCP server use the same localhost port (currently 9876 by default). In SwarmClaw, add a **local stdio MCP server** with command `uvx` and arguments `mcp-for-blender`, then attach it only to the selected character specialist. Set `BLENDER_MCP_SAFE_MODE=1` in that MCP server's environment, verify tool discovery, and test a harmless scene inspection before edits. Record the exact addon/server versions. Tool access for Claude Code or Codex CLI workers may differ from SwarmClaw's native MCP-enabled agents, so validate the chosen route explicitly.

The Blender addon listens on localhost and can execute Blender Python. Keep its socket on localhost, use a dedicated non-sensitive working copy, and enable the project's safe mode if compatible with the task. **Safe mode is a guard, not a security boundary**; review agent code/actions and do not expose Blender's unauthenticated socket to the network. See [MCP for Blender's connection model](https://www.mcp-for-blender.com/docs/concepts/how-it-works).

## Ownership and storage

The Character Rig & Animation Specialist is a **conditional production agent** added when an animated character style is chosen. It produces editable `.blend` sources, rig/UV/material inspection frames, and short motion previews. The human creator approves the visual style, rig deformation, materials, and motion. The Render Worker executes approved jobs and returns images/clips; it does not redesign characters.

The [studio repository is currently public](SETUP.md). Keep unreleased character models, textures, scripts, and raw footage in the private, backed-up media directory until repository visibility is decided. Do not add generated frames, model weights, or large `.blend` files to Git by default. Reference them in a sanitized manifest with stable asset IDs and tool versions.

## Open decisions

- 2D, 2.5D, or 3D for each age group.
- Character asset rights and whether we use human voice/motion capture.
- Whether Blender MCP passes a local test with the selected agent/model.
- Exact production texture workflow and accepted render time.
