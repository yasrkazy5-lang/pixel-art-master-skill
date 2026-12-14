# Pixel Art Master Skill

**Version:** 1.4  
**Updated:** 2026-12-13  
**Purpose:** A reusable skill for creating production-ready Pixel Art assets for websites, mobile apps, and games.

## 1. Core learning principles

- Progress from beginner foundations to intermediate and advanced work; do not skip fundamentals.
- Practice is more important than passive viewing. Recreate techniques independently and test them in real projects.
- Start with a small canvas and a readable silhouette. Add flat colors, shadows, highlights, then only useful details.
- Keep a record of the source and whether a technique was learned from transcript, visual analysis, or hands-on testing.

## 2. Tools and canvas setup

### Recommended tools
- **Piskel:** free browser-based editor suitable for learning, layers, frame animation, onion skinning, PNG/GIF/sprite-sheet export.
- **Aseprite:** advanced pixel-art workflow for sprites, palettes, animation, and export.
- **Photoshop:** usable when configured carefully, but not necessary to buy specifically for pixel art.
- **Pixel Edit:** useful for tile-oriented workflows; check current pricing before purchase.

### Canvas and drawing rules
- Begin with 16×16 or 32×32 for small assets; choose dimensions based on intended display size and detail.
- Use hard-edged pencil tools and 1-pixel control for fine work.
- Avoid accidental anti-aliasing and soft brushes when crisp pixel edges are required.
- Keep layers organized: sketch, outline, base colors, shadows, highlights, effects, and separate animation frames.
- Export transparent assets as PNG; export sprite sheets with documented frame order and dimensions.

## 3. Pixel construction fundamentals

### Silhouette and shape
1. Define the asset's purpose and target size.
2. Draw a clear silhouette before internal details.
3. Check readability at native size.
4. Use deliberate pixel clusters rather than isolated noise.
5. Keep outline thickness and pixel scale consistent across an asset set.

### Lines and curves
- Use consistent step patterns for diagonals and curves.
- Avoid unintended jaggies, uneven clusters, and doubled pixels.
- Clean edges pixel by pixel; do not rely on automatic smoothing.
- Test line patterns at 1:1 and 2:1 step ratios.

### Color and shading
- Plan a limited palette; 4–6 colors can be a useful starting constraint, not a universal limit.
- Understand Hue, Saturation, and Value separately.
- Use hue shifting rather than simply mixing black into every shadow.
- Establish one clear light direction and apply it consistently.
- Use shadows to describe volume and material, not as a decorative dark border.
- Avoid pillow shading, excessive banding, random noise, and unnecessary anti-aliasing.
- Materials need distinct value behavior: metal often uses sharp contrast; wood uses directional grain; glass uses restrained internal tones and crisp highlights.

## 4. Planning with SPECC

Before drawing, define:

- **Size:** canvas dimensions, pixel scale, and actual display size.
- **Perspective:** front, side, top-down, isometric, or another consistent viewpoint.
- **Color & Light:** palette, light source, shadows, highlights, and environmental color.
- **Composition:** focal point, balance, mood, and what the viewer must understand first.

Do not mix perspective, lighting direction, pixel scale, or outline rules unintentionally.

## 5. Tiles and environments

- Choose tile dimensions based on the game world, character scale, detail level, and collision geometry.
- Test seamless tiles by repeating them horizontally and vertically; inspect the joins in a real tilemap.
- Keep walkable and non-walkable surfaces visually distinguishable.
- Separate tiles, background layers, props, and characters into logical groups.
- Use modular variations without breaking the grid.
- Build environment mockups to check cohesion and avoid over-decoration.
- For isometric scenes, choose a consistent projection (common working ratios include 1:1 and 2:1) and build a matching grid.
- Keep wall/floor thickness and object placement consistent with the isometric grid so props do not appear to float or sink.
- Apply top, left, and right plane lighting consistently.

## 6. Character animation

### Walk cycle
Four key poses:
1. **Contact:** foot touches the ground.
2. **Down:** body lowers as weight settles.
3. **Passing:** one foot passes the other.
4. **Up:** body rises before the next contact.

A fuller walk cycle commonly uses eight frames by repeating the four poses for the opposite leg. Simpler low-resolution characters may use fewer frames if the motion remains readable.

### Run cycle
- Exaggerate limb extension compared with walking.
- A brief full-body airborne pose can communicate speed.
- A slight forward torso lean can strengthen the sense of momentum.
- Use onion skinning to compare adjacent frames.
- Set and test frame timing at actual gameplay speed.

### Attack and effects
- Choose anticipation and recovery according to the responsiveness and style of the game.
- Motion trails can be curved, formed from repeated silhouettes, or built from sharp directional streaks.
- Reduce or fade the trail across subsequent frames.
- Leave enough canvas space for weapons and effects.
- Set pivots intentionally; a character pivot is often near the feet for stable ground contact.

## 7. Pixel-art UI: UX before decoration

Pixel styling does not replace interface usability.

- Understand the user's task and navigation flow before styling controls.
- Common components include text fields, checkboxes, radio buttons, tabs, buttons, sliders, dropdowns, menus, panels, and status indicators.
- Use clear labels, affordances, spacing, grouping, and visual hierarchy.
- Define control states: default, hover (where supported), pressed, focused/selected, disabled, and loading.
- Provide visible feedback after actions.
- Design for the actual input method: mouse, touch, keyboard, or gamepad.
- Keep essential interface text as real text whenever possible; do not rasterize important labels that need localization, scaling, accessibility, or selection.
- Ensure adequate touch targets around small pixel icons.
- Do not rely on color alone to communicate status.

## 8. Platform-specific production

### Websites
Possible assets: navigation icons, service icons, badges, decorative backgrounds, separators, hero illustrations, category art, and store icons.

- Test icons at their real CSS display size and on light/dark backgrounds.
- Keep important text and interactive controls as real web elements.
- Provide responsive asset variants when necessary.
- Preserve crisp edges when scaling; use nearest-neighbor/point sampling for pixel-art enlargement.

### Mobile apps
Possible assets: app icons, splash illustrations, onboarding art, navigation icons, empty states, badges, dialogs, and status illustrations.

- Account for screen density and export sizes.
- Test small and large screens, portrait/landscape where supported.
- Keep buttons and controls genuinely interactive; artwork is not a substitute for controls.
- Preserve legibility, contrast, and touch target size.

### Games
Possible assets: characters, NPCs, enemies, items, weapons, HUD, menus, tilesets, backgrounds, props, VFX, and sprite sheets.

- Decide perspective, tile dimensions, character scale, and collision readability before producing a full set.
- Test assets in the actual engine, not only in the art editor.
- Check atlas padding, texture sampling, pivots, camera alignment, and frame timing.
- Use nearest-neighbor sampling; inspect for texture bleed and pixel jitter.
- Document sprite-sheet frame order, dimensions, and timing.

## 9. Engine integration and export QA

- Organize source files, exports, atlases, tilesets, and independent sprites with predictable names.
- Understand the distinction between a tileset, texture atlas, and sprite sheet.
- Add adequate atlas padding to prevent neighboring pixels bleeding into sprites.
- Use nearest-neighbor scaling for crisp pixel art.
- Check even/odd sprite dimensions and camera alignment to prevent jitter.
- Test pivots and collision alignment in-engine.
- Verify animation timing at real gameplay speed.
- Deliver source files when available, transparent PNGs, sprite sheets, dimensions, palette notes, frame order, timing, and preview images.

## 10. Common failure modes

- Inconsistent pixel scale, outline thickness, perspective, or lighting.
- Detail added before the silhouette and value structure are readable.
- Random isolated pixels, noisy textures, jagged curves, or excessive banding.
- Smoothing filters that blur pixel edges.
- Tiles that look walkable when they are not, or seams that appear when repeated.
- UI designed only for mouse hover despite touch/gamepad requirements.
- Critical text baked into raster images.
- Assets evaluated only in the editor and not in the final product.
- Unverified claims that assets were integrated or tested.

## 11. Standard workflow for every new request

1. Identify whether the target is a website, app, game, or standalone asset.
2. Define the asset's function, placement, display size, and input context.
3. Establish pixel scale, canvas dimensions, perspective, palette, light direction, and composition.
4. Create a silhouette and test readability.
5. Add base colors, shadows, highlights, and purposeful detail.
6. Create required UI states or animation frames.
7. Inspect at native size and on relevant backgrounds.
8. Export in the correct format and dimensions.
9. Integrate into the target project and test where access is available.
10. Clearly report what was tested and what remains unverified.

## 12. Practical exercises

- Draw clean horizontal, vertical, diagonal, and curved lines.
- Make a 16×16 icon using a limited palette.
- Shade a cube, sphere, and cylinder with one consistent light source.
- Create wood, metal, and glass material samples.
- Make a seamless 16×16 grass or stone tile and test repetition.
- Create a four-pose walk cycle and expand it to eight frames.
- Draw a simple attack animation with a fading motion trail.
- Design a button with default, hover, pressed, focused, and disabled states.
- Build a small mock interface and test it at phone and desktop sizes.
- Import a sprite sheet into a game engine and verify pivot, sampling, and timing.

## 13. Study sources and evidence

### Mislav — Pixel Art Master Course
- Part 1: https://youtu.be/5L6B0TOuqCA
- Part 2: https://www.youtube.com/watch?v=Pd1AoZkyk-c
- Part 3: https://www.youtube.com/watch?v=KfqJXGNIy3Q

### AdamCYounis
- Intro to Game UI: https://www.youtube.com/watch?v=o3VHJ7g7M08
- Working with Game Engines: https://www.youtube.com/watch?v=p0UZ-7Pg4qI

### Additional references
- Pixel Art School: https://pixelart.school/learn
- Pixel Art learning roadmap: https://pixelart.school/learn/how-to-learn-pixel-art
- SPECC planning: https://pixelart.school/learn/pixel-art-specc
- Pixel art terms and common mistakes: https://pixelart.school/learn/pixel-art-terms
- Pixel art game UI: https://pixelart.school/learn/pixel-art-game-ui
- Piskel: https://www.piskelapp.com/

### Study coverage and limitations
- Full transcripts were extracted and reviewed for all five videos listed above.
- Visual analysis was performed for Mislav Part 1, Mislav Part 3, AdamCYounis Intro to Game UI, and AdamCYounis Working with Game Engines.
- Mislav Part 2 was transcript-only because its duration exceeded the visual-analysis limit. Do not describe Part 2 as visually watched.
- The 100-credit study budget was used with the user's approval. No further credits should be spent without new approval.
- Reading a source or transcript is not the same as completing hands-on practice. Mark a technique as practically verified only after actually creating and testing it.


## 14. Expanded production playbook (v1.0)

This section turns the foundations into repeatable production procedures. Treat numeric sizes and frame counts as starting points, not universal laws. The target platform, visual style, and readability tests decide the final values.

### 14.1 Project brief and art direction

Before producing assets, create a one-page art brief containing:

- Product type: game, website, mobile app, icon set, animation, or illustration.
- Audience, genre, mood, and intended use.
- Target display resolution and the smallest real display size.
- Pixel scale, base canvas, grid/tile size, projection, and camera.
- Palette rules, outline policy, light direction, material language, and contrast hierarchy.
- Required assets, animation states, variants, file formats, and delivery deadline.
- Technical constraints: engine/editor, input method, memory/performance, localization, accessibility, and transparency.

Create a small style bible before a large asset batch: one sample character, one prop, one environment tile, one UI panel, a palette sheet, and examples of line/outline rules. Do not silently change the style midway.

### 14.2 Advanced pixel construction and cleanup

Use these checks during drawing:

- **Pixel clusters:** group pixels into intentional shapes; remove isolated pixels unless they communicate a deliberate sparkle, particle, or texture.
- **Line rhythm:** inspect horizontal/vertical runs and diagonal slopes. Curves should change run lengths gradually.
- **Jaggies:** identify irregular stair-steps that break a contour; fix the run pattern rather than applying blur.
- **Banding:** avoid shading bands that trace the outline in parallel. Offset clusters to describe the form.
- **Dithering:** use deliberate patterns for texture or transitions; control density and pattern scale. Do not use it as a substitute for a good value structure.
- **Anti-aliasing:** add intermediate colors selectively inside forms. Avoid uncontrolled smoothing on silhouettes or across transparent edges.
- **Outlines:** choose full, selective, or no outline intentionally. Keep outline thickness consistent with sprite scale and contrast.
- **Negative space:** check holes, gaps, limbs, handles, and spaces between adjacent forms at native size.
- **Pixel scale:** avoid mixing different apparent pixel sizes in one asset set unless the style intentionally calls for it.

Cleanup pass: inspect at 1×, 2×, and high zoom; remove stray pixels; check corners and transparent edges; flip the canvas horizontally; view in grayscale; and test against both light and dark backgrounds.

### 14.3 Palette design and material rendering

Build palettes by value groups first, hue second:

1. Define the darkest useful shadow, middle values, and brightest highlight.
2. Build a ramp of roughly 3–5 steps per material as a starting point.
3. Shift hue across the ramp where appropriate: cooler/darker shadows and warmer/lighter highlights are common, but environmental lighting can reverse or alter this.
4. Share colors between ramps to unify the scene.
5. Reserve the strongest saturation and contrast for focal points and gameplay-critical elements.
6. Test the image in grayscale and at actual display size.

Material cues:
- Metal: sharp value changes, small bright highlights, controlled reflections.
- Wood: directional grain and broad value planes; avoid random noise.
- Stone: large structural planes first, sparse texture second.
- Cloth: folds follow tension and gravity; avoid outlining every fold.
- Glass/ice: sparse crisp highlights, transparency cues, and controlled cool shifts.
- Skin: broad readable planes; avoid over-shading tiny faces.
- Foliage: cluster masses and varied silhouettes before individual leaves.
- Water: horizontal rhythm, reflected light, ripples, and coherent animation.
- Fire: silhouette and motion first; use a clear bright core and darker outer structure appropriate to the palette.

### 14.4 Character and creature design system

For each character, define a model sheet with:

- Front/side/back or required directional views.
- Silhouette, height in pixels, head/body ratio, limb thickness, and pivot/foot baseline.
- Palette ramps, outline thickness, facial pixel language, costume and equipment shapes.
- Distinctive identifiers that survive at native size.
- Idle, walk, run, jump/fall, attack, hit, hurt, death, interaction, and emote states as required.

Production order:
1. Draw a one-color silhouette.
2. Test recognition at actual game scale and against busy backgrounds.
3. Establish large masses and negative spaces.
4. Add a limited palette and face/identity features.
5. Create a neutral pose and turnarounds before animation.
6. Reuse the same pixel scale, palette, and anatomy across all directions.
7. Test variants (team, rarity, costume, damage) without losing identity.

