# CATS — Production Guidelines

*Modular Artwork & Asset Production Standard*

| Document Information | Value |
|---|---|
| Document ID | CATS-PG-0078 |
| Version | 7.8 |
| Scope | Cover artwork, character assets, costumes, environments, props and typography |
| Responsibility | CATS Production Department |
| Approval Authority | Chief Feline Design Officer (CFDO) |
| Status | Working standard |

---

## 1. Purpose

These guidelines define a consistent, reproducible and modular production workflow for the visual assets of the project "Das beste Timesheet".

The objective is to communicate the emotional identity of each musical style through independent creative interpretation, then enable consistent and reusable modular assets based on the approved artwork.

Production shall be conducted with the utmost seriousness.

## 2. Separation of Creative Specifications

The production process distinguishes between the following specification layers:

- **Lore:** Narrative identity and fictional world.
- **Visual Canon:** General visual principles.
- **Cover Prompt Generator:** Translates musical style tags into an original, self-contained cover prompt.
- **Cover Template:** Optional structure for the resulting prompt; not a mandatory level of detail.
- **Image Prompt:** Asset-specific visual requirements.
- **Render Query:** Instructions for executing a production task.
- **Reference Assets:** Approved visual design references.
- **Quality Assurance:** Evaluation and release criteria.

These layers complement one another but shall not unnecessarily duplicate their contents.

## 3. Direction & Casting

Art direction and character casting are independent creative layers.

The individual kitten may change between musical styles and productions. During creative cover production, the composition, camera perspective, costume, setting and rendering style may also be freely reinterpreted, provided the musical identity and narrative spirit remain recognizable.

Preserve deliberate, approved shot specifications where applicable; an intentionally chosen rear view shall not become a portrait merely because facial expressions were mentioned.

Once a cover master is approved, its character, wardrobe and prop design establish continuity for the associated modular asset set. Their pose, framing and perspective may vary according to the asset's purpose.

The kitten is not the constant. The mission is.

## 4. Reference Hierarchy

Explicit project constraints and the general Visual Canon define the shared identity.

### Phase A — Creative Cover Production

Use musical style tags, the Core Concept and Visual Canon to derive a new, self-contained cover prompt. The approved asset-specific brief and prompt determine the intended artistic direction. Leave unspecified details to creative interpretation.

Historical artwork is not a mandatory design specification. For the new private production line, generate from text alone, without attaching historical or workplace-generated images.

### Phase B — Modular Asset Production

The following hierarchy applies when generating related assets:

1. Explicitly approved asset-specific production requirements, including the scope of each reference.
2. The asset-specific image prompt and render query (task and output requirements).
3. Approved visual reference assets, within their designated scope.
4. General Visual Canon.
5. Creative interpretation of unspecified details.

A reference defining wardrobe and character appearance does not automatically define camera perspective, composition or pose. The approved design itself shall not be changed inadvertently by generic prompt wording.

Unresolved contradictions shall be clarified before production. A prompt explicitly adapted to an approved asset design takes precedence over an outdated technical draft.

## 5. Reference Hygiene & Iterative Rendering

Only approved artwork may serve as an authoritative visual reference for downstream asset generation.

Rejected renderings may be retained for documentation and analysis, but must not be used as visual references for subsequent generation attempts.

When a rendering exhibits fundamental visual or stylistic deficiencies, revise the underlying prompt specification. In Phase A, restart from the current stand-alone text prompt without rejected or historical images. In Phase B, restart from the last approved references within their intended scope.

A fresh rendering session is recommended when previous attempts may influence subsequent results.

Avoid cumulative image-to-image correction chains that may reinforce unwanted visual features, introduce artifacts or cause gradual design drift.

Prefer traceable prompt-driven generation over repeated corrective rendering.

Use only source material authorized for the intended production and publication. Keep the provenance of prompts and reference assets traceable. Assets or prompt material with unresolved usage permissions shall not enter the active private production chain until clarified. Use fictional, non-branded props; exclude confidential or employer-specific material. Independent generation records provenance but is not, on its own, a determination of usage rights.

## 6. Prompt Engineering

