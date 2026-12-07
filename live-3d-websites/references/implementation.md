# Implementing a live 3D showcase

## Geometry and finishes

- Keep a consistent scene-unit conversion for measured parts, bevels, camera framing, and clip planes. For compound flat parts, smooth-union circles, capsules, and other signed-distance profiles where fillets are needed. Sample the resulting field, trace it with marching squares, and convert the outer loops and holes to Three.js shapes before extrusion. A 0.05 mm bevel is a starting point for small machined objects. Adjust for the physical scale and how close the camera gets.
- When a lathed part looks inside out, check the profile point order and face normals first. Reverse the profile if necessary and verify the exterior with backface culling enabled.
- Use `MeshPhysicalMaterial` where physical finish controls matter. Start with metalness 1 for bare metal and shape the reflections with roughness, tint, and anisotropy. Generate directional textures for straight, radial, or circular brushing. Add clearcoat, iridescence, or transmission only where the material needs it.
- Test material groups against the actual geometry. Stock `ExtrudeGeometry` groups caps separately from sides, with bevels in the side group. Split or regroup the faces if the bevel alone needs the polished material. [ExtrudeGeometry](https://threejs.org/docs/pages/ExtrudeGeometry.html)

## Studio lighting

- Use bright emissive panels inside a separate studio scene. Start with one large off-axis softbox and a pair of tall strips. Move the panels to shape reflections in the hero and close-up, then set the main scene's environment from `PMREMGenerator.fromScene(studio).texture`. Keep the output render target for cleanup. [PMREMGenerator](https://threejs.org/docs/pages/PMREMGenerator.html)
- Rotate the environment slightly with pointer movement or opt-in device tilt. Use the environment for glass reflections and keep direct lights off the glass if they create a central hotspot. Check the reflected shapes at several angles before changing the glass material.

## Scroll cues and exploded views

- Define cues with a section ID and the properties each shot needs, such as subject target, framing size, azimuth, elevation, screen offset, explosion progress, and simulation speed. Recalculate scroll anchors after layout changes. Derive camera distance from field of view, aspect ratio, and the subject span that must fit. Check portrait framing with the HTML copy visible.
- Sample scroll position directly for camera state and section reveal thresholds. Derive the target state at any scroll position, including on initial load. Use frame-rate-independent damping for camera movement and update projected labels after the camera and parts move.
- Give each exploded part a rest transform, a lift vector, and an order between zero and one. For normalized explosion progress `e`, start with `delay = (1 - order) * 0.42` and ease the clamped value of `(e - delay) / 0.58`. Apply the lift from the rest pose each frame. Higher-order parts leave first and return last as progress reverses.
- For callouts, project part anchors into canvas coordinates and lay out legible HTML labels in two columns with leader lines when space permits. A blueprint toggle can switch to geometry edges and reveal the structure of the object.

## Gesture and motion

- Advance one simulation clock by elapsed time multiplied by the cue's speed. Derive moving poses and sound beats from that clock. A close-up can slow to one-twelfth speed as a starting point. Track beat transitions so the render loop does not replay the same sound each frame.
- For a hold interaction, use a real control with a progress indicator and equivalent keyboard input. Handle release, cancellation, and focus loss. Resume Web Audio and request optional orientation permission from the activating gesture where required. Short filtered noise bursts can provide mechanical clicks without audio assets.

## Rendering and verification

- If the composition needs post-processing, start with an antialiased HDR scene, apply high-threshold bloom for glints, tone map with ACES, and use subtle grain. Confirm the composer applies tone mapping and output color conversion once.
- On phones, a device-pixel-ratio cap of 1.75 is a starting point. If measured performance stays below about 40 fps, reduce render resolution first and disable bloom if needed. Use a sustained sample so quality does not oscillate. Treat transfer size and frame rate as measurements of the current build.
- Warm materials with `compileAsync` where supported after setting up the lights and environment. Defer expensive optional geometry and effects until idle. When the scene unmounts, stop the loop, disconnect listeners, and dispose allocated GPU resources, including the PMREM render target. [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- Inspect stills at the hero, close-up, full explosion, and reassembly. Check forward and reverse scroll, resize, gesture cancellation, and the reduced-motion and WebGL fallbacks. Headless frames can confirm composition. Use a physical phone for judgments about responsiveness, tilt, and frame rate.