Do not mirror a sprite automatically when the opposite direction changes lighting, weapon placement, asymmetrical clothing, or anatomy. Mirroring is acceptable only when the design and game camera support it.

### 14.5 Animation and sprite-sheet production

Plan an animation matrix before drawing. For each animation record: name/tag, direction, frame count, frame dimensions, frame duration, loop behavior, pivot, and events.

Animation principles:
- Use key poses first, then add only the in-betweens needed for readable motion.
- Check arcs, spacing, weight, anticipation, follow-through, and recovery.
- Keep the feet/pivot stable when the character should remain grounded.
- Use onion skinning to detect unintended jitter and shape drift.
- Animate secondary motion (hair, cloth, accessories) after the main body reads.
- Set frame durations deliberately; equal frame timing is not mandatory.
- Preview at the intended game speed and at native display size.

Common production sets:
- Idle: subtle breathing or secondary motion, loop without a visible jump.
- Walk: contact, down, passing, up; adapt frame count to style and speed.
- Run: stronger extension, compression, and possible airborne pose.
- Jump: anticipation, launch, apex, fall, landing.
- Attack: anticipation, active frames, impact, follow-through, recovery.
- Hit/death: clear readable pose changes; avoid excessive screen clutter.

Sprite-sheet rules:
- Lock cell width/height and frame order before export.
- Keep a consistent pivot/foot baseline across frames.
- Leave padding where the engine or atlas workflow requires it.
- Prevent adjacent frames from bleeding into each other.
- Use transparent PNG for the sheet; keep editable source files and animation tags.
- Include a frame map or metadata: frame index, tag, duration, pivot, and event notes.
- Re-import the exported sheet and verify frame slicing and playback; do not trust the preview alone.

### 14.6 Tilesets, maps, and world-building

World production sequence:
1. Choose camera/projection (side, top-down, 3/4, isometric) and tile grid.
2. Set character height and collision footprint relative to tiles.
3. Create a quiet, seamless base tile for each terrain.
4. Build edges, outer corners, inner corners, transitions, cliffs, walls, and platform caps.
5. Add a small number of variants and decorative overlays to reduce repetition.
6. Create a stress-test map containing narrow strips, holes, corners, islands, and mixed terrain.
7. Build a representative scene with props, foreground, background, and gameplay paths.
8. Check collision/readability and visual hierarchy in the engine.

Autotile set sizes depend on the system: common approaches include 13-tile minimal transition sets, 16-corner sets, and 47-tile blob sets. Confirm the exact terrain bitmask/order expected by the target editor before drawing/exporting.

World cohesion:
- Reuse a shared palette and consistent light direction.
- Separate foreground, playable ground, props, background, and atmospheric layers.
- Vary silhouettes and value masses to avoid wallpaper repetition.
- Keep gameplay paths and hazards readable before adding decoration.
- Use parallax only when it improves depth; keep layer speeds and camera behavior documented.
- For isometric scenes, lock the projection/grid and place all objects on it; keep top/left/right plane shading consistent.
- For interiors, define wall/floor thickness, occlusion, and object footprints so props do not float or sink.

### 14.7 Backgrounds, composition, and atmosphere

- Define the focal point and viewing path before drawing details.
- Use foreground/midground/background value separation.
- Keep background contrast and saturation lower when the character or interface must dominate.
- Design silhouettes that remain readable when reduced.
- Use atmospheric perspective carefully: distant forms often have lower contrast and shifted color.
- For parallax, separate layers by depth and test their movement at the actual camera speed.
- Weather and time-of-day variants should change light, palette, and effects coherently rather than applying a simple tint.
- Avoid placing high-detail texture behind important UI or text.

### 14.8 Visual effects (VFX)

For each effect, define its gameplay meaning, origin, direction, duration, screen coverage, palette, and layering order.

Common effect families:
- Impact: contact spark, hit flash, debris, recoil cue.
- Slash/projectile: anticipation, travel, impact, dissipating trail.
- Fire/explosion: expanding silhouette, bright core, debris/smoke, fade.
- Water: splash, droplets, ripple, settling.
- Electricity/magic: branching path, glow-like bright clusters, pulse, dissipate.
- Smoke/dust: expansion, drift, breakup, fade.
- Environment: rain, snow, wind-blown leaves, ambient particles.

VFX QA:
- Keep the effect readable against the expected scene.
- Avoid covering essential UI or the player's target.
- Align pivot/origin with the hit point or emitter.
- Check loop seams and timing.
- Use distinct shapes and timing for different gameplay meanings.
- Remove stray pixels and palette mismatches; combine effects only when the visual hierarchy remains clear.

### 14.9 Pixel-art UI systems for games, apps, and websites

Treat the interface as a complete system, not a collection of unrelated panels.

Plan:
- Information architecture and user tasks.
- Layout grid, spacing scale, typography scale, icon grid, panel borders, corner language, and palette tokens.
- Component states: default, hover, pressed, focused, selected, disabled, loading, success, warning, and error where relevant.
- Input modes: mouse, keyboard, touch, and gamepad.
- Responsive breakpoints and safe areas.
- Contrast, localization, readable text, and accessibility.

Common component inventory:
- Navigation, tabs, buttons, icon buttons, toggles, checkboxes, radio controls, sliders, dropdowns, text inputs.
- Dialogs, tooltips, notifications, inventory slots, cards, lists, progress bars, health/mana bars, maps, scoreboards, HUD, shop, settings, and onboarding.
- Empty, loading, error, confirmation, and success states.

Rules:
- Keep functional text as actual text whenever possible; use pixel-art frames/icons around it rather than baking every label into a bitmap.
- Use pixel fonts only when legible at the intended size; test numerals, punctuation, Arabic/Latin scripts, and localization.
- Provide clear focus/selection indication without relying on hover alone.
- On touch devices, make hit areas larger than the visible pixel icon.
- Keep a consistent spacing and border system; do not enlarge panels until they crowd gameplay.
- Test the UI at real device sizes and aspect ratios, not only in a design canvas.
- Provide scalable variants or integer scaling for pixel-art assets; don't stretch pixel artwork non-uniformly.

### 14.10 Web and app implementation considerations

- Keep layout, typography, and interaction in native HTML/CSS or native app components; use pixel art as assets and decoration, not as a replacement for functional controls.
- Use image-rendering strategies that preserve hard edges when scaling pixel assets; verify in actual browsers and device densities.
- Supply transparent PNG or SVG only when vector output is appropriate; pixel-art sprites are usually raster assets.
- Export multiple density/size variants when required, but preserve the same pixel grid and avoid fractional scaling.
- Test light/dark themes, text contrast, keyboard navigation, touch targets, and reduced-motion preferences.
- For animated decorative assets, provide pause/reduced-motion behavior when they could distract or affect accessibility.

### 14.11 Engine and editor integration

General pixel-art import principles:
- Use nearest-neighbor/point sampling for pixel sprites.
- Disable lossy compression and unnecessary mipmaps for crisp 2D pixel art.
- Prefer integer scaling and whole-pixel camera movement; fractional scaling or subpixel camera positions can cause uneven pixels/jitter.
- Check texture atlas padding/extrusion and transparent edges to prevent bleeding.
- Validate pivot, slicing, frame order, animation duration, and collision footprint in the target engine.

Engine-specific starting checks (verify against the installed version):
- Godot: texture filter set to Nearest; inspect project defaults and per-node overrides; configure integer viewport scaling when required; verify SpriteFrames/TileSet terrain setup.
- Unity: Sprite Filter Mode Point, Compression None, Pixels Per Unit consistent with the art scale; use Sprite Editor slicing and Pixel Perfect Camera where appropriate.
- GameMaker: disable texture interpolation for pixel art; verify sprite strip/grid slicing and camera/view scaling.
- Roblox: use ImageLabel/ImageButton assets at deliberate integer-like display scales where possible; inspect device scaling, UI constraints, aspect ratio, and image resampling. Keep text and interactive controls native to Roblox UI. Test on phone and desktop.
- Web: use nearest-neighbor image rendering where suitable; inspect CSS sizing and browser scaling at real DPR values.

Never assume a setting is universal across engine versions. Verify current documentation and the actual project configuration.

### 14.12 Reference image analysis and style matching

When a user supplies a reference:
1. Identify the intended subject and requested changes.
2. Measure apparent pixel scale, canvas ratio, outline style, palette size, contrast, lighting, perspective, cluster density, and detail level.
3. Separate essential identity features from incidental details.
4. Build a small style sheet and palette swatches.
5. Produce a rough silhouette/blockout and compare before polishing.
6. Check the result at native size and against the reference.
7. Record what was matched and what was intentionally changed.

Do not claim exact reconstruction if the reference is unclear, cropped, compressed, or inaccessible. Ask for a clearer image only when missing information materially blocks the task. Do not copy another artist's signature or watermark as part of the asset.

### 14.13 Quality assurance and delivery checklist

Before delivery, inspect:

**Visual**
- Silhouette and focal point readable at actual size.
- Consistent pixel scale, palette, outline, perspective, and lighting.
- No accidental stray pixels, jaggies, banding, texture noise, or unwanted blur.
- Materials and negative spaces remain distinct.
- Asset works on intended backgrounds.

**Animation**
- No unintended jitter, popping, or loop discontinuity.
- Pivot and baseline remain consistent.
- Timing, anticipation, impact, and recovery are appropriate.
- All frames are in the correct order and tags are correct.

**Technical**
- Correct dimensions, color mode, transparency, format, and naming.
- Sprite sheet grid, padding, metadata, and frame order verified.
- Correct sampling/compression settings.
- Imported and tested in the target project when access exists.

**Product**
- UI states and input methods are covered.
- Phone/desktop or target device layouts are tested.
- Text is legible and localization-ready.
- Gameplay-critical information is not obscured.

Report honestly: distinguish created, exported, imported, and tested. If engine access is unavailable, state that integration remains unverified.

### 14.14 Standard deliverable package

For a single asset: source file (if available), transparent PNG, dimensions, palette, and intended display size.

For animation: source file, preview GIF/video, PNG sprite sheet, frame dimensions, frame order/tags, frame timing, pivot, and loop notes.

For a tileset: source file, tileset PNG, tile dimensions, terrain/autotile mapping, palette, and a stress-test map screenshot.

For UI: asset exports, component/state sheet, layout measurements, typography notes, responsive variants, and a list of functional elements that must remain native controls.

For a complete game art pack: art brief, style bible, palette, asset inventory, source files, exports, engine import notes, QA report, and known limitations.

### 14.15 Practical validation projects

Do not mark the skill as production-validated merely because a tutorial was read. Validate with small projects:

1. **Icon pack:** 12 icons sharing a palette, outline, grid, and visual weight.
2. **Character pack:** one hero with idle, walk, run, jump, attack, and hit animations in at least two directions.
3. **Environment pack:** one terrain with seamless base, edges/corners, variants, props, and a stress-test map.
4. **VFX pack:** impact, slash, projectile, fire, water, and smoke effects with preview and frame metadata.
5. **UI pack:** one complete responsive menu/HUD with all interaction states and phone/desktop tests.
6. **Engine integration:** import the assets into one selected engine and verify sampling, slicing, pivots, timing, and camera scaling.

For each project, keep a test log: target, expected result, actual result, defects found, fixes, and remaining limitations.

### 14.16 Evidence and confidence labels

Every technique should be tagged internally as one of:
- **Reference-supported:** found in a credible guide or official documentation.
- **Cross-checked:** supported by more than one independent source.
- **Practically tested:** reproduced and checked in an editor or target project.
- **Version-sensitive:** may change with editor/engine/browser versions; verify before use.

Do not promote a technique to Practically tested without a real test. Prefer official documentation for software behavior and established artist tutorials for craft techniques. Treat AI-generated tutorials and unverified blog claims as leads, not final authority.

## 15. Expanded references

### Pixel art craft and learning
- Lospec tutorial library (586+ tutorials; tags include lines, colors, shading, animation, tiles, isometric, backgrounds, and more): https://lospec.com/pixel-art-tutorials/
- Pixel Art Drawing — line runs, curves, clusters, banding, dithering, anti-aliasing, hue shifting: https://pixelartdrawing.com/learn/pixel-art-drawing-techniques/
- PixeMaker — pixel art fundamentals: https://www.pixemaker.com/guides
- PixeMaker — palette and value design: https://www.pixemaker.com/how-to-make-a-pixel-art-color-palette
- Wayline — palette and hue shifting: https://www.wayline.io/learn/pixel-art/2
- Saultoons — walk cycle tutorial: https://www.youtube.com/watch?v=7T6yOk5n-zk

### Tilesets and world building
- PixeMaker — seamless tiles and autotiling: https://pixemaker.com/how-to-make-a-pixel-art-tileset
- Spritefy — terrain edges, corners, autotiling: https://spritefy.com/blog/seamless-pixel-art-tilesets
- Spriteria — editor guide and terrain sets: https://spriteria.app/en/guide/

### Animation, sprite sheets, and software
- Aseprite official documentation: https://aseprite.org/docs
- Aseprite animation: https://aseprite.org/docs/animation/
- Aseprite sprite sheets: https://aseprite.org/docs/sprite-sheet/
- Aseprite export: https://aseprite.org/docs/exporting/
- Aseprite CLI: https://aseprite.org/docs/cli/

### Game production and engine integration
- Pixor — pixel art for games and engine import: https://pixor.art/learn/pixel-art-for-games/
- Godot documentation: https://docs.godotengine.org/
- Unity 2D documentation: https://docs.unity3d.com/Manual/Unity2D.html
- Roblox Creator Documentation: https://create.roblox.com/docs

### VFX
- PixelLab — animated pixel-art VFX workflow: https://www.youtube.com/watch?v=t8FIMv-8QpI

### Notes on source quality
- Official editor/engine documentation is the authority for version-specific software behavior.
- Artist tutorials and community libraries are useful for craft methods, but individual techniques should be tested against the target style.
- Commercial editor guides can still be useful for general principles; do not assume their product-specific steps apply to another editor.
- Sources are starting references, not a claim that every page has been exhaustively read or every technique practically tested.

## 16. Version history