Prompts shall distinguish between:

- Mandatory visual requirements.
- Approved design characteristics.
- Flexible creative details.
- Explicit exclusions.
- Technical output requirements.

Avoid contradictory instructions.

Do not specify facial expressions when the intended camera perspective excludes visibility of the face.

Describe emotions through posture, silhouette, composition and atmosphere whenever appropriate.

Prefer targeted revisions when adapting a proven prompt that is authorized and appropriate for the intended task. For original creative cover production, start with musical style tags and the Cover Prompt Generator rather than reconstructing historical images.

Keep cover prompts concise and focused on meaningful art direction. Do not define downstream asset details prematurely. In contrast, modular asset prompts shall be sufficiently precise to preserve approved designs and technical usability.

Use an independent render query to identify the task, attachments, reference scope and output requirements; do not copy all visual specifications into the query.

## 7. Production Sequence

### Phase A — Creative Production

1. Collect authorized musical style tags and define the desired emotional direction.
2. Use the [Cover Prompt Generator](COVER_PROMPT_GENERATOR.md) to create a self-contained English cover prompt, guided by the [Visual Canon](VISUAL_CANON.md) and optionally the [Cover Template](COVER_TEMPLATE.md).
3. Generate original artwork privately from text alone, preferably in a fresh session. As a practical starting point, create two independent renderings; this is a recommendation, not a required quota.
4. Select the most emotionally compelling result and perform proportionate artistic and technical review under the [FAQA Guidelines](FAQA_GUIDELINES.md).
5. Approve the cover master and record its prompt, generation provenance and review. If the result is not convincing, revise the prompt and restart from text rather than using a rejected image as a new reference.

**Transition:** Only after approval for reference use does the new cover become the authoritative design reference for the corresponding asset set. Artistic selection alone is insufficient if required checks or usage clarification remain pending.

### Phase B — Modular Production

6. Define, generate and approve the character asset from the approved cover; adapt camera perspective and pose to the banner. Record individual details not visible in the cover.
7. Generate and approve costume and prop assets using the cover and, where helpful, the approved character asset.
8. Generate background assets and check compatibility with the stage composition.
9. Produce independent typographic expressions where required; use editable SVG or transparent raster assets according to their purpose.
10. Assemble composite artwork and interactive presentations.
11. Perform final quality assurance.
12. Release approved publication assets.

Independent assets may be produced in parallel where no unresolved design dependencies exist. Not every cover needs a complete modular asset set: produce these assets where the banner, gallery or another defined use requires them.

Emotional impact takes precedence over avoidable perfectionism in Phase A. Phase B additionally requires fitness for the intended technical use. Further iterations are justified by meaningful creative or production-related deficiencies, not simply by the availability of another render.

## 8. Character Assets

Character assets intended for modular composition shall include the complete character.

Ears, paws, footwear, tail and required accessories must remain within the image boundaries.

The approved character identity and wardrobe design shall be preserved.

Camera perspective and pose may differ from the cover when required by the intended use.

Individual characteristics not visible in the cover artwork shall be defined and approved during character production.

Transparent backgrounds shall contain a genuine alpha channel.

Avoid embedded ground shadows unless explicitly required.

## 9. Costume Assets

Costume assets shall faithfully reproduce the approved wardrobe design.

Preserve characteristic colors, materials, seams, closures, proportions and construction details.

Costumes shall be presented without their performers unless otherwise specified.

Hangers shall comply with applicable feline design requirements.

The wardrobe department is not authorized to redesign costumes without approval.

## 10. Background Assets

Backgrounds shall preserve the characteristic visual world of the respective musical style.

They shall provide sufficient compositional space for separately positioned character assets.

Lighting direction, perspective and ground plane shall support subsequent compositing.

Avoid embedded characters and separately managed foreground elements.

Album typography shall remain independent of background artwork.

Produce each musical world as an independent, full-bleed rectangular environment, with sufficient lateral scenery for cropping and expansion. A 4:5 portrait composition is an initial working option, not a mandatory format. Keep the foreground suitable for character placement and coordinate the ground plane, perspective and lighting with the approved character.

