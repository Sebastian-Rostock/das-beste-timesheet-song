# CATS — SVG Architecture

*Modular Musical Worlds & Interactive Dramaturgy — v7.8*

Status: Working design; implementation and integration testing pending.

## 1. Purpose

Create a coherent, progressively expandable ensemble rather than a row of complete album covers. Each kitten brings an individual musical world. Attention makes that world grow.

## 2. Asset architecture

Each genre provides an independent rectangular background, a transparent character and optional independent LET'S GO! / AGAIN? expressions. Props are optional stage elements; costumes primarily serve the backstage gallery. A shared project title connects the ensemble. Genre names may be available as accessible labels without dominating the artwork.

Background masters are full-bleed, with lateral reserves and no baked-in boundaries or neighboring genres. Keep perspective, lighting and ground plane compatible with the character. Initial portrait format 4:5 is a design experiment, not a fixed requirement.

## 3. Dynamic boundaries

Use SVG clip paths for hard boundaries or masks with gradients for soft boundaries. Define boundary positions in shared stage coordinates; neighboring worlds follow the same boundary geometry. An initial inclination of approximately 15 degrees from vertical is optional and adjustable. Keep the outer stage clipped. Preserve image aspect ratios; reveal more scenery on expansion rather than stretching images.

For soft transitions, overlap adjacent worlds and use complementary opacity weights or an opaque underlying layer to avoid unintended dark seams. A shared base can support intentional atmospheric gaps. Do not rely on two independently fading layers to produce a seamless crossfade automatically.

Optional transition overlays (neon, mist, dust) may enhance individual worlds. Pair-specific transition artwork is an exception, not a dependency for adding or reordering genres.

## 4. Focus choreography

In the neutral state, all worlds share the stage. On hover or keyboard focus, the selected world may expand while adjacent boundaries move coherently. The character may gain scale, contrast or prominence; others recede without losing their identities. Keep the overall stage footprint stable and avoid accidental clipping of ears, tails and props.

LET'S GO! appears as the triumphant expression; AGAIN? may follow after a short delay as the humorous realization of recurrence. Each is independently positioned and animated. Timing, movement and scale are artistic parameters to test, not fixed standards. Cancel pending animations when focus changes.

## 5. Progressive expansion

Use a genre manifest or equivalent data structure with stable identifiers, asset paths, accessible names, optional expression paths and composition parameters. Derive stage positions and boundaries from the ordered collection, not hard-coded neighbor pairs. Adding a genre should not require rerendering existing backgrounds. For many genres or narrow screens, consider a scrollable or paginated presentation rather than indefinitely shrinking every kitten.

## 6. Asset delivery

Preserve original masters and export optimized publication derivatives from them. Use WebP with alpha where needed; choose dimensions after measuring maximum rendered size including focus and device pixel density. Use SVG for functional typography, masks, effects and icons. Test glow edges, compression and loading performance on the actual stage.

Illustrative layout (adapt to the existing repository):

```text
assets/
  characters/
  backgrounds/
  typography/
  props/
  transitions/   # optional
```

## 7. Interaction and deployment

Support keyboard focus, pointer hover and touch selection with equivalent access to the musical worlds. Provide a clear way to dismiss selection; keep focus order logical and visible. Expose meaningful accessible names and the expressions as text equivalents. Respect prefers-reduced-motion by removing nonessential movement and delays. Avoid automatic audio playback.

A standalone SVG opened as a document and an inline SVG in an HTML page have different capabilities from an SVG embedded as an image. External raster references and scripts may be restricted in image contexts, including repository README rendering. Test the actual publication environment. Prefer a static self-contained fallback for the README and an interactive HTML/inline-SVG presentation for the full experience if needed. Keep publication paths and packaging compatible with the chosen host.

## 8. Integration review

Test neutral and focused states, boundary overlap, narrow and wide layouts, insertion and reordering of genres, alpha edges, maximum enlargement, keyboard and touch interaction, reduced motion and static fallback. Check actual loading behavior. Record pending checks separately from artistic asset selection.

See [Visual Canon](prompts/VISUAL_CANON.md), [Production Guidelines](prompts/PRODUCTION_GUIDELINES.md) and [FAQA](prompts/FAQA_GUIDELINES.md).

**Different cats. Different worlds. Same mission. MIAU.**

## 9. Future Design Exploration — The Golden Seam

An optional decorative boundary system may visually connect the individual musical worlds through a shared golden ornamental frame.

- Slightly inclined, organically curved boundaries.
- Warm champagne-gold tones with restrained ornamental highlights and sparkles.
- A shared geometric path defining both adjacent image masks and the visible ornament.
- Synchronized movement of masks and ornament during character focus.
- Subtle, optional light animations.
- Genre-independent visual identity.
- No additional dependencies between individual background assets.

The Golden Seam is a future design exploration, not a mandatory production requirement. Its implementation shall not require modifications to existing background master assets.

*The musical worlds may differ. Every masterpiece deserves a golden frame.*