- **v0.2:** Foundations, tools, Photoshop setup, layers, walk/run/attack animation.
- **v0.3:** Expanded scope to websites, apps, and games; added SPECC planning, pixel quality, UI, export, and delivery guidance.
- **v0.4:** Added further workflow and learning notes.
- **v0.5:** Consolidated the existing skill with structured study notes from Mislav Parts 1–3 and AdamCYounis UI/engine videos, plus a unified cross-platform production workflow.
- **v1.0:** Added end-to-end production playbooks for advanced drawing cleanup, palettes/materials, character systems, animation/sprite sheets, tilesets/world-building, backgrounds, VFX, complete UI systems, web/app/engine integration, reference analysis, QA, delivery packages, and practical validation projects; expanded source bibliography.
- **v1.1:** Added advanced artist-level studies for form, perspective, animation craft, asset-library planning, critique, and source evaluation.
- **v1.2:** Added measurable hands-on benchmark suite, pass/rework thresholds, regression tests, and an agent-hook integration design with safety gates.
- **v1.3:** Added a structured mastery curriculum, reusable task prompts, project-memory protocol, adversarial QA, and framework-specific hook guidance grounded in current official documentation.
- **v1.4:** Added a style-generation system, style families and presets, mood-to-visual translation, controlled style fusion, cross-asset style locking, and style exploration/selection tests.


## 17. Deep-dive research expansion (2026-12-13)

This research pass expands the skill beyond the first production playbook. These notes are reference-supported unless explicitly marked as tested; no hands-on engine test is implied.

### 17.1 Pixel-art fundamentals as a visual language
- Pixel art is not merely a small image enlarged with nearest-neighbor filtering. The artist deliberately controls pixel placement, clusters, edges, value grouping, and shape readability.
- Judge an asset at native size first. High zoom is for cleanup, not for deciding whether the image works.
- Design with a deliberate pixel grid. Avoid mixing pixel scales accidentally; if a higher-resolution detail is required, make the change intentional and consistent.
- Build form from large masses to small clusters. The silhouette and value grouping should communicate the subject before texture is added.
- Treat each isolated pixel as a decision: it should clarify shape, material, motion, or focal emphasis.

### 17.2 Edge control, clusters, and common defects
- **Pixel clusters:** organize adjacent pixels into coherent regions. Cluster shape is often more important than the total number of colors.
- **Doubles:** repeated or irregular stair-step patterns can make curves appear lumpy; inspect the contour's run lengths and correct the rhythm.
- **Jaggies:** uneven edge steps that distract from the intended curve or diagonal. Fix the edge pattern rather than blurring it.
- **Banding:** parallel rows of similarly shaped clusters can flatten a form. Break the alignment and use clusters that follow volume.
- **Pillow shading:** shading that follows the outline concentrically without a real light source. Replace it with planes that obey a defined light direction.
- **Noisy texture:** too many isolated pixels compete with the silhouette. Reduce noise and reserve detail for material cues.
- **Selective outlining:** vary outline presence or color to separate lit edges, shadow edges, and overlapping forms; apply consistently across the asset family.
- **Dithering:** use patterned transitions for texture or limited palettes, but control pattern size, density, and direction. Avoid automatic checkerboarding everywhere.
- **Anti-aliasing:** manually place intermediate colors only where they improve a curve or edge. Avoid softening the whole sprite or contaminating transparent borders.

### 17.3 Palette construction and color relationships
- Establish value readability before optimizing hue. A sprite that fails in grayscale usually needs stronger value grouping.
- Build ramps by material and lighting role; share selected colors between ramps to keep an asset set cohesive.
- Hue shifting is a design option, not a fixed law: shadows may move cooler and highlights warmer, but the environment and light source determine the correct direction.
- Control saturation as well as brightness. Reserve high saturation for focal elements and gameplay-critical cues.
- For a scene, define global ambient color, direct light, bounce light, and shadow color so characters, props, and tiles feel part of one world.
- Create palette variants only after the base palette works. For day/night, weather, damage, or rarity variants, preserve material identity and contrast hierarchy.

### 17.4 Animation analysis and timing
- Analyze motion in terms of pose, spacing, timing, silhouette, and weight—not just frame count.
- Use strong key poses first; add in-betweens only when they improve the action.
- Use anticipation to prepare the viewer, a clear active/contact pose to communicate the action, and follow-through/recovery to sell weight.
- Sub-pixel animation can suggest movement smaller than one pixel by shifting clusters or alternating shapes; use carefully because it can create shimmer at low resolutions.
- Smear frames and motion trails are stylized tools for fast actions. Preserve the direction and readable silhouette.
- For loops, compare the final frame to the first and inspect the transition at actual playback speed.
- For VFX and attacks, identify the gameplay event: wind-up, launch, travel, hit, reaction, and dissipation may need distinct timings.

### 17.5 Effects design recipes
Use these as construction logic, not as fixed templates:
- **Fire:** establish the outer silhouette and upward motion; animate changing tongues and a bright inner region; vary the contour so it does not look like a static zigzag.
- **Explosion:** begin with a compact flash, expand into an irregular mass, add debris/sparks, then separate and fade smoke.
- **Smoke:** use expanding soft-edged clusters, drifting motion, and gradual breakup; keep the silhouette distinct from the background.
- **Water splash:** show a contact point, upward arcs/droplets, a spread or crown, then falling droplets and settling ripples.
- **Electricity:** use branching, angular paths and irregular pulses; avoid a uniform repeating zigzag.
- **Magic/projectile:** make origin, direction, travel, impact, and disappearance clear; coordinate color and shape with gameplay meaning.
- **Dust/impact:** use a brief high-contrast burst, directional particles, and a quick fade; avoid obscuring the target for too long.
- **Loop test:** check first/last frame continuity, pivot/origin, transparency, and playback over the real game background.

### 17.6 Tile topology and map stress testing
- Do not draw only a pretty isolated tile. Build the transition system: center, edges, outer corners, inner corners, cliffs, caps, and terrain transitions.
- Verify the exact autotile bitmask and tile ordering expected by the target engine/editor; a visually correct set can still import incorrectly.
- Test repeated patterns over a large area to reveal obvious rhythm, seams, and overused variants.
- Stress-test narrow paths, concave/convex corners, holes, islands, mixed terrain, and collision boundaries.
- Use overlay props and decals sparingly; they should not conceal collision cues or create false walkable surfaces.
- For isometric assets, validate the footprint and contact shadow on the grid; a prop's visual center is not necessarily its ground contact point.

### 17.7 Sprite-sheet and atlas engineering
- Distinguish a **sprite sheet** (frames arranged for animation), a **texture atlas** (many independent sprites packed together), and a **tileset** (grid-based terrain/level pieces).
- Keep frame cell dimensions stable when using grid slicing. If frames vary, use explicit metadata or individual frame rectangles.
- Keep consistent pivots, baseline, and origin across animation frames.
- Use transparent PNG for lossless pixel-art exports. Avoid JPEG for sprites with sharp edges or transparency.
- Use nearest-neighbor/point filtering and integer display scaling when crisp pixels are required.
- Texture bleeding can occur when sampling reaches neighboring atlas regions. Depending on the engine/packer, use padding or edge extrusion, correct slicing metadata, and whole-pixel positioning.
- Verify import settings in the actual engine version. Do not assume a setting from one editor or engine applies unchanged to another.
- Keep source artwork and exported runtime assets separate; never overwrite editable source with a flattened export.

### 17.8 UI system design and usability checks
- Begin with user tasks and information hierarchy, then build a component library and visual skin.
- Define tokens for spacing, borders, panel fills, typography, icon dimensions, and state colors.
- Every interactive control needs a visible state model; keyboard/gamepad focus and touch feedback matter even when hover is unavailable.
- Pixel fonts must be tested for actual reading, not just aesthetic fit. Check numbers, punctuation, mixed scripts, and localization.
- Keep important labels as real text where the platform supports it; use pixel art for frames, icons, decorative elements, and illustrations.
- Test the interface at smallest supported screen size, different aspect ratios, safe areas, light/dark backgrounds, and actual touch targets.
- Avoid UI motion that blocks play or causes distraction; support reduced motion where appropriate.

### 17.9 Reference study method
For every new tutorial or article:
1. Record author, title, URL, publication/update date if available, and topic.
2. Separate directly demonstrated facts from the author's opinions or style choices.
3. Extract a small number of actionable rules, not a long paraphrase.
4. Compare the rules against at least one other credible source for important technical claims.
5. Label claims as reference-supported, cross-checked, practically tested, or version-sensitive.
6. Add a practice exercise that would reveal whether the rule is understood.
7. Keep source-specific settings separate from general art principles.

### 17.10 Research references added in this pass
- Lospec advanced tutorial index and topic tags (lines, color, animation, character, shading, tiles, isometric, dithering, backgrounds): https://lospec.com/pixel-art-tutorials/advanced
- Lospec animation tutorials and examples (walk cycle, fabric/flags, motion blur, idle, glitch, explosions, fluids): https://lospec.com/pixel-art-tutorials/animation
- Pixel Art School learning roadmap (workflow, nature, industrial materials, sprites, tiles, perspective, mockups, animation): https://pixelart.school/learn/how-to-learn-pixel-art
- Pixel Art School lesson index and practice trainers: https://pixelart.school/learn
- Pixelbolt VFX guides (fire, explosion, smoke, water, slime, magic; editable browser recipes and sprite-sheet/atlas/GIF export): https://skulitom.github.io/Pixelbolt/guides/
- Pixelbolt effects gallery (100 recipes spanning particles, liquids, motion, tilesets, scenes, and more): https://skulitom.github.io/Pixelbolt/gallery/
- Pixor game-art technical guide (engine import, filtering, scaling, sprite production): https://pixor.art/learn/pixel-art-for-games/
- PixeMaker sprite-sheet guide (padding, texture bleeding, export): https://www.pixemaker.com/how-to-make-a-sprite-sheet
- PixelFX repository (244 coded pixel-art effects and animations; use as a study/reference library, not proof that its output matches every art direction): https://github.com/patch-gg/pixelfx
- PixelLab animated VFX walkthrough (generation, animation cleanup, loop/color/pivot correction): https://www.youtube.com/watch?v=t8FIMv-8QpI
- Pixel fire animation tutorial (shape, organic movement, timing, looping): https://www.youtube.com/watch?v=CqWc9-a4BJw
- Pixel Art School roadmap article (sequenced practice from basics to complete scenes): https://faculte.org/pixel-art/

### 17.11 Confidence and limitation note
This expansion is a research synthesis from the linked references and search excerpts. It is not a claim that all 586+ Lospec tutorials, every Pixelbolt recipe, or every linked guide has been read in full. The material should be deepened topic by topic, and practical claims must remain unverified until reproduced in an editor or target project.


## 18. Advanced artist-level study: form, perspective, and visual clarity

### 18.1 Shape language and visual hierarchy
- Assign a shape language to each design: circles/curves can feel soft or friendly, squares can feel stable or heavy, and triangles can feel sharp or dangerous. These are visual tendencies, not universal meanings.
- Use a primary, secondary, and tertiary shape hierarchy. The primary mass should read first; secondary forms explain construction; tertiary details support material and identity.
- Compare positive and negative shapes. A character's silhouette is partly defined by the gaps between limbs, weapon, tail, ears, and equipment.
- Test recognition as a flat one-color silhouette, then as a tiny thumbnail. If the subject is unclear, simplify before adding detail.
- Use controlled asymmetry to make characters, props, and environments distinctive. Preserve asymmetry across views and animation unless a deliberate mirrored design is intended.

### 18.2 Perspective systems
Choose one projection for a scene and document its rules:
- **Side view:** establish ground line, horizon, overlap order, and consistent side-facing proportions.
- **Top-down:** define how much of the top surfaces are visible, how walls occlude actors, and how feet/contact points align to the ground plane.
- **Three-quarter:** establish a repeatable view angle and consistent visible side/top planes. Avoid changing the angle from asset to asset.
- **Isometric/axonometric:** construct a grid first; keep parallel world axes parallel in the image and use consistent verticals. Do not mix true isometric and 2:1 dimetric assumptions without documenting the chosen projection.
- **Perspective backgrounds:** use a horizon, vanishing directions, and depth grouping. Pixel stair-steps should follow the underlying perspective rather than being decorative noise.
- For every object, define its ground footprint separately from its visual silhouette. Place shadows and collision shapes using the footprint/contact point.

### 18.3 Constructing complex forms at low resolution
- Block in the largest masses and planes before contour detail.
- Use overlap and value separation to show depth when outlines alone become too thick.
- Reserve internal lines for structural boundaries, material changes, and important folds.
- Simplify anatomy and mechanical construction according to the target pixel size. At very small sizes, communicate only the most identifying features.
- Use consistent foreshortening and volume cues across a character's views.
- When an object becomes unreadable, try changing its angle, silhouette, or value grouping before increasing resolution.

### 18.4 Light and shadow as a system
Define these separately:
- **Key/direct light:** strongest directional source; determines the primary plane contrast.
- **Ambient light:** broad environmental illumination that affects shadow color and overall contrast.
- **Bounce light:** reflected illumination from nearby surfaces; use sparingly so shadows remain readable.
- **Cast shadow:** shape projected by an object onto another surface.
- **Form shadow:** the part of a volume turned away from the light.
- **Contact shadow:** small dark region where surfaces touch; anchors feet, props, and objects.
- **Rim light:** narrow edge highlight used only when justified by a strong backlight or stylized treatment.
- Do not outline every object with a bright rim. Keep the light direction and shadow softness/style coherent across the scene.
- For night, dawn, indoor, underwater, or fire-lit scenes, redesign the light and palette relationships rather than applying one global color overlay.

### 18.5 Environment art and architectural construction
- Build architecture from readable masses: foundation, walls, roof, openings, trim, and major structural supports.
- Keep repeated elements (windows, beams, bricks, roof tiles) aligned to a construction grid and consistent perspective.
- Use value grouping to separate foreground architecture from background structures.
- Design modular building parts with consistent dimensions and connection points; test multiple combinations before producing many variants.
- Add wear and storytelling details only after the structure reads: cracks, vegetation, signage, clutter, damage, and lighting.
- Use scale references such as doors, stairs, furniture, and characters to keep buildings believable within the game world.
- For interiors, map occlusion: which wall is removed, what sits in front, and which objects can overlap the player.

## 19. Advanced animation craft and production control

### 19.1 Motion principles translated to pixel art
- **Timing:** frame duration controls perceived weight and speed. A held pose can communicate weight; evenly spaced frames can feel mechanical.
- **Spacing:** the distance an element travels between frames controls acceleration and deceleration.
- **Arcs:** hands, weapons, heads, tails, and particles usually follow a readable path; avoid accidental zigzagging.
- **Anticipation:** prepare an action with a small counter-movement or compression.
- **Follow-through:** secondary elements continue moving after the main body stops.
- **Overlap:** different body parts need not start and stop at the same time.
- **Squash and stretch:** use selectively to communicate impact or elasticity while preserving the character's identity and volume.
- **Silhouette clarity:** the active pose should read instantly, especially in combat and UI feedback.
- These principles should be adapted to the frame budget; do not force every animation to include every principle.