Do not bake diagonal boundaries, neighboring genres or mandatory transparent edge fades into the background master. The SVG controls visible width, inclination and soft transitions. Optional transition assets may be produced later for specific artistic needs. See [SVG Architecture](../SVG_ARCHITECTURE.md).

## 11. Prop Assets

Props shall preserve their approved appearance across all related assets.

Shape, proportions, materials, colors and characteristic details shall remain consistent.

Props intended for modular use shall be fully visible and independently compositable.

Smartcard illumination shall remain visually convincing without compromising the readability of the object.

## 12. Typography & SVG Production

Shared titles, interface labels and other functional typography should preferably be implemented as editable vector graphics. Genre-specific expressive lettering may instead be generated as transparent raster artwork when this better conveys the musical identity.

Produce LET'S GO! and AGAIN? as independently compositable expressions, with exact wording, coherent visual identity and distinct emotional gestures. Use approved references within their scope. The genre name is optional as visible artwork; retain an accessible textual identification in the presentation.

Use native SVG elements, vector paths, gradients and filters where appropriate.

Organize independently positioned or animated elements into meaningful groups.

Preserve editable source text where practical. Convert text to paths in distribution variants when required for consistent rendering.

Interactive presentations shall support keyboard interaction and reduced-motion preferences.

Provide a static presentation variant for environments that restrict SVG interaction.

Typography is not merely textual information. It is the visual voice of each musical interpretation.

## 13. Master Files & Publication Assets

Preserve unmodified master artwork.

Perform sharpening, color correction, retouching, resizing and format conversion on derivative copies.

Recommended formats:

| Purpose | Format |
|---|---|
| Original rendering | Original lossless format, where available |
| Transparent character and prop assets | PNG |
| Optimized publication artwork | WebP |
| Icons and functional typography | SVG |
| Expressive raster typography | Original master; WebP with alpha for publication |
| Layered image composition | XCF |
| Production specifications | Markdown |

Never overwrite an approved master with a processed publication derivative.

Derive publication assets from the best available master, not from repeatedly recompressed derivatives. Select resolution and compression according to the maximum intended display size, focus enlargement and device pixel density. Preserve genuine alpha where required and inspect soft edges against the actual stage. Optimize only after the composition establishes its needs; no fixed pixel dimensions or quality settings are mandatory.

## 14. Versioning & Traceability

Maintain a traceable relationship between:

- Prompt version.
- Render query.
- Reference assets and their designated scope (or explicitly record that none were used).
- Source and permission status relevant to the intended use, and generation context (e.g. private production, model/version if known).
- Generated artwork.
- Quality assurance decision.
- Publication derivative.

Record significant production changes.

Historical prompts and artwork may be retained separately for documentation, subject to applicable permissions; they shall not automatically become active production references.

Exact pixel-level reproducibility is not assumed for generative image production.

## 15. Release Management

Only assets approved for their intended use may enter the corresponding official production asset library. Reference approval and publication approval can be documented separately.

Approval shall be performed according to the Feline Asset Quality Assurance Guidelines.

Changes to the approved character identity, wardrobe or visual direction within an associated asset set require renewed approval. A new independent cover may introduce a new visual direction and casting and will receive its own approval.

A visually appealing rendering is not automatically a production-ready asset.

## 16. Feline File Identification

Use a stable genre identifier in snake_case, e.g. `retro_synth_wave`, across style pages, music prompts, image prompts, publication assets and workflows.

The asset category is identified by its containing directory. For multiple assets of the same category, append a meaningful suffix, e.g. `arabian_trap-lets_go.webp` and `arabian_trap-again.webp`. Public filenames identify the approved result; alternative renderings and numbered prompt versions remain in the private production archive. General standards and manuals retain their established uppercase filenames.

Keep file references relative to the repository location of the referring document. Check affected links when moving or renaming files.

> Jede musikalische Welt verfügt über eine eindeutige Genre-ID. Identische Aktenzeichen innerhalb unterschiedlicher Fachverzeichnisse stellen keinen Verwaltungskonflikt dar, sondern sind Ausdruck einer geordneten modularen Produktionsarchitektur.

