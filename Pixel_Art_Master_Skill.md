# Pixel Art Master Skill

**Version:** 0.5  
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

## 14. Version history

- **v0.2:** Foundations, tools, Photoshop setup, layers, walk/run/attack animation.
- **v0.3:** Expanded scope to websites, apps, and games; added SPECC planning, pixel quality, UI, export, and delivery guidance.
- **v0.4:** Added further workflow and learning notes.
- **v0.5:** Consolidated the existing skill with structured study notes from Mislav Parts 1–3 and AdamCYounis UI/engine videos, plus a unified cross-platform production workflow.