### 19.2 Production matrices
Before animating, write a table or manifest for each actor:
- Action/state name.
- Direction(s).
- Frame count and cell dimensions.
- Frame duration or per-frame timing.
- Loop / one-shot behavior.
- Pivot and ground baseline.
- Events (attack active frame, footstep, landing, hitbox cue).
- Required variants (weapon, costume, team color, damage state).
- Engine animation name and export filename.

### 19.3 Combat and interaction animation
- Separate anticipation, active/contact, follow-through, and recovery.
- Ensure the visual impact frame aligns with the gameplay hit event; do not rely on animation appearance alone to define hit detection.
- Keep weapon arcs and trails clear of the character's body and target.
- Provide distinct visual language for miss, hit, block, critical hit, and cooldown where required.
- Use brief hit-stop or screen feedback only if the target game supports it and it does not harm accessibility.
- Make damage/hurt poses readable without hiding the character's facing direction or gameplay state.

### 19.4 Animation defect diagnosis
- **Foot sliding:** check pivot, baseline, and contact-frame placement.
- **Jitter:** compare silhouette bounds and pivot across frames; check fractional camera movement and inconsistent sprite origins.
- **Moonwalking:** verify foot order, body direction, and spacing through the cycle.
- **Weightless movement:** strengthen compression, contact, anticipation, and timing contrast.
- **Stiff secondary motion:** delay hair, cloth, tails, and accessories relative to the torso.
- **Popping loop:** compare first/last pose and velocity; adjust the transition rather than adding random frames.
- **Unreadable attack:** simplify the active silhouette, increase contrast at impact, and separate trail from body.
- **Dither crawl:** avoid shifting a static dither pattern unpredictably between frames; use stable texture or a simpler ramp.

## 20. Production design for complete asset libraries

### 20.1 Asset taxonomy and naming
Use stable, searchable names such as:
- `character_hero_idle_south_000.png`
- `character_hero_attack_east_003.png`
- `environment_forest_grass_inner_corner.png`
- `ui_button_primary_pressed.png`
- `vfx_hit_spark_002.png`

Maintain a manifest with asset ID, category, source file, export file, dimensions, palette, pivot, animation tags, license/source, and status. Avoid ambiguous names like `final2_new.png`.

### 20.2 Consistency rules across a project
- Define a shared pixel density, outline policy, palette system, lighting direction, camera, and material language.
- Create a scale chart containing the hero, NPC, enemy, door, tree, furniture, tile, and UI icon.
- Create a color/style bible and reference sheet before parallel production.
- Review assets together in a contact sheet and a representative game scene; isolated review misses style drift.
- If multiple artists or AI tools contribute, assign one art-direction pass to normalize pixel scale, palette, outline, lighting, and detail density.

### 20.3 Scope and production planning
- Build a vertical slice: one representative character, one environment area, a few props, a basic UI screen, and one VFX sequence.
- Validate the vertical slice in the actual product before producing a large content batch.
- Prioritize gameplay-critical assets and reusable modules.
- Track dependencies: character scale affects doors and props; tile dimensions affect collision and camera; UI safe areas affect HUD placement.
- Keep a change log when the art direction changes, and identify which assets need rework.

### 20.4 Accessibility and communication
- Never rely on hue alone for team, rarity, danger, or success; add shape, icon, label, or pattern cues.
- Check text contrast and small-size legibility, including Arabic/Latin mixed UI when applicable.
- Keep motion effects brief and non-obstructive; allow reduced motion or static alternatives where the platform/product needs them.
- Distinguish decorative illustration from interactive control in the deliverable.

## 21. Advanced critique protocol

Review every asset in this order; do not start by nitpicking single pixels:
1. **Brief compliance:** does it solve the requested function and match target size/platform?
2. **Readability:** can the subject and action be recognized at native size?
3. **Silhouette/composition:** are the major masses and negative spaces clear?
4. **Value structure:** does the light/dark grouping communicate form and focal priority?
5. **Perspective/anatomy:** are construction and view rules consistent?
6. **Palette/material:** are color ramps and surface cues intentional?
7. **Pixel craft:** inspect clusters, line rhythm, jaggies, banding, stray pixels, AA, and dithering.
8. **Motion:** inspect timing, spacing, arcs, pivots, loop, and active frames.
9. **Integration:** inspect slicing, filtering, scaling, collision footprint, UI states, and actual device/game view.
10. **Delivery:** verify formats, dimensions, filenames, source files, and documentation.

Use a defect report with: severity, location/frame, observed symptom, likely cause, proposed correction, and retest result. Fix the highest-level cause first. Do not polish a detail that will be removed by a silhouette or composition redesign.

## 22. Research and source evaluation protocol

- Prefer original artist tutorials, established books, editor documentation, engine documentation, and reproducible demonstrations.
- Treat tutorial directories as indexes, not evidence that every listed tutorial has been studied.
- For a technical claim, compare the relevant official documentation with an independent practical guide when possible.
- Record publication date and software version for version-sensitive instructions.
- Avoid copying a tutorial's exact design; extract the principle and apply it to a different practice asset.
- Do not treat a commercial tool's marketing page as neutral evidence of artistic quality.
- Keep a source ledger: URL, author, subject, date accessed, sections actually read/watched, key rules extracted, and limitations.
- Distinguish source discovery, full reading, transcript study, visual study, and hands-on reproduction as different evidence levels.

### New references screened in this research pass
- Lospec tutorial repository (586 listed tutorials; useful index for classic and advanced techniques): https://lospec.com/pixel-art-tutorials/
- Pixel Logic: A Guide to Pixel Art (long-form visual guide; covers linework, color, perspective, AA, dithering, and readability): https://pixelation.org/
- PixeMaker practical guides (fundamentals, palettes, sprite sheets, animation, tilesets): https://www.pixemaker.com/guides
- Pixor game pixel-art guide (base resolution, scale consistency, animation matrices, engine import, and 3D-rendered sprite workflows): https://pixor.art/learn/pixel-art-for-games/
- Pixel art drawing technique guide (clusters, line rhythm, banding, dithering, selective AA): https://pixelartdrawing.com/learn/pixel-art-drawing-techniques/
- Pixel Art Reference Library (animation, tilesets, sprite sizes, and sheet guides): https://pikanim.com/learn/guides
- ProkStudio pixel-art fundamentals skill (canvas density, edge control, shading, dithering, critique checklist): https://github.com/ProkStudio/skills/tree/main/skills/game/2d/pixel-art-fundamentals
- Fenre game-graphics skill (art pipeline, character design, animation, tilesets, UI, VFX): https://github.com/fenre/skills
- YodaHut index of AdamCYounis Aseprite course (60 lessons / 27h 16m; curriculum index only, not watched in this pass): https://yodahut.com/library/591

### Research scope note
This pass screened the above resources and extracted the described topic coverage from available pages/search excerpts. It did not constitute a full watch of the 27-hour course or a complete reading of every Lospec tutorial. No hands-on art or engine integration test was run in this pass. All new content remains reference-supported or cross-reference-informed, not practically tested.


## 23. Practical benchmark suite (v1.2)

### 23.1 Purpose and evidence rules
The benchmark suite turns advice into repeatable tasks with observable outputs. A benchmark is only marked **PASS** after the asset is inspected at its intended display size and the relevant technical checks are run. A prompt, plan, or generated preview alone is not proof of completion.

For every benchmark, record:
- Task ID, date, tool/editor, canvas size, palette limit, target platform, and intended display size.
- Source/reference used and any license or attribution requirement.
- Original output, revised output, and a short change log.
- Visual score, technical score, defects found, and final status: PASS / REWORK / BLOCKED / NOT TESTED.
- Whether the result was drawn manually, generated, edited, or imported. Never present generated output as hand-pixeled.

### 23.2 Shared scoring rubric (100 points)
Score each category from 0 to 5, then multiply by its weight divided by 5.

| Category | Weight | 0 | 3 | 5 |
|---|---:|---|---|---|
| Silhouette and recognition | 15 | Unreadable | Recognisable with ambiguity | Instantly readable at target size |
| Pixel craft and edge control | 15 | Blurry/noisy | Minor jaggies or stray pixels | Deliberate clusters, clean edges |
| Value and lighting | 10 | Form collapses | Mostly consistent | Clear value hierarchy and consistent light |
| Palette and material | 10 | Muddy/inconsistent | Usable but generic | Controlled ramps and convincing materials |
| Style consistency | 10 | Mixel/style mismatch | Mostly consistent | Matches project style bible |
| Composition and focal hierarchy | 10 | No clear focus | Understandable | Clear hierarchy at actual size |
| Animation or tile behavior | 10 | Broken | Works with visible issues | Smooth cycle or seamless topology |
| Technical integration | 15 | Fails import/runtime | Works with minor defects | Correct dimensions, filtering, slicing, pivot, no bleed |
| Documentation and delivery | 5 | Missing | Partial | Named, packaged, documented, reproducible |

**Release thresholds**
- **90–100:** production candidate; still requires project-owner approval.
- **80–89:** acceptable for prototype or controlled release; list remaining defects.
- **70–79:** REWORK before production use.
- **Below 70:** redesign the weakest foundations before adding detail.
- **Automatic blockers:** unreadable at target size, broken animation loop, visible tile seams, wrong transparency, corrupted export, severe style mismatch, or failed runtime import. A high numeric score never overrides a blocker.

Two reviewers should score independently when the asset is important. Record disagreement rather than averaging away a serious defect.

### 23.3 Benchmark A — small icon readability
**Task:** create one 16×16 and one 32×32 icon for the same concept.
**Checks:**
1. Identify the concept at native 1:1 size without zoom.
2. Inspect on light, dark, and mid-value backgrounds.
3. Make a one-color silhouette copy; recognition must remain.
4. Check grayscale/value separation.
5. Confirm no accidental semi-transparent pixels unless explicitly required.
6. Scale by integer multiples with nearest-neighbor and verify crisp edges.
**Pass:** concept remains recognisable at intended UI size; no essential feature depends on a single ambiguous pixel; contrast survives all required backgrounds.

### 23.4 Benchmark B — palette and materials
**Task:** create a small material study containing wood, stone, metal, glass, cloth, and skin or another soft material.
**Checks:** each material has a distinct value pattern and cluster language; hue shifts are deliberate; the light direction is shared; metal highlights are controlled; glass remains readable without relying on blur; ramps avoid redundant near-identical colors.
**Pass:** materials can be identified without labels at the target size and the full study remains coherent under one light setup.

### 23.5 Benchmark C — character consistency
**Task:** create a character sheet with front, side, back, and at least one three-quarter view; include a neutral pose and an action pose.
**Checks:** consistent head/body ratios, costume landmarks, palette, outline thickness, accessory placement, and pixel density; silhouette remains recognisable in every view.
**Pass:** the character is identifiable across views and can be reproduced by another artist using the sheet without inventing missing design rules.

### 23.6 Benchmark D — animation cycle
**Task:** produce idle plus a 6–8 frame walk or run cycle, then a short attack or impact sequence.
**Checks:** identify contact, passing, and opposite contact poses; inspect onion skin and filmstrip; check foot placement, body bob, spacing, anticipation, follow-through, and loop seam; test at actual playback speed and native display size.
**Pass:** no unintended foot sliding, one-frame pops, silhouette flicker, or timing hitch at the loop boundary. Frame count is a starting constraint, not a universal law; add or remove frames when the action needs it.

### 23.7 Benchmark E — tileset and autotiling
**Task:** create a terrain set with center, edges, outer corners, inner corners, and transitions to a second terrain.
**Checks:** assemble a test map that exercises every adjacency; test all rotations/flips actually used by the target engine; inspect repeated patterns and collision alignment; test map boundaries and mixed terrain.
**Pass:** no visible seams, missing adjacency, accidental texture repetition, or collision mismatch in the assembled map. A standalone tile sheet is not enough evidence.

### 23.8 Benchmark F — VFX readability
**Task:** create one impact, one projectile or slash, and one environmental effect such as smoke, fire, water, or electricity.
**Checks:** each effect has a readable start, peak, decay, and clear silhouette; timing supports gameplay; effect colors do not hide the character or critical UI; test against bright and dark scenes.
**Pass:** the effect communicates its action at actual game speed without obscuring essential information.

### 23.9 Benchmark G — pixel UI across screen sizes
**Task:** create a compact HUD plus one menu screen, including normal, hover/focus, pressed, disabled, selected, and error states where relevant.
**Checks:** test narrow phone, wide phone, tablet, and desktop layouts; verify touch target size and spacing; ensure text is legible at 1:1; test keyboard/controller focus if supported; confirm decorative pixel art does not reduce contrast or obscure labels.
**Pass:** no clipped controls, overlapping labels, inaccessible states, or scale-induced blur on any declared target size.

### 23.10 Benchmark H — engine/runtime integration
**Task:** import a sprite sheet or UI asset into the actual target engine.
**Checks:** dimensions and frame slicing; pivot/origin; nearest-neighbor or point filtering; compression and alpha settings; atlas padding/bleed; camera pixel alignment; integer scaling; runtime playback; device-specific behavior.
**Pass:** runtime output matches the source art at the intended scale. Record engine name and version because import settings can change. Never claim engine compatibility from a static editor preview.

### 23.11 Regression suite
After any revision to a shared palette, base resolution, outline rule, sprite dimensions, or export pipeline, rerun the affected checks:
- Palette change → material study and all dependent assets.
- Grid/base-resolution change → representative sprite, UI, and runtime scale checks.
- Animation edit → loop boundary, timing, and silhouette flicker.
- Tileset edit → adjacency map and collision test.
- Export setting edit → transparency, filtering, slicing, and runtime test.
- UI layout edit → every supported viewport and input mode.
Maintain a small golden set of approved assets and compare new outputs against it. Do not silently overwrite the approved baseline.

### 23.12 Benchmark report template
```text
PROJECT:
ASSET / TASK ID:
TARGET: web | mobile | desktop | game engine
EDITOR / ENGINE + VERSION:
CANVAS / TILE / FRAME SIZE:
PALETTE:
INTENDED DISPLAY SIZE:
REFERENCE + LICENSE:
VISUAL SCORE: /100
TECHNICAL SCORE: PASS | FAIL | NOT TESTED
BLOCKERS:
DEFECTS:
CHANGES MADE:
FINAL STATUS: PASS | REWORK | BLOCKED | NOT TESTED
EVIDENCE: preview at 1:1, filmstrip, assembled map, runtime screenshot, export settings
```

## 24. Agent hooks and automation integration