## 17. Resolution Reserve for Feline Thumbnails

For the genre overview, use square WebP thumbnails with a recommended resolution of 256 × 256 pixels and a nominal display size of 128 × 128 CSS pixels. This allows for higher-density displays while retaining a compact presentation. Select compression according to actual visual quality and file size; approximately 85 on a conventional WebP quality scale is a reasonable starting point, not a mandatory setting.

Derive thumbnails directly from the approved cover master or a suitable high-resolution derivative, never by upscaling an existing low-resolution thumbnail. Store them in `styles/thumbs/` using the respective genre identifier. Verify readability and character appeal at the intended display size.

> Die Verkleinerung einer Darstellerin darf nicht mit einem vermeidbaren Verlust ihrer Niedlichkeit einhergehen.

## 18. Standardized Feline Line Termination

Use UTF-8 and LF line endings for repository text files, including Markdown, TXT, JSON, CSS, JavaScript and SVG. Platform-specific files may use another line ending where technically necessary. Binary assets must not undergo text or line-ending normalization.

Define applicable rules through the repository's `.gitattributes` configuration. When normalizing existing files, separate mechanical line-ending changes from creative and editorial revisions in Git wherever practical.

> Jede Textzeile endet mit einem normgerechten Line Feed. Eine zusätzliche Wagenrückführung ist nur aus nachgewiesenen betrieblichen Gründen zulässig.

## 19. Controlled Variation (2×2 Method)

The preferred asset production workflow consists of two
independently generated prompts, each rendered twice.

- The Visual Canon defines the stable creative identity.
- Prompt variation explores different creative interpretations.
- Render variation explores different visual executions.
- Final selection is based on coherence, emotional impact
  and suitability for the intended purpose.

The 2×2 method is a preferred exploration strategy,
not a mandatory production quota.

An approved masterpiece does not require three additional
masterpieces merely to satisfy procedural requirements.

## 20. Protection of Creative Curiosity

The joy of discovery, experimentation and creation
is a production objective in its own right.

Unplanned insights, spontaneous enthusiasm and
production-related laughter are explicitly encouraged.

Occasional goosebumps do not require separate
approval by Feline Art & Quality Assurance.

## 21. Creative Direction and Render Prompt Preservation

Creative direction and executable render prompts
represent distinct levels of asset specification.

- Creative direction describes the intended identity,
  appearance, purpose and emotional character.
- Render prompts describe the concrete visual and
  technical realization of that intent.

Both should be preserved whenever available.

Creative direction files use the suffix `-direction.md`.
Approved render prompts retain the canonical asset name.

Historical assets are not required to provide
retrospectively reconstructed production documents.

## 22. Knowledge Continuity and Single Source of Truth

The project repository preserves not only its creative
outputs but also the knowledge required to continue
their development.

Documentation should enable both human collaborators
and AI-assisted production systems to understand the
established creative identity, production methods,
technical architecture and relevant design decisions.

- Maintain a single authoritative source for each rule,
  convention and design principle.
- Reference existing definitions rather than duplicating them.
- Preserve creative intent alongside technical implementation.
- Distinguish approved standards from experimental ideas.
- Document meaningful decisions and their rationale.
- Avoid relying on undocumented conversational context.

A new collaborator should be able to continue production
without having participated in the project's previous
development sessions.

Documentation is a means of preserving knowledge,
enabling collaboration and maintaining creative continuity.

## 23. Exploration Before Consolidation

Early prototypes prioritize the validation of creative
intent, functional behavior and user experience.

Implementation details may remain provisional while
the desired behavior is still being explored.

Once the intended experience has been validated,
the implementation should be consolidated through
appropriate architectural review, refactoring,
documentation and testing.

Essential architectural constraints, security and
data integrity must nevertheless be respected
throughout development.

The purpose of a prototype is to discover what
should be built before perfecting how it is built.

---

*Different cats. Different costumes. Same mission.*

**7.8 — Production with the utmost seriousness.**

[Prompt overview](README.md) · [Visual Canon](VISUAL_CANON.md) · [FAQA](FAQA_GUIDELINES.md)
