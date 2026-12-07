# Sand Dial Clock Face: Project Brief

Handoff document for a coding agent. It captures the concept, the design decisions made so far, the recommended architecture, and open questions.

## 1. Concept

An animated clock face viewed top-down, as if looking into the top of a sand dial (hourglass).

- The face is made of sand grains. The numerals are made of the same grains, tinted a different color, so they flow with the rest of the sand.
- The numerals flush down a central drain in a spiral, the way water drains from a sink.
- Two real (sketched) arms and hands rise out of the drain and claw at the slipping sand. They displace grains, disturbing the flow. Their positions tell the time.
- The final goal is a **functional digital watch face**, so the animation must run live, driven by the real clock.

## 2. Reference material

- **assets/timeslipping.jpeg** (user sketch/mockup): a round white clock face on a starfield. Numerals are stretched into long spiral streaks toward a dark central void. A fixed outer rim with tick marks. Two pen-sketched arms reach out from the center, one up-left (about the 10 position) and one right (about the 3 position), hands splayed.
  - Takeaways: static rim, moving interior; numerals streak (elongate along velocity) as they approach the center; light sand with near-black numeral grains; the center darkens to read as a void; the arms pivot from the center like clock hands.
- **assets/sand-dial-reference.jpeg** (hourglass photo): a small wood-and-brass hourglass with tan sand on grass. Used only as a shape/material reference for a possible later full-hourglass version.

## 3. Art direction decisions

- Keep the sketched linework style for the arms. A realistic 3D hand would clash with the sketch. Use textured cutout planes (or Grease Pencil in Blender) for the arms.
- Tick marks and rim are part of the static container so grains interact with them. Keep ticks shallow, or sand bridges across them and looks clumpy.
- Sand: pale. Numeral grains: near-black. Darkening falloff toward the drain.
- Grains should be elongated along their velocity so streaking comes for free near the center.
- Not yet decided: whether the final render keeps the sketched hand linework or only uses it as pose reference for 3D hands.

## 4. 60-second timeline (loops, one cycle per minute)

The hands are the readable part and stay out most of the minute. The sand is the animation. The outer sand is the last to be disturbed.

| Time | Event |
|---|---|
| 0-3s | Hands pop out of the center (at the top of the minute) and settle on the current time. Numerals intact in the outer sand. |
| 3-50s | Hands hang in place with a slight sway. The inner sand drains first, and the disturbance moves outward as a radial wave, so the numerals stay readable and flush last. |
| 50-57s | The outer sand and numerals flush in a final spiral. |
| 57-58s | Hands drop abruptly into the drain with the last of the sand. |
| 58-60s | Surface refills so the loop restarts. |

All phase boundaries should be adjustable parameters, not hardcoded, so timing can be retuned without rebuilding.

For a 1800-frame Blender version, use 30 fps.

## 5. Recommended path: browser first (Three.js)

The timeline makes the sand deterministic, so no real physics is needed.

**Core idea:** each grain's position is a pure function of (home position, current phase of the minute). Nothing is simulated or baked.

- **Grain motion:** swirl plus inward pull that increases toward the center. A drain threshold moving from the center outward controls which grains are flushing at a given time. Runs in a vertex shader (or compute pass).
- **Numerals:** draw digits 1-12 to a hidden canvas, sample it, and tint grains that fall under a numeral. They then move with the rest.
- **Hands:** the user's sketch cutouts as textured planes, rotated to the real clock time (hour and minute). Near the tips, the shader pushes nearby grains outward for the pop and the drop disturbance.
- **Phase:** the current second of the minute, so it stays in sync with real time and loops naturally.
- **Grain budget:** about 200-500k on desktop, about 100k or fewer on mobile.
- **Stack:** start with plain WebGL (GPGPU texture or vertex shader math). Move to WebGPU with Three.js TSL compute only if the disturbance map needs it.

**Known limits vs. a physical sim:**
- No true piling or friction. The refill is a respawn effect.
- Persistent grooves behind the hands need a small ping-pong texture that the tips write into. This is the hardest piece. A brief disturbance at pop and drop may read well enough without it.

**Suggested first prototype:** one self-contained page with the static rim and ticks, the sand field, colored numeral grains, the 60s timeline driven by the real clock, and placeholder hands.

## 6. Blender path (look-dev and hero render)

Useful for locking the look offline, but a baked render shows one fixed time and cannot be the functional watch face.

- Use Geometry Nodes simulation zones (Blender 3.6+), not Mantaflow, for per-grain color and custom collisions.
- Grains are points scattered across the disc. Numerals are text meshes sampled into points with a color attribute.
- Flow: swirl plus inward pull plus a drain that removes or recycles points.
- Hands: rigged or cutout arms with invisible capsule colliders, pushing grains via a Geometry Proximity check.
- Render: tiny instanced grains. Keep to about 100-150k grains and do a low-res preview before any full bake. A 1800-frame cache at 300k+ grains gets unwieldy on disk.
- Legibility risk: if sand keeps flowing after the hands drag, the grooves refill and the time disappears. Taper the drain and raise grain friction after the hands settle.

### Blender MCP setup

BlenderMCP (github.com/ahujasid/blender-mcp) bridges an AI client to Blender over the Model Context Protocol. It lets the model inspect the scene, run Python in Blender, and iterate on results. This beats pasting generated scripts for iterative visual work. One-off or repeatable pipelines are still better as plain scripts.

The user's AI tool is OpenAI Codex, which is a supported client.

1. Install `uv`.
2. Register the server: `codex mcp add blender -- uvx blender-mcp` (verify the exact package name in the repo README).
3. Download `addon.py` from the repo and install it in Blender under Preferences > Add-ons.
4. In Blender's sidebar, open the BlenderMCP tab and click connect (default port 9876).
5. Start the Blender side first, then the client. Test with a trivial command like adding a cube.

Gotchas: the client may not find `uvx` because of a limited PATH, so use the absolute path if needed. Run only one instance of the server. The MCP executes arbitrary Python inside Blender, so save the file or work on a copy.

Requirements: Blender 3.0+, Python 3.10+, uv.

## 7. Later option: full working hourglass

A transparent-top-and-bottom grooved hourglass is a stronger shot but a bigger build: two chambers, a neck, far more grains, and refraction through glass (fake it with thin glass). Real sand does not swirl, it forms an inverted cone, so a tangential force or slow glass rotation would be needed to keep the spiral look. Do this only after the top-down view looks right. Grain look, colors, and hand timing carry over.

## 8. Recommended order of work

1. Browser prototype: sand field, colored numerals, swirl and drain on the 60s timeline, placeholder hands driven by real time.
2. Tune the look: grain size, colors, streak elongation, center falloff, drain wave timing.
3. Add the sketched arms as cutout planes and the pop and drop disturbance near the hand tips.
4. Optional: ping-pong disturbance texture for persistent grooves.
5. Optional: Blender look-dev or hero render via MCP, then the hourglass variant.
6. Package for the watch face target (live GPU version in the watch's own engine).

## 9. Open questions

- Keep the sketched hand linework in the final look, or use it only as pose reference for 3D hands?
- Final watch platform (affects the engine and grain budget)?
- Do persistent grooves matter, or is a brief disturbance at pop and drop enough?
- Are digits shown as the full 1-12 dial only, or should a digital time readout also form from grains later?