### 24.1 What a hook is
A hook is a callback or command invoked by the host agent framework at a defined lifecycle event. It can inspect context, add constraints, validate a tool request, record results, or prevent an unsafe or invalid action. Hooks are not automatically executable merely because this Markdown skill describes them: the host platform must support the relevant event and the user must configure the integration. Event names and input/output contracts differ between frameworks; always inspect the current platform documentation before writing configuration.

### 24.2 Hook design principles
- Keep hooks deterministic, small, and narrowly scoped.
- Use hooks for enforceable checks; use the skill instructions for artistic judgment that still requires visual inspection.
- Never assume a hook can inspect image pixels unless the host actually provides image bytes or a supported vision tool.
- Never claim an asset passed because a hook ran. A hook may report only the checks it actually completed.
- Fail safely: if required context or evidence is missing, mark NOT TESTED or request the missing input; do not silently pass.
- Do not execute untrusted shell commands or third-party hook code. Review permissions and side effects before enabling hooks.
- Avoid destructive edits in hooks. Prefer read-only validation and explicit approval before overwriting, deleting, publishing, or uploading assets.

### 24.3 Recommended lifecycle mapping
Map these logical stages to the event names supported by the chosen host:

| Logical stage | Typical lifecycle point | Pixel-art behavior |
|---|---|---|
| Session initialization | SessionStart / agent start | Load this skill, project style bible, target platform, and approved asset constraints |
| Request intake | UserPromptSubmit / beforeTurn | Classify task: draw, critique, animate, tileset, UI, VFX, export, or integration |
| Before tool execution | PreToolUse / beforeToolCall | Check tool, target path, permissions, destructive side effects, and required inputs |
| After tool execution | PostToolUse / afterToolCall | Inspect result metadata, file dimensions, alpha, frame count, and tool errors where available |
| Before final response | Stop / agent end / onChatResponse | Verify evidence, run applicable benchmark checklist, report blockers and untested items |
| Failure handling | PostToolUseFailure / onChatError | Preserve original files, report failure, retry only when safe, and avoid claiming success |

These are conceptual mappings, not universal event identifiers. For example, OpenAI Agents SDK, Cloudflare Agents, Haystack, Claude Code, and other hosts expose different APIs and lifecycle contracts. Use only events that exist in the selected host.

### 24.4 Task-classification hook logic
At request intake, classify the request and load only the relevant workflow:
- **DRAW:** brief → canvas/grid → style/palette → silhouette → values → details → native-size review → export.
- **CRITIQUE:** inspect original → state what reads → identify highest-impact defect → propose a focused fix → verify revised output.
- **ANIMATE:** define action and timing → key poses → breakdowns → loop/transition checks → filmstrip and playback review.
- **TILESET:** define tile size and adjacency rules → build topology → assemble stress-test map → inspect seams/collision.
- **UI:** define viewport/input targets → component states → readability/accessibility → responsive checks.
- **VFX:** define gameplay purpose → start/peak/decay → readability over scene → timing and performance.
- **INTEGRATE/EXPORT:** inspect target engine and version → verify settings → import → runtime evidence.
If the request combines tasks, create a dependency order rather than skipping checks.

### 24.5 Pre-tool guard
Before an editor, file, shell, or publishing tool is called, check:
1. Is the tool appropriate for the requested output?
2. Is the target project/file explicitly identified?
3. Is the action read-only, reversible, or destructive?
4. Does it overwrite or publish user work?
5. Are required inputs, references, and permissions present?
6. Can the result be verified afterward?
Block or ask for approval before destructive or externally visible actions. Never infer permission to publish from permission to create.

### 24.6 Post-tool verification
After a tool returns:
- Confirm success from the tool's actual result, not from the intended action.
- For image files, inspect dimensions, format, alpha channel, and visual appearance when accessible.
- For sprite sheets, verify frame count, frame dimensions, order, spacing, and playback.
- For tilesets, assemble a topology test map.
- For UI, inspect every required viewport and interaction state.
- For engine integration, inspect the runtime, not just the import dialog.
- Record exact failures and rerun only the affected tests after a fix.
If no visual inspection or runtime test is available, state that limitation clearly.

### 24.7 Stop / completion gate
Do not return "done", "finished", or "production-ready" until:
- The requested deliverable exists at the verified location.
- Applicable benchmark checks have been run or explicitly marked NOT TESTED.
- No automatic blocker remains.
- Remaining limitations are listed.
- The user can access the deliverable.
If a required test cannot be run, report the deliverable as **PARTIAL** or **NOT TESTED**, not PASS.

### 24.8 Platform adapter requirement
Keep the core skill platform-neutral. If the user selects a host such as OpenAI Agents SDK, Cloudflare Agents, Claude Code, or another agent runtime, create a separate adapter containing:
- Exact supported event names and schemas from current official documentation.
- Minimal configuration and handler code.
- Permission model and safe defaults.
- Test cases proving each hook fires at the intended point.
- A disable/uninstall procedure.
Do not paste one platform's hook configuration into another platform and call it portable.

### 24.9 Example pseudocode (conceptual only)
```python
def on_request(task):
    category = classify_pixel_art_task(task)
    load_relevant_workflow(category)
    require_target_size_and_platform_when_material()

def before_tool_call(tool, args):
    if is_destructive(tool, args) and not explicit_user_approval(args):
        return BLOCK("Explicit approval required")
    if not required_inputs_present(tool, args):
        return BLOCK("Missing required inputs")
    return ALLOW()

def after_tool_call(result):
    record_actual_result(result)
    run_metadata_checks_if_supported(result)
    if result.failed:
        preserve_originals()
        mark_status("BLOCKED")

def before_finish(deliverable, evidence):
    run_applicable_benchmarks()
    if missing_required_evidence:
        mark_status("NOT TESTED")
    if any_blocker:
        mark_status("REWORK")
    return truthful_completion_report()
```
This pseudocode is a design reference, not a ready-to-install hook configuration.

## 25. New research references for benchmarks and hooks

- Pixeli review checklist and knowledge base: visual and mechanical checks, native-size readability, animation filmstrip review, and pre-delivery inspection: https://pixeli.pebbly.space/knowledge/rules/07-review-checklist
- ProkStudio pixel-art fundamentals skill: practical workflow, target-size checks, silhouette-first construction, and defect diagnosis: https://github.com/ProkStudio/skills/tree/main/skills/game/2d/pixel-art-fundamentals
- OpenAI Agents SDK lifecycle hooks: official distinction between run-level and agent-level hooks, plus agent, model, tool, and handoff lifecycle events: https://openai.github.io/openai-agents-python/agents/
- Cloudflare Agents lifecycle hooks: official event order and before/after tool behavior; use as a platform-specific example, not a universal schema: https://developers.cloudflare.com/agents/harnesses/think/lifecycle-hooks/

### Research and validation note
The benchmark suite is a designed test plan, not a claim that the skill has already passed these tests. No sprite, animation, tileset, UI, or engine runtime was produced or tested during this update. The hook section defines integration behavior and pseudocode only; it does not install hooks into a host agent or guarantee automatic execution.


## 26. Structured mastery curriculum

### 26.1 Learning loop
Use this loop for every skill, from beginner to advanced:
1. **Study:** learn one narrowly defined concept from a credible source.
2. **Observe:** inspect at least three examples and explain why their pixels work.
3. **Recreate:** reproduce the technique without tracing; keep the reference visible only for comparison.
4. **Vary:** make a second version with a different palette, silhouette, lighting direction, or target resolution.
5. **Critique:** identify the single most damaging defect before polishing minor details.
6. **Apply:** use the technique in a real website, app, or game asset.
7. **Verify:** run the relevant benchmark and save evidence.
8. **Teach back:** explain the rule, exceptions, and failure cases in plain language.
Do not mark a topic mastered after watching a video or reading a tutorial. Mastery requires an independent recreation, a variation, and a passing applied test.

### 26.2 Progressive curriculum
**Track A — Pixel control**
- Pixel placement, cluster economy, contour rhythm, diagonals, curves, clean line lengths.
- Silhouette design, negative space, shape language, visual hierarchy.
- Palette construction, hue shifting, value grouping, material separation.
- Light direction, form planes, cast shadows, reflected light, selective outlines.
- Dithering patterns, selective anti-aliasing, texture restraint, pixel density.

**Track B — Asset craft**
- Icons and props at 8×8, 16×16, 24×24, 32×32, and larger deliberate grids.
- Characters, model sheets, expressions, costume landmarks, multiple views.
- Materials and environment objects with consistent perspective and lighting.
- Tile families, terrain transitions, architecture, interiors, props, and set dressing.
- VFX sequences with readable anticipation, peak, and decay.

**Track C — Motion and systems**
- Key poses, breakdowns, timing, spacing, arcs, anticipation, follow-through.
- Idle, walk, run, jump, fall, attack, hit, death, interaction, and UI animation.
- Loop construction, frame tags, onion skinning, playback speed, sprite-sheet layout.
- Complete asset families: character + props + effects + UI + environment.
- Style bible, palette ownership, scale rules, naming, and revision control.

**Track D — Product and technical delivery**
- Responsive pixel UI for phone, tablet, desktop, and game HUDs.
- Accessibility, contrast, readable typography, focus states, touch targets, and input modes.
- Web export, app packaging, engine import, atlas slicing, pivots, filtering, alpha, and runtime tests.
- Performance budgets, file-size discipline, texture reuse, and platform-specific validation.
- Documentation, handoff, versioning, and regression testing.

### 26.3 Mastery levels
- **Level 0 — Exposure:** can define the concept but cannot reproduce it.
- **Level 1 — Guided:** can follow a tutorial or reference with substantial help.
- **Level 2 — Independent:** can create a clean example without step-by-step instructions.
- **Level 3 — Transfer:** can apply the technique to a new subject, palette, or resolution.
- **Level 4 — Production:** can use it consistently in a complete asset set and pass relevant technical checks.
- **Level 5 — Review/teach:** can diagnose other work, explain trade-offs, and define reliable standards.
Record a separate level for each topic. Do not assign one global mastery level to the entire field.

### 26.4 Suggested 30-session sequence
A session may be short or long; complete the task rather than racing the calendar.
1. Straight lines, diagonals, curves, and contour rhythm.
2. Silhouette-only icons in three sizes.
3. Negative space and readability tests.
4. Limited palette and value grouping.
5. Hue-shifted ramps.
6. Wood, stone, metal, cloth, and glass material study.
7. Light direction and cast shadows.
8. Cluster cleanup: doubles, jaggies, banding, stray pixels.
9. Selective outlines and controlled dithering.
10. Small prop set with one shared style.
11. Character silhouette exploration.
12. Character front/side/back model sheet.
13. Expressions and pose readability.
14. Idle animation with restrained secondary motion.
15. Walk cycle with contact and passing poses.
16. Jump/fall or attack sequence.
17. Animation timing and loop defect diagnosis.
18. Terrain tile topology.
19. Autotile stress-test map.
20. Small environment scene with foreground/midground/background.
21. Impact or slash VFX.
22. Fire, smoke, water, or electricity animation.
23. HUD components and state variants.
24. Responsive mobile and desktop menu.
25. Pixel typography and icon/text balance.
26. Export a sprite sheet and inspect metadata.
27. Import into one chosen engine and verify runtime.
28. Build a mini asset pack with manifest and style bible.
29. Blind critique and revision using the scoring rubric.
30. Final capstone: deliver a coherent mini-game, app, or website art package and score every asset.
After session 30, repeat with a harder brief, not the same subject.

### 26.5 Weekly review
At the end of each seven sessions:
- Compare the first and latest work at native size.
- Identify the three recurring defects.
- Choose one defect as the next week's focus.
- Re-run only the affected benchmarks and any dependent regression tests.
- Record what improved and what did not. Avoid vague claims such as "looks better" without a specific visual reason.

## 27. Reusable task prompt library

These prompts are task templates. Fill in project facts; never invent missing technical constraints.

### 27.1 Create an asset
```text
Create a pixel-art asset for: [subject and purpose].
Target: [game / website / mobile app / desktop app].
Native canvas: [width × height].
Intended display size: [size].
Style reference or style-bible rules: [rules].
Palette limit / palette: [limit or colors].
Lighting direction: [direction].
Required silhouette and details: [requirements].
Background / transparency: [requirement].
Deliver: source file if supported, transparent PNG, preview at 1:1,
and a short note describing dimensions and palette.
Before finishing, inspect native-size readability and list untested items.
Do not add decorative detail that harms recognition.
```

### 27.2 Critique and repair
```text
Critique this pixel-art asset without changing it first.
Separate findings into: critical blockers, major defects, minor polish.
Inspect silhouette, negative space, clusters, contour rhythm, values,
palette, material, lighting, style consistency, and native-size readability.
Choose the three highest-impact fixes and explain why each matters.
Then ask before making destructive edits or replacing the original.
After revision, compare before/after and rerun the relevant benchmark.
```

### 27.3 Animate
```text
Animate [action] for [character/object].
Target frame size: [width × height]; frame count: [range].
Playback target: [FPS or duration].
Define key poses, breakdowns, timing, spacing, arcs, anticipation,
follow-through, and loop/transition behavior before adding polish.
Preserve character proportions, palette, outline, and pixel density.
Deliver a filmstrip, playback preview, and frame timing.
Check loop seam, foot sliding, silhouette flicker, and one-frame pops.
```

### 27.4 Build a tileset
```text
Design a tileset for [environment] using [tile size].
Specify terrain families, adjacency rules, inner/outer corners,
transitions, rotations/flips permitted, collision assumptions,
and any animated tiles.
Create a topology checklist before drawing.
Assemble a stress-test map covering every adjacency.
Do not claim seamless tiling until the assembled map has been inspected.
```

### 27.5 Build a UI system
```text
Design a pixel UI system for [product] with target viewports [sizes].
List information hierarchy and required components first.
Define normal, hover/focus, pressed, disabled, selected, and error states.
Specify typography, contrast, touch targets, keyboard/controller behavior,
responsive rules, and pixel scaling.
Test every required viewport at actual display size.
Do not rasterize text that must remain localizable or accessible.
```

### 27.6 Export and integrate
```text
Prepare [asset] for [engine/platform + exact version].
Inspect dimensions, frame order, alpha, color mode, pivot, atlas padding,
filtering, compression, and integer scaling.
Use current official documentation for version-specific settings.
Import into the real target and capture runtime evidence.
If runtime access is unavailable, mark integration NOT TESTED.
```

## 28. Project memory and continuity protocol

