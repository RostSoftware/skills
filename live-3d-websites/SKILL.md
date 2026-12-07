---
name: live-3d-websites
description: Build or refine websites with a live Three.js product hero, procedural 3D geometry, studio lighting, and scroll-directed camera shots. Use for interactive showcases with close-ups, exploded views, or a physical gesture that changes the object.
---

# Live 3D Websites

Build the experience around one object, one physical action, and one frame worth using as the hero still. Identify the visible parts, their dimensions in millimetres, and what the action changes. Sketch the scroll sequence around the object. A useful starting sequence is reveal, close-up, disassembly, orbit, and reassembly. Keep only the shots and interactions that serve the page.

Use the project's existing stack. For a new project, start with Next.js, plain Three.js, and a single client-side engine that owns the render loop. Put one fixed viewport canvas behind semantic HTML in normal document flow. Keep navigation, copy, and controls usable over the scene. When clipping horizontal overflow around sticky sections, use `overflow-x: clip` so the wrapper does not become a scroll container.

1. **Model the object in code.** Use primitives and lathe profiles for simple parts. For custom flat profiles, combine 2D signed-distance shapes, trace outer contours and holes, then extrude and bevel. Make the geometry readable in the hero and close-up before adding effects.
2. **Choose finishes and build the light they reflect.** Separate satin faces from polished edges where the object calls for it. Build a small virtual photography studio with a broad off-axis key and narrow reflection strips. Bake it once with PMREM and use small pointer or tilt inputs to turn reflections.
3. **Direct the camera from the page.** Tie cues to measured HTML sections and describe each shot by the size of the subject it should frame, its target, and its angle. Interpolate from current scroll position, then damp the live camera. Drive text reveals and exploded states from the same progress so reverse scrolling and deep links work.
4. **Animate the action.** Give moving parts a shared, delta-scaled clock. Add a hold, twist, or other action where it has a clear physical result. If the scene uses sound or tilt, request browser-gated access from the gesture and keep the interaction usable with either disabled.
5. **Tune the mobile experience.** Start with a clean render, then add post-processing for the shots that need it. Keep HTML and a usable still or simplified view available for reduced motion and unavailable WebGL. Check desktop and narrow mobile framing at each cue, then verify motion and sustained performance on a real phone when available.

Read [the implementation reference](references/implementation.md) for modelling, lighting, camera, interaction, and performance details.
