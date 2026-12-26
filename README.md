# Kaos Supplemental UI/UX Registry

A small, versioned shelf of reusable UI, UX, motion, visual composition, accessibility, 3D modeling, and sound-effect references for Kaos specialists. The repository keeps supplemental reference material outside the Kaos runtime and routes a task to only the references that fit its interface and interaction.

## Status and authority

The initial package was `0.1.0`. The current registry draft is `0.5.0` and remains `DRAFT`. All entries are `REFERENCE_ONLY`. They are prompts for contextual design review, not compliance requirements, mandatory styling, architecture decisions, or permission to add a library or dependency.

Use the registry to inform a design already grounded in project requirements, established product identity, accessibility, device and user needs, and the team's technical constraints. Adapt relevant guidance to the project. Do not add another layer of design controls or apply rules mechanically.

## Contents

- `registry/manifest.json` indexes each reference and records a SHA-256 for the exact JSON file.
- `schema/registry-manifest.schema.json` defines the manifest shape.
- `references/` contains the 45 topic reference records, including 3D asset delivery, depth and elevation, and purpose-based icon, logo, effect, and toast guidance, plus the Cloak online-source catalog and routing map.

Animated icon routes distinguish navigation, interaction, and status. Logo routes distinguish brand assets from reveals. Use the effects and notification routes for visual effects and toast behavior. The pagination guide maps eight visual styles to page navigation, carousels, segmented controls, progress and linear steps. Select sources by purpose and target platform.

Human Modeling adds routes for head and bust capture, skin and hair appearance, and facial animation. Use these alongside the general 3D asset guidance. Clip-specific counts are examples and do not establish measurement accuracy.

Sound Effects adds routes for interface feedback, transitions, impacts, ambience, reactions and game events. Check recording rights and review status before selecting a cue.

The routing map is `references/cloak_uiux_reference_routing.json`. The online-source catalog is `references/cloak_uiux_online_sources.json`.

## Source and completeness limits

Reference files are copied without rewriting their contents. Some records came from user-provided excerpts with no source URL; others are marked `partial` or `teaser_only`. Those labels and source fields remain part of the reference. Do not fill missing details from inference. Check the cited official source directly when a claim must be precise, current, or normative. Repository or component examples do not authorize copying code or installing dependencies.

## Updating the registry

Add or revise a reference only with a stable ID, its original source/provenance fields, an accurate category route, and a refreshed SHA-256 in `registry/manifest.json`. Keep the manifest status `DRAFT` until maintainers review completeness, provenance, category mapping, and hash validation. Do not treat editable `main` as a published or trusted distribution for automated consumption.