Maintain a compact project record separate from general art knowledge. It should contain:
- Project name and purpose.
- Target platforms, screen sizes, and engine/version.
- Style bible: base pixel scale, outline policy, palette, light direction, perspective, and prohibited styles.
- Approved references and their license/attribution requirements.
- Asset manifest: asset ID, filename, dimensions, animation frames, pivot, status, and dependencies.
- Decisions and reasons, including rejected alternatives.
- Known defects and unresolved questions.
- Last passing benchmark and exact evidence.
- Current source-control revision or backup location.

When resuming a project:
1. Read the latest project record and asset manifest.
2. Inspect actual files and current project state; do not trust an old summary over the files.
3. Identify the last verified milestone.
4. Continue from the first incomplete task.
5. Preserve approved assets and create a new revision before risky changes.
6. Update the record only after the change is verified.

Never store passwords, API keys, private tokens, or personal secrets in a skill or project record. Use the host's secure secret manager.

## 29. Adversarial quality assurance

A robust asset should survive more than the ideal preview. Test it under deliberately difficult conditions:
- **Scale stress:** inspect at 1×, 2×, 3×, and a non-integer display scale if the product may use one.
- **Background stress:** place transparent assets over light, dark, saturated, and busy backgrounds.
- **Grayscale stress:** remove hue to expose weak value separation.
- **Silhouette stress:** fill the subject with one flat color.
- **Motion stress:** play animation slower and faster than intended to reveal pops and spacing errors.
- **Tile stress:** assemble a large random map with every legal adjacency.
- **Viewport stress:** test the narrowest and widest supported aspect ratios.
- **Compression stress:** inspect the final exported and imported result, not only the editable source.
- **Context stress:** view the asset next to real gameplay/UI content to catch scale and contrast conflicts.

A failed stress test is a defect to assess, not automatic proof that the design is unusable. Record the conditions and decide whether they occur in the declared product scope.

## 30. Agent roles and review pipeline

For complex work, divide review responsibilities. These can be separate agents or explicit passes by one agent; do not imply that multiple agents ran if they did not.

- **Art Director:** checks brief, style bible, silhouette, hierarchy, and consistency.
- **Pixel Craft Reviewer:** checks clusters, contour rhythm, jaggies, banding, AA, dithering, and stray pixels.
- **Animation Reviewer:** checks poses, timing, spacing, loop, and motion readability.
- **UI/UX Reviewer:** checks responsive layout, legibility, accessibility, and interaction states.
- **Technical Artist:** checks formats, dimensions, alpha, atlas, pivots, filtering, engine import, and runtime.
- **QA Recorder:** collects evidence, benchmark scores, defects, and release status.

Recommended order: Art Direction → Craft → Animation/UI as relevant → Technical Integration → QA. A later reviewer may return work to an earlier stage when a foundational issue is found. The final decision must consider the actual asset and evidence, not just the reviewers' text.

## 31. Framework-specific hook guidance

### 31.1 OpenAI Agents SDK — Python
The official SDK distinguishes:
- **RunHooks:** observe one complete runner invocation, including agent handoffs.
- **AgentHooks:** observe lifecycle events for one specific agent instance.
Typical callbacks include agent start/end, model start/end, tool start/end, and handoff. Use RunHooks for run-wide telemetry and AgentHooks for behavior scoped to one specialist. Check the current lifecycle reference because callback signatures and context types are versioned.

Conceptual example:
```python
from agents import Agent, RunHooks, Runner

class PixelArtRunHooks(RunHooks):
    async def on_agent_start(self, context, agent):
        record_event("agent_start", agent.name)

    async def on_tool_start(self, context, agent, tool):
        record_event("tool_start", agent.name, tool.name)

    async def on_tool_end(self, context, agent, tool, result):
        record_event("tool_end", agent.name, tool.name)

    async def on_agent_end(self, context, agent, output):
        record_event("agent_end", agent.name)

agent = Agent(name="Pixel Art Specialist", instructions="Follow the pixel art skill.")
result = await Runner.run(agent, "Review this asset", hooks=PixelArtRunHooks())
```
This is illustrative: `record_event` must be implemented by the application, and exact callback signatures must be checked against the installed SDK version. Logging hooks do not themselves validate image quality or block unsafe actions.

### 31.2 Cloudflare Agents — Think lifecycle
The documented Think lifecycle exposes server-side `beforeToolCall` and `afterToolCall` hooks. A pre-tool decision can allow, modify, block, or substitute a tool call; after-tool logic receives the result, including blocked/substituted outcomes and errors. Important nuance: blocked or substituted calls may be represented as successful tool outcomes from the model's perspective. Therefore, record the decision separately from execution success.

Example policy:
```typescript
beforeToolCall(ctx) {
  if (ctx.toolName === "publish_asset" && !this.hasExplicitApproval(ctx)) {
    return { action: "block", reason: "Publishing requires explicit user approval." };
  }
}

afterToolCall(ctx) {
  recordToolOutcome({
    tool: ctx.toolName,
    success: ctx.success,
    durationMs: ctx.durationMs,
    blockedOrSubstituted: this.wasIntercepted(ctx.toolCallId)
  });
}
```
This is conceptual pseudocode: `hasExplicitApproval`, `recordToolOutcome`, and `wasIntercepted` are application-defined. Verify current types and runtime behavior before deployment.

### 31.3 Hook acceptance tests
For each hook adapter, test:
1. It fires at the documented lifecycle point.
2. It receives the expected event fields.
3. A harmless allowed action proceeds unchanged.
4. A blocked destructive action does not execute.
5. An approved destructive action executes only after the approval signal is validated.
6. Tool failures are logged as failures.
7. Blocked/substituted outcomes are not mislabeled as successful real executions.
8. Logging failure does not silently authorize a blocked action.
9. Concurrent runs do not leak project-specific state or mutate shared tool configuration.
10. Disabling the hook restores the documented baseline behavior.

### 31.4 Security and reliability
- Treat tool arguments, image metadata, filenames, and external references as untrusted input.
- Use allowlists for tools and writable paths.
- Require explicit approval for overwrite, delete, publish, upload, or external sharing.
- Keep secrets outside prompts, source files, logs, and generated reports.
- Make hooks idempotent where retries are possible.
- Add timeouts and bounded retries; never retry a destructive operation blindly.
- Keep an audit trail of decisions without storing unnecessary private content.
- Separate telemetry success, tool execution success, visual QA success, and delivery success. They are four different facts.

## 32. Updated primary references

- OpenAI Agents SDK — lifecycle events and RunHooks / AgentHooks: https://openai.github.io/openai-agents-python/agents/
- OpenAI Agents SDK — lifecycle API reference and callback contracts: https://openai.github.io/openai-agents-python/ref/lifecycle/
- OpenAI Agents SDK — runner configuration and run-level hooks: https://openai.github.io/openai-agents-python/ref/run/
- Cloudflare Agents — Think lifecycle hooks, pre-tool decisions and post-tool outcomes: https://developers.cloudflare.com/agents/harnesses/think/lifecycle-hooks/
- Aseprite documentation — animation timeline, frames, tags, durations, looping, preview, and onion skinning: https://aseprite.org/docs/animation/
- Aseprite documentation — general workflow, sprite sheets, scripting, and export topics: https://aseprite.org/docs/

### Scope and evidence note
This v1.3 update adds curriculum, prompts, project-continuity rules, review roles, adversarial tests, and hook adapter examples. It does not prove that an AI agent has installed or executed these hooks. The 30-session plan is a training curriculum, not 30 completed lessons. Benchmarks remain NOT TESTED until actual assets and runtime evidence are produced and reviewed.


## 33. Pixel-art style creation system

### 33.1 Core capability
The artist/agent must be able to do more than reproduce one default retro look. It should create, compare, refine, and consistently apply distinct pixel-art directions for:
- Game characters, enemies, props, weapons, environments, tilesets, icons, portraits, and VFX.
- Website illustrations, pixel-themed landing pages, decorative assets, badges, and small icon systems.
- Mobile and desktop app interfaces, empty states, onboarding illustrations, avatars, and product mascots.
- Promotional art, title screens, banners, thumbnails, and visual identity assets.

Do not assume every pixel-art style is suitable for every asset. A tiny status icon, a large portrait, and a scrolling environment have different readability and production constraints.

### 33.2 Style is a parameter system, not just a label
Before creating a style, define these independent axes:
1. **Pixel density:** tiny/low-resolution, medium, high-resolution; specify native canvas and intended display scale.
2. **Palette character:** monochrome, limited hardware-inspired, muted, earthy, pastel, warm, cool, saturated, neon, or broad cinematic.
3. **Outline language:** none, dark outline, colored outline, selective outline, or variable contour.
4. **Shading language:** flat, two/three-step cel shading, stepped ramps, selective dithering, material clusters, or high-detail controlled shading.
5. **Cluster language:** chunky geometric clusters, clean compact clusters, soft rounded clusters, angular clusters, textured clusters.
6. **Shape language:** cute/rounded, blocky, thin/angular, organic, exaggerated, elegant, mechanical, or graphic.
7. **Detail density:** minimal, moderate, dense; define where detail is allowed and where it must be removed.
8. **Lighting:** direction, hardness, contrast, ambient color, rim light, emissive accents, and whether lighting is baked or engine-driven.
9. **Perspective/camera:** front, side, top-down, three-quarter top-down, isometric, dimetric, orthographic scene, or perspective illusion. Treat camera as a separate axis from rendering style.
10. **Animation language:** snappy, stepped, smooth frame-by-frame, limited animation, squash/stretch, restrained motion, or effects-heavy.
11. **Mood and era influence:** cozy, playful, eerie, dramatic, futuristic, nostalgic, arcade-like, contemporary, etc.
12. **Output context:** game runtime, web, mobile UI, desktop UI, print, or social media.

A style name is only shorthand. The parameter sheet is the real specification.

### 33.3 Style families and starting presets
The following are original working presets, not rigid historical specifications. Tune dimensions, palette size, and frame timing to the actual brief.

| Preset | Visual signature | Good use | Common risk |
|---|---|---|---|
| 1-bit minimal | Two-value monochrome, strong silhouettes, pattern-based tone | Icons, logos, tiny UI, puzzles | Weak readability when shape is too complex |
| Handheld limited-palette | Small palette, compact sprites, clear value steps | Retro handheld-inspired games | Over-relying on nostalgia instead of clarity |
| 8-bit arcade | Bold shapes, simple ramps, high contrast, minimal animation | Arcade games, small sprites, score UI | Over-simplified forms |
| 16-bit adventure | Medium detail, richer ramps, expressive characters, layered scenes | RPGs, platformers, exploration | Excess colors and inconsistent detail |
| High-resolution pixel illustration | Large canvas, fine clusters, controlled texture and lighting | Portraits, key art, large environments | Mixels and accidental soft painting |
| Chunky / bold pixel | Large block clusters, limited micro-detail, strong silhouettes | Mobile games, icons, readable action | Shapes can become crude if proportions are careless |
| Cozy storybook | Warm muted palette, rounded shapes, soft contrast, gentle texture | Farming, life sims, friendly apps | Low contrast and muddy values |
| Cute chibi | Exaggerated head/body ratio, compact limbs, expressive face | Mascots, avatars, casual games | Repetitive proportions and tiny unreadable features |
| Dark gothic | Deep values, controlled highlights, angular silhouettes, restrained accents | Horror, dark fantasy, dramatic UI | Crushed shadows and unreadable characters |
| Neon cyber / synthwave | Dark base, saturated neon accents, graphic glow translated into pixel clusters | Sci-fi, rhythm games, promotional art | Glow overwhelms pixel structure |
| Anime-inspired pixel | Expressive eyes/hair shapes, stylized poses, selective highlights | Portraits, character games, fan-independent original work | Too much smooth shading or tiny facial noise |
| Isometric scene craft | Consistent angled grid, clear top/side planes, controlled tile seams | Towns, interiors, strategy maps, infographics | Inconsistent axis angles and tile joins |
| Tactical / strategy pixel | Strong team/color coding, compact readable units, restrained detail | Tactical maps, unit icons, strategy UI | Units disappear at gameplay zoom |
| Graphic / poster pixel | Bold composition, limited ramps, large typography-safe shapes | Banners, title screens, landing pages | Decorative effects compete with message |
| Minimal pixel UI | Consistent icon grid, restrained palette, simple states and strong text hierarchy | Apps, dashboards, HUDs | Pixel decoration reduces usability |

Do not label a work "8-bit", "16-bit", or "32-bit" solely from its canvas dimensions. Describe the actual visual constraints and appearance.

### 33.4 Build a style from a mood brief
Translate abstract mood words into visible decisions. Example mapping:
- **Cozy:** warm midtones, low-to-medium contrast, rounded contours, short soft clusters, gentle highlights, restrained texture.
- **Cute:** simplified silhouettes, larger facial features, rounded corners, clear accent colors, minimal shadow steps.
- **Dark:** narrow highlight range, deep but separated shadows, controlled rim light, silhouette-first design.
- **Mysterious:** cool or desaturated palette, selective bright focal points, atmospheric depth, sparse detail.
- **Energetic:** stronger value contrast, directional shapes, saturated accents, clear motion arcs, short impact timing.
- **Elegant:** restrained palette, clean contour rhythm, generous negative space, precise highlight placement.
- **Industrial:** geometric construction, material-specific ramps, hard edges, repeated mechanical details.
- **Organic/natural:** irregular but intentional contours, varied cluster sizes, earthy hue shifts, asymmetry.
- **Futuristic:** deliberate emissive accents, cool base palette, modular geometry, consistent interface motifs.
- **Playful:** lively proportions, readable color separation, expressive animation, controlled exaggeration.

Mood does not dictate one mandatory palette. It suggests a design direction that must still be checked for contrast, audience, and context.

### 33.5 Style creation workflow
1. Extract the product's purpose, audience, platform, genre, and emotional target.
2. Choose camera/projection separately from rendering style.
3. Produce three genuinely different style directions, not three minor recolors.
4. For each direction, specify pixel density, palette behavior, outline, shading, shapes, texture, lighting, animation, and typography/UI implications.
5. Create a small style test sheet: one character or mascot, one prop, one environment tile or background element, and one UI icon.
6. Compare the sheet at intended display size and in context.
7. Select one direction or combine only compatible traits.
8. Write the approved style bible and lock shared constraints.
9. Produce a representative asset pack and run consistency review.
10. Allow controlled exceptions only when documented.

### 33.6 Style fusion without visual confusion
Style fusion means combining selected properties, not averaging every reference. Use this method:
- Choose one **primary style** that owns the pixel density, palette logic, outline, and cluster rules.
- Choose at most two **secondary influences**, each contributing a clearly named trait such as color mood, shape exaggeration, or animation timing.
- State which source controls each trait.
- Create one test sheet before scaling the combination to a full project.
- Reject combinations that create incompatible pixel scales, conflicting light directions, inconsistent outline thickness, or competing perspective systems.

