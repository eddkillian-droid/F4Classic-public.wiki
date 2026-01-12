**General Principles (All Locations)**
- Locations should prioritize interaction, readability, and atmosphere over raw size.
- Large, continuous spaces should be avoided unless explicitly justified.
- Segmentation, structure, and performance are first-class concerns.
- Reuse (SCOLs / PackIns) is preferred over one-off clutter where appropriate.
- Every location should be understandable as a place with intent, not just a space to traverse.
----------------------------------------------------------------------------------------------------------------
**Exterior Locations — Standard Workflow**
Exterior work should generally follow these stages:

**1. Concept & Reference**
- Establish visual and thematic intent (references, rough concepts).
- Clarify the role of the location in Fallout 1 terms (town, camp, dungeon, transition space).
- Avoid building without a clear idea of scale and purpose.

**2. Landscape & Environment**
- Shape terrain to support navigation, sightlines, and encounter flow.
- Avoid excessive vertical noise or empty traversal space.
- Environment should reinforce the narrative function of the location.

**3. Primary Structure & Layout**
- Define combat spaces, choke points, and paths intentionally.
- Ensure scale supports interaction rather than spectacle.

**4. Lighting**
- Establish lighting early to define mood and readability.
- Use lightboxes where appropriate.
- Lighting should guide movement and attention, not just decorate.

**5. Clutter & Reuse**
- Populate using SCOLs / PackIns where possible to ensure consistency.
- Avoid over-cluttering.
- One-off clutter should serve a clear purpose.

**6. NPCs, Markers & Interaction**
- Place NPC markers, routes, interactions, and combat setups.
- Locations should feel inhabited or used, even when hostile or abandoned.
- Think in terms of scenarios, not static placement.

**7. NavMesh**
- NavMesh is mandatory and treated as core work, not cleanup.
- NavMesh should support NPC behavior and combat flow.

**8. Optimization**
- Use Occlusion Planes / Boxes where appropriate.
- Apply Multibounds in smaller locations if beneficial.
- Performance considerations should be addressed before review.
----------------------------------------------------------------------------------------------------------------
**Interior Locations**
Interior work follows the same general stages, with added standards:

**Layering & Segmentation**
- Interiors must be segmented into logical sections or levels.
- Avoid single massive interior layers.

**Room Bounds & Portals**
- Use Room Bounds and Portals deliberately.
- These are not optional cleanup steps; they are part of the structure.

**Lighting Discipline**
- Interior lighting must be tightly controlled.
- Lightboxes and deliberate contrast are preferred over uniform illumination.
----------------------------------------------------------------------------------------------------------------
**Quality Expectations**
- Work should aim to be review-ready, not “rough but promising.”
- Meticulousness is expected.
- Standards exist to support quality and collaboration, don't let them stifle your creativity.
----------------------------------------------------------------------------------------------------------------
**Review & Iteration**
- Initial work is reviewed against these standards.
- Feedback focuses on structure, readability, and fidelity.
- Revisions are expected as part of the process.
- Standards themselves may be updated based on lessons learned.
----------------------------------------------------------------------------------------------------------------
Questions:
- How granular should SCOL / PackIn libraries be?
- When is rebuilding preferable to reworking?
- What constitutes “too large” for a single location?
- Which optimizations are mandatory vs situational?