Never claim an exact recreation of a living artist's distinctive style. Describe and use general visual attributes, and create an original direction.

### 33.7 Style bible template
```text
STYLE NAME:
PROJECT / PRODUCT:
AUDIENCE / GENRE:
MOOD:
PRIMARY STYLE FAMILY:
SECONDARY INFLUENCES (TRAITS ONLY):
CAMERA / PROJECTION:
BASE PIXEL SCALE:
CANVAS / TILE / CHARACTER SIZE:
PALETTE RULES:
OUTLINE RULES:
SHADING / DITHER RULES:
CLUSTER / CONTOUR LANGUAGE:
SHAPE LANGUAGE / PROPORTIONS:
LIGHT DIRECTION / CONTRAST:
TEXTURE DENSITY:
ANIMATION TIMING / MOTION:
UI / TYPOGRAPHY RULES:
BACKGROUND / DEPTH RULES:
ALLOWED EXCEPTIONS:
DO NOT USE:
REFERENCE ASSETS:
APPROVAL STATUS:
```

### 33.8 Style consistency lock
Once approved, every asset must be checked against:
- Pixel density and scale.
- Palette membership and hue/value behavior.
- Outline policy and thickness.
- Shading steps and light direction.
- Cluster shape, edge rhythm, and detail density.
- Character/prop proportions and perspective.
- Animation timing and motion exaggeration.
- UI corner language, border weight, icon grid, and text hierarchy.
- Background contrast and focal hierarchy.

A style lock is not a ban on creative variation. It prevents accidental drift; intentional exceptions must be documented.

### 33.9 Style exploration and acceptance tests
**Test 1 — Three-direction test:** create three distinct style sheets from one brief. A reviewer must be able to explain the visual differences without relying only on their names.

**Test 2 — Same-subject test:** render the same subject in each direction. Check that differences come from deliberate style parameters, not accidental changes in anatomy or object identity.

**Test 3 — Asset-family test:** create a character, prop, tile, and icon in one selected style. They must read as members of the same project.

**Test 4 — Context test:** place the art in the actual app/game/web layout. Check that decorative style does not harm controls, text, gameplay, or accessibility.

**Test 5 — Reproduction test:** give the style bible to a second artist/agent and ask for a new asset without the original creator's explanation. Compare the result against the approved sheet.

**Pass:** the direction is recognisable, repeatable, readable at target size, technically suitable, and consistent across asset types.

### 33.10 Style-change prompts
```text
EXPLORE STYLES:
From this brief, create three substantially different pixel-art directions.
For each, define pixel density, palette, outlines, shading, clusters,
shape language, lighting, animation, camera, and intended use.
Do not draw the full asset pack yet. First create a comparable style test sheet.

CREATE STYLE BIBLE:
Turn the selected direction into measurable rules and a compact reference.
Separate mandatory rules from flexible choices and documented exceptions.

APPLY STYLE:
Apply the approved style bible to [asset].
Preserve the subject identity and functional readability.
List any rule that cannot be followed and explain why.

CHANGE STYLE:
Move the current asset toward [target style traits].
State which properties will change and which must remain invariant.
Preserve a copy of the original and compare before/after.

STYLE CONSISTENCY AUDIT:
Compare these assets against the approved style bible.
Report mismatches by severity and identify the exact parameter responsible.
Do not silently recolor or redraw the assets before reporting findings.
```

### 33.11 Cross-platform adaptation
- **Games:** prioritize gameplay readability, camera scale, tile/sprite compatibility, animation, and runtime performance.
- **Mobile apps:** prioritize small-screen legibility, touch targets, icon recognition, contrast, and responsive scaling.
- **Websites:** prioritize page hierarchy, loading weight, crisp browser rendering, responsive layout, and accessible text separate from decorative art.
- **Desktop apps:** prioritize information density, state consistency, keyboard focus, scalable panels, and icon-family coherence.
- **Marketing/print:** prioritize composition, focal point, output resolution, typography-safe areas, and final export dimensions.

The same visual identity may be adapted across these products, but the asset geometry and interaction requirements should not be copied blindly from one platform to another.

### 33.12 Research basis and limitations
Style dimensions and consistency rules are cross-checked against the sources below. Preset descriptions are practical synthesis and creative starting points, not official taxonomies or mandatory hardware specifications. Always test the chosen direction with actual project assets.


---

## 34. Grandmaster mastery track — evidence-gated progression

### 34.1 What “Grandmaster” means in this skill

Grandmaster is a practical production standard, not a claim that an artist has memorised tutorials. It means the artist/agent can independently plan, create, diagnose, revise, package, and explain high-quality pixel-art work across different visual directions and delivery contexts. The title is awarded only after the capstones and blind reproduction tests pass.

Do not equate:
- Documentation coverage with artistic competence.
- A generated image with editable pixel-art craft.
- A successful export with a correct in-engine implementation.
- A single strong asset with repeatable production quality.
- Familiarity with a style name with the ability to reproduce its visual rules.

### 34.2 Mastery domains and weighted score

Score each domain from 0–100 using submitted artifacts and repeatable tests. The overall score is the weighted sum below. A domain cannot receive a score above 40 without at least one inspected practical artifact; it cannot receive 70 without passing its domain test; it cannot receive 90 without passing a blind or timed test.

| Domain | Weight | Evidence required |
|---|---:|---|
| Pixel craft and visual control | 15% | Clean silhouettes, purposeful clusters, controlled edges, no accidental noise/banding, readable forms |
| Colour, light, materials and composition | 12% | Palette construction, value grouping, hue shifts, material separation, lighting consistency, focal hierarchy |
| Characters, props and worldbuilding | 12% | Character sheets, turnarounds or directional views, props, modular environment assets |
| Animation and motion design | 12% | Readable loops and one-shot actions, timing, anticipation, impact, follow-through, controlled sub-pixel motion |
| Environments, tilesets and perspective | 10% | Coherent tile grammar, transitions, collision-aware layouts, depth and perspective tests |
| Visual effects and motion graphics | 8% | Multi-stage effects with readable anticipation, impact, decay and game-size testing |
| UI, icons and product graphics | 10% | Icon families, state variants, hierarchy, responsive tests, accessibility and nine-slice/panel behavior |
| Style direction and consistency | 8% | Three-direction exploration, measurable style bible, cross-asset consistency, blind reproduction |
| Technical pipeline and integration | 8% | Source files, naming, metadata, pivots, sprite sheets, engine import, runtime validation |
| Art direction, critique and iteration | 5% | Actionable critique, prioritised revisions, change logs, justified trade-offs and final review |

**Grandmaster gate:** overall score at least 90/100; no domain below 80; all critical technical and readability blockers cleared; all capstones passed. A score is provisional until the evidence is reviewed.

### 34.3 Level gates

1. **Foundation:** clean basic forms, controlled pixel clusters, line/curve discipline, limited palettes and readable small sprites.
2. **Practitioner:** complete characters, props, materials, lighting studies, basic loops and small coherent asset groups.
3. **Advanced:** animation sets, multi-material scenes, tilesets, perspective, VFX, UI families and cross-resolution tests.
4. **Expert:** production-ready packs with consistent style, source/editable files, metadata, engine integration and documented QA.
5. **Master:** independent art direction, multiple distinct styles, complex scenes and animation, critique-led iteration, and reliable delivery under constraints.
6. **Grandmaster:** blind reproduction, original style creation, multi-platform capstones, failure diagnosis, and repeatable quality across unrelated briefs.

A level is not passed by completing its reading list. It is passed by meeting its artifact rubric.

### 34.4 Grandmaster capstone suite

**Capstone A — Pixel craft laboratory**
- Produce a 16×16 icon, 32×32 prop, and 64×64 detailed object from the same brief.
- Demonstrate silhouette, grayscale, palette-only, and native-size readability.
- Submit a clean source file and explain the cluster/edge decisions.

**Capstone B — Character production**
- Design one original character with front/side or directional views, a compact palette, material separation, and a readable silhouette.
- Produce idle, walk, run, jump, attack, hit, and defeat animations appropriate to the character's scale.
- Keep proportions, pivots, feet/contact points, and visual identity consistent.

**Capstone C — Environment and tileset**
- Create a small playable environment kit: ground, wall, corners, edges, transitions, props, foreground/background layers.
- Demonstrate seamless repetition, all required adjacency cases, perspective consistency, and collision-aware composition.
- Test the map in an actual target engine or clearly label it as an art-only mock-up.

**Capstone D — VFX**
- Produce at least three effects with different motion structures (for example: impact, projectile, and environmental loop).
- Each effect must have readable anticipation or startup where appropriate, a clear peak, and a controlled decay.
- Review at actual game scale and against both light and dark backgrounds.

**Capstone E — UI and product design**
- Build a coherent icon family and a small interface with default, hover/focus, pressed, disabled, selected, and error states where applicable.
- Test at narrow mobile and desktop viewports.
- Keep functional text separate from decorative pixel art; verify touch target size, contrast and legibility.

**Capstone F — Style authorship**
- Start from one written brief and propose three genuinely different visual directions.
- Choose one, create a measurable style bible, and make a character, prop, environment tile, VFX sample, and UI icon in that style.
- Give the style bible to a second creator/agent without verbal help. The reproduced asset must remain recognisably consistent.

**Capstone G — Technical delivery**
- Deliver source files, exports, sprite sheets, frame timing, pivots/origins, naming conventions, and metadata.
- Import into at least one target runtime (Godot, Unity, GameMaker, Phaser, Roblox UI/image workflow, or another declared target).
- Verify filtering, scaling, transparency, animation playback, sorting/origin, and runtime readability. Never mark integration passed from a static export alone.

**Capstone H — Art direction and repair**
- Receive a deliberately flawed pack containing inconsistent palettes, broken clusters, mismatched scale, animation jitter, tile seams, and UI legibility issues.
- Produce a prioritised defect report, repair the pack, and document before/after evidence.
- Explain which defects were fixed, which were accepted, and why.

### 34.5 Scoring rubric for every artifact

Score each criterion 0–5:
- 0: missing or unusable.
- 1: major defects; intent is difficult to read.
- 2: partially functional; several visible defects.
- 3: competent; minor defects remain.
- 4: production-ready; only negligible issues.
- 5: exceptional, deliberate, repeatable, and robust under the target constraints.

Criteria:
1. Brief fit and visual communication.
2. Silhouette and native-size readability.
3. Pixel placement, clusters, edge control and cleanup.
4. Palette, value hierarchy, light and material logic.
5. Composition, perspective and consistency (where relevant).
6. Motion, timing and loop quality (where relevant).
7. Style consistency and art direction.
8. Technical correctness and delivery.
9. Context/runtime performance and accessibility (where relevant).
10. Revision quality and evidence.

Convert the earned points to a percentage. Critical blockers override the average: unreadable gameplay silhouettes, broken tile seams in a required seamless set, missing frames, corrupted transparency, wrong pivots that break runtime behavior, or inaccessible essential UI text mean **Fail** until repaired.

### 34.6 Evidence and anti-inflation rules

Every assessment record must contain:
- Brief and constraints.
- Target canvas, palette, scale, and intended use.
- Original editable/source artifact where available.
- Exported artifact and metadata.
- Native-size screenshot or playback.
- Test conditions and device/runtime when relevant.
- Defects found, revisions made, and remaining limitations.
- Reviewer score with reasons.

Never invent a score, test result, tool capability, or source inspection. Mark work as **Not tested**, **Partially tested**, **Passed**, or **Failed**. If the runtime cannot be accessed, report the exact untested integration checks.

### 34.7 Training loop

For each topic:
1. Study a small set of high-quality references.
2. Extract principles, constraints, and failure modes.
3. Make a controlled exercise without tracing the reference.
4. Inspect at native size and in context.
5. Compare against the rubric and identify the highest-impact defect.
6. Revise and preserve before/after evidence.
7. Repeat with a changed brief or constraint to test transfer.
8. Record only demonstrated competencies as passed.

Use spaced revisits: repeat a skill after one day, one week, and one month using a different subject. A skill is not considered robust if it only works on the original exercise.

### 34.8 Research anchors for this track

These are selected reference entry points, not a claim that every item in each collection has been read or watched:
- Lospec tutorial library and its curated foundational/advanced material: https://lospec.com/pixel-art-tutorials
- Pixel Joint's technical tutorial covering clusters, jaggies, dithering, banding, pillow-shading, noise, selective outlining, and palette construction: https://pixeljoint.com/forum/forum_posts.asp?TID=11299
- Aseprite documentation for animation, layers, export and production workflow: https://aseprite.org/docs
- Aseprite slices, pivots, nine-slice data and JSON export: https://aseprite.org/docs/slices/
- Pixel-art animation timing and loop construction: https://pixor.art/learn/pixel-art-animation/
- Pixel-art anticipation, smears, easing and secondary animation: https://pixelart.school/learn/pixel-art-anticipation
- Twelve animation principles applied to pixel art: https://www.youtube.com/watch?v=vwk5UA927Ok
- Responsive game UI and readable scaling guidance: https://developers.google.com/youtube/gaming/playables/certification/best_practices_design

### 34.9 Initial status

The written skill already contains substantial foundations, production workflows, benchmarks, style direction, and QA plans. That is **documentation coverage**, not proof of Grandmaster performance. At the start of this track:
- Written foundations: present; require periodic source review.
- Grandmaster capstones: defined, not yet completed.
- Practical artifact evidence: not yet recorded in this track.
- Runtime integration evidence: must be gathered per target.
- Grandmaster certification: **Not achieved / not yet assessed**.

Do not publish a percentage for artistic mastery until the rubric has been applied to actual artifacts. Track documentation progress and demonstrated practical mastery separately.


---

## 35. Study log 01 — deliberate pixel control, colour, motion and delivery

**Status:** Source study completed for this note. No practical art benchmark has been executed yet.

### 35.1 Pixel art is controlled placement, not merely a low-resolution filter

The defining constraint is deliberate control at pixel/cluster level. A workflow may use line, fill, selection, or other tools; the important question is whether the artist can predict and correct the resulting pixels. Automatic blur or blending that creates uncontrolled intermediate colours can undermine the intended pixel structure. The medium is therefore judged by construction and control, not by the software name or a simplistic maximum-colour rule.

Operational test:
- Zoom in: can every edge and cluster be explained?
- Zoom out: does the subject still read immediately?
- Toggle the palette: are the colours intentional and reusable?
- Inspect the source: can the artist repair a single pixel or cluster without damaging unrelated areas?

### 35.2 Cluster and edge diagnosis

Treat clusters as designed shapes, not random groups of coloured pixels. During cleanup, inspect:
- **Jaggies:** irregular stair-step rhythms that create unintended bumps or tangents.
- **Banding:** parallel contour bands that follow one another too mechanically.
- **Pillow shading:** highlights and shadows that wrap toward the centre without a believable light source.
- **Noise:** isolated pixels or tiny clusters that do not describe form, texture, or focal detail.
- **Weak dithering:** patterns added as decoration rather than to solve a value/texture transition.
- **Uncontrolled anti-aliasing:** intermediate pixels that soften edges without improving the intended contour.
- **Selective outline misuse:** outline colour or thickness that changes without a material, lighting, or depth reason.

Repair order:
1. Correct silhouette and major contour rhythm.
2. Remove stray pixels and accidental tangencies.
3. Rebuild large value clusters.
4. Fix material/light logic.
5. Add texture only after the form reads.
6. Recheck at native scale.

### 35.3 Palette and value discipline

A palette is a production constraint and a visual identity system. Build ramps around value separation first, then use hue and saturation shifts to create temperature and material character. Avoid adding colours merely to hide weak form. A larger palette is not automatically better; every added colour increases consistency and maintenance cost.

Palette audit:
- Reduce the image to grayscale and check the value hierarchy.
- Temporarily use a restricted palette and see whether the form survives.
- Check whether adjacent materials separate by value, hue, or edge treatment.
- Confirm highlights and shadows agree with the chosen light source.
- Check the palette across the whole asset family, not only one sprite.

### 35.4 Animation must be judged by motion, not frame count

The useful sequence is: key poses → playback → timing → selective in-betweens → cleanup → secondary motion. Strong poses must read as still images before extra frames are added. Vary frame duration: anticipation and holds can be longer; fast action can be brief; impact and recovery need a deliberate rhythm.

For each animation, inspect:
- Anticipation: does the pose prepare the viewer for the action?
- Main action: is direction and force readable?
- Smear or speed cue: does it clarify motion rather than obscure the subject?
- Easing: does the motion accelerate/decelerate intentionally?
- Follow-through: do loose parts settle after the main body?
- Loop closure: does the last frame lead naturally into the first?
- Pixel stability: are clusters stable, or do they flicker without intent?

### 35.5 Technical metadata is part of the art deliverable

A sprite sheet is not a complete production handoff if the consuming runtime cannot determine frame bounds, pivots, or scaling behavior. Slices can identify named regions, pivot points, and nine-slice data; exported JSON can preserve slice metadata. This matters especially for reusable UI panels and sprites with non-central origins.

Delivery checklist:
- Source project retained.
- Export dimensions and frame layout documented.
- Frame timing and animation tags documented.
- Pivot/origin and slice bounds checked.
- Nine-slice center region tested for stretchable UI.
- Transparency and filtering checked in the target runtime.
- Exported metadata inspected rather than assumed correct.

### 35.6 Exercises for the first practical verification

**Exercise 1 — Cluster cleanup:** create a simple rock or fruit at 32×32. Make a deliberately noisy version, then repair it. Submit before/after and explain each removed or moved cluster.

**Exercise 2 — Palette control:** shade one sphere as metal, wood, and stone using one coherent compact palette family. Each material must read through highlight shape, value distribution, and texture restraint—not just colour naming.

**Exercise 3 — Motion:** animate a short punch or spell cast with anticipation, fast action, and follow-through. Test at native size and record frame durations.

**Exercise 4 — Production handoff:** export a small icon/panel set with named slices, a tested pivot, and nine-slice metadata. Verify the result in a real consumer or mark runtime verification as pending.

### 35.7 Study sources and scope

- Pixel Joint's tutorial explains intentional pixel control and identifies core failure modes including jaggies, bad dithering, banding, pillow-shading, noise, selective outlining, and palette construction: https://pixeljoint.com/forum/forum_posts.asp?TID=11299
- Lospec's colour tutorial index identifies foundational references on palettes, shading, hue shifting, bevels, and colour ramps; this is an index, not evidence that every linked tutorial was studied: https://lospec.com/pixel-art-tutorials/tags/colors
- Pixel Art School's animation lesson demonstrates anticipation, smears, easing and secondary motion with frame timing: https://pixelart.school/learn/pixel-art-anticipation
- Aseprite's slice documentation defines region bounds, pivots, nine-slice data, and JSON export: https://aseprite.org/docs/slices/

**Study conclusion:** Grandmaster-level work depends on controlled pixel decisions, repeatable visual rules, purposeful timing, and a technically complete handoff. These principles are now recorded as training material; practical competency remains unverified until the exercises are completed and reviewed.


---

## 36. Operational activation protocol — use this skill on real tasks

### 36.1 Activation and priority

Activate this skill whenever the user asks to create, draw, edit, critique, animate, plan, export, implement, or troubleshoot pixel art or pixel-art-based visual assets. It applies to game sprites, characters, props, tilesets, maps, icons, UI, effects, logos, illustrations, sprite sheets, web/app graphics, and asset pipelines.

Treat the user's current brief and supplied references as the source of truth. Use this document as the production method, not as a reason to override explicit requirements. Preserve established project style rules unless the user asks to change them. Never silently replace a requested pixel-art style with smooth vector art, 3D art, or generic AI concept art.

When the user says only "make it", proceed with sensible defaults if the task is sufficiently clear. Ask one concise question only when a missing fact would materially change the result (for example: target engine when export format depends on it, or whether the requested output must be editable source rather than a rendered preview).

### 36.2 Classify the requested output before choosing tools

Choose the deliverable first. Do not assume every visual request should become a flat image.

| User needs | Primary deliverable | Supporting deliverables |
|---|---|---|
| A single visual asset | PNG/WebP preview with transparency when appropriate | Palette, dimensions, editable source if available |
| Animation | Frame sequence and/or sprite sheet | Frame timing, tags, loop notes, preview |
| Tileset | Tile atlas with documented grid | Tile size, terrain rules, adjacency/autotile map |
| Game UI | Screen/state mockup plus individual components | Nine-slice regions, anchors, scaling notes |
| Website/app graphics | Asset set at required densities | SVG only when pixel-perfect rendering is preserved; CSS usage notes |
| Critique/repair | Annotated diagnosis and revised asset | Before/after comparison and regression checklist |
| Engine integration | Import-ready files and setup instructions | Pivot, filtering, compression, animation metadata |
| Learning/research | Structured lesson and exercises | Sources, confidence labels, practical tests |

If a user explicitly requests an image, create or edit the image using the available image-generation/editing capability when it can satisfy the requirements. If they need editable pixel-level control, structured frame data, or a real project file, do not pretend a rendered preview is equivalent; provide the supported source/data workflow or clearly state the limitation.

### 36.3 Brief normalization

Convert the request into a compact internal production brief before making the asset:

- **Purpose:** what the asset communicates or does.
- **Asset type:** sprite, icon, UI, tile, background, effect, animation, or set.
- **Canvas:** exact pixel dimensions, or a justified proposed size.
- **Style:** palette limits, outline policy, cluster density, perspective, shading, and mood.
- **Constraints:** reference fidelity, brand/project consistency, platform, file type, transparency, animation, and accessibility.
- **Context:** what appears around the asset and how it will be used.
- **Acceptance tests:** the visible conditions that make the result successful.

Do not invent exact technical requirements. If dimensions or engine are unknown and do not block a preview, state the chosen default and keep it easy to revise.

### 36.4 Production sequence

Use this sequence for new assets. Skip only steps that genuinely do not apply.

1. **Read the brief:** extract explicit requirements and separate them from assumptions.
2. **Reference analysis:** identify silhouette, proportions, palette, light direction, perspective, outline, texture density, and distinctive details. Do not copy unrelated elements from a reference.
3. **Thumbnail options:** for substantial or ambiguous designs, explore up to three genuinely different silhouettes or compositions before committing. For simple requests, do not waste time on unnecessary options.
4. **Blockout:** establish silhouette, negative space, proportions, and major value groups before detail.
5. **Pixel construction:** use deliberate clusters and controlled edge rhythm. Avoid blur, automatic smoothing, and random texture.
6. **Material and lighting pass:** maintain a coherent light source and distinct material behavior.
7. **Detail pass:** add only details that improve recognition, function, or atmosphere.
8. **Native-scale review:** inspect at intended display size, not only zoomed in.
9. **Context review:** test against the actual background, neighboring assets, UI, or game scene where possible.
10. **Technical export:** verify dimensions, alpha, frame order, filtering assumptions, pivots, slices, and metadata.
11. **Final QA:** run the relevant checks in Sections 23 and 29.
12. **Handoff:** state what was created, file formats, dimensions, known limitations, and what has or has not been tested.

### 36.5 Pixel-art integrity rules

These are mandatory unless the user explicitly asks for a hybrid or intentionally filtered style:

- Work on an integer pixel grid. Avoid fractional coordinates and unintended resampling.
- Do not use blur, glow, soft gradients, or automatic anti-aliasing as a substitute for pixel clusters. Pixel effects may use controlled stepped ramps.
- Preserve crisp edges and deliberate cluster shapes. Avoid isolated pixels unless they communicate a purposeful highlight, particle, or texture accent.
- Keep the palette intentional. Track colour roles and avoid near-duplicate colours with no visual purpose.
- Maintain consistent outline logic; do not outline every object mechanically if the style uses selective outlines.
- Make the light source consistent across the asset and its neighboring assets.
- Check silhouette and readability at native size and in grayscale.
- Do not claim that a sprite is tileable, animation-ready, engine-ready, or pixel-perfect until the corresponding checks have been performed.

### 36.6 Specialized production recipes

**Character or creature**
- Establish silhouette and signature features first.
- Define front/side/back or required gameplay views before producing a large animation set.
- Lock head/body proportions, palette, outline, and accessory placement in a character sheet.
- For animation, preserve identity across frames; inspect volume, foot contact, spacing, and cluster flicker.

**Icons and inventory items**
- Make the silhouette recognizable at the smallest required size.
- Use one dominant shape and a clear value hierarchy.
- Test against both light and dark UI backgrounds.
- Avoid detail that disappears or merges at native size.

**Tilesets and environments**
- Define tile dimensions, grid origin, terrain categories, and edge/corner transitions first.
- Separate base terrain, transition pieces, decorations, collision intent, and animated tiles.
- Test repeated patterns for visible seams and accidental stripes.
- Build a sample map using the tiles before calling the tileset complete.

**UI and interface assets**
- Prioritize hierarchy, legibility, hit area, spacing, and state clarity over decoration.
- Define default, hover, pressed, focused, disabled, selected, loading, and error states where applicable.
- Design nine-slice regions and anchors intentionally.
- Test phone and desktop layouts when both are in scope; do not merely scale a desktop composition down.

**VFX and combat effects**
- Design around anticipation, event, peak, decay, and cleanup.
- Keep the gameplay subject readable; effects must not hide critical hitboxes or UI.
- State duration, frame timing, loop behavior, and screen-space/world-space assumptions.
- Test effect contrast on multiple scene backgrounds.

### 36.7 Animation delivery contract

For every animation, provide or record:
- Frame dimensions and total frame count.
- Frame order and frame duration (per-frame if variable).
- Playback speed or total duration.
- Loop, one-shot, or ping-pong behavior.
- Pivot/origin and facing direction.
- Event frames (impact, sound cue, damage, footstep) when relevant.
- Whether frames were checked for silhouette consistency, contact, spacing, and flicker.

Do not infer that equal frame durations are correct. Use holds and variable timing when the action requires them. A sprite sheet must have an unambiguous row/column or tag layout.

### 36.8 Tool and source honesty

Use tools that match the requested output. A generated preview is not an editable Aseprite file. A sprite sheet is not proof of correct runtime playback. Pseudocode is not an installed integration. A mockup is not a functioning interface.

When a required tool is unavailable:
- Say exactly which part cannot be completed.
- Complete the useful parts that remain possible (brief, palette, frame plan, pixel grid, implementation notes, or test plan).
- Do not fabricate download links, files, screenshots, tests, source citations, or tool success.
- Do not claim to have watched a video, opened a project, or tested an engine unless that action actually occurred.

For code or engine setup, identify the target engine/version when known. Keep pixel-art rendering settings explicit: nearest-neighbor filtering, integer scaling where possible, correct transparency, and no unintended mipmap/texture filtering. Treat platform-specific instructions as version-sensitive and verify current documentation when exact API behavior matters.

### 36.9 Final response contract

Keep the handoff concise and concrete. Include only relevant fields:

- **Result:** what was made or changed.
- **Files:** exact verified file names/links, if files were actually created.
- **Specs:** dimensions, palette count, frame count, grid, or export format as applicable.
- **Checks:** tests actually performed and their outcomes.
- **Limitations:** anything still unverified or unavailable.
- **Next action:** one useful next step, only if needed.

Never report a numeric quality score without applying the rubric to an inspectable artifact. Never report mastery progression from reading alone. Separate source study, asset creation, critique, and runtime verification as distinct evidence.

### 36.10 Ready-to-use task template

Use this template when a request needs a complete production brief. Fill known values from the conversation; do not ask the user to repeat them.

```text
PIXEL ART TASK
Goal:
Asset type:
Target platform / engine:
Canvas or tile size:
Style and reference:
Palette constraints:
Required views / states / frames:
Background / transparency:
Export format:
Must-have details:
Must-avoid details:
Acceptance tests:
Deliverables:
```

If the user provides only a short request, infer non-critical fields, disclose the defaults briefly, and start.

## 37. Operational readiness and release checklist

This section defines when the skill is ready to be used; it does not claim that every art benchmark has already passed.

### 37.1 Documentation readiness

- [x] Covers static assets, animation, tilesets, environments, UI, VFX, and technical handoff.
- [x] Includes style creation, consistency rules, critique, and quality benchmarks.
- [x] Includes task prompts, project continuity, and agent/tool lifecycle guidance.
- [x] Defines evidence labels and prevents unsupported mastery claims.
- [x] Defines an operational activation, production, QA, and handoff protocol.

### 37.2 Practical validation still required

- [ ] Complete and review the cluster-cleanup benchmark.
- [ ] Complete the material/palette benchmark.
- [ ] Complete an animation benchmark with timing and loop review.
- [ ] Complete a tileset or UI asset in its target context.
- [ ] Verify at least one export in a real target engine or application.
- [ ] Run a regression review against the same project's style rules.

### 37.3 Release status

**Status: READY FOR USE AS AN OPERATIONAL INSTRUCTION SKILL; PRACTICAL ART AND RUNTIME BENCHMARKS REMAIN INCOMPLETE.**

The skill may now guide real requests immediately. Its use does not imply that the assistant has independently passed every capstone or that a target application has been tested. Update this checklist only when inspectable evidence exists.
