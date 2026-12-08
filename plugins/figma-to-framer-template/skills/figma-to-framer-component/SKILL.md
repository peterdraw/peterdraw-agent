---
name: figma-to-framer-component
description: Build a standalone, interactive Framer component (slider, showcase, tabs, carousel, hotspot card, pricing toggle and similar) from a Figma frame and its annotations, with dummy slides generated in Figma, responsive variants, editable controls and a demo page. Use for a single component that lives outside a full website template; use figma-to-framer-template for whole sites.
---

# Figma frame to standalone Framer component

Goal: turn one Figma component frame into a Framer component that matches the design, works on its own in any project, animates the way the designer described, and is easy to edit from the Framer properties panel. Typical use: components sold on the Framer Marketplace, components for a UI kit, or interactive blocks the team reuses across client sites.

This is not a website build. Do not create site pages beyond one demo page, site-wide SEO, CMS detail pages, a Design System page or a `design-system` skill, and do not hand off to `framer-agent-template`. If the user gives a whole website, use `figma-to-framer-template` instead.

Requirements:
- Official Figma MCP server connected (`create_session` first, then `get_design_context`, `get_screenshot`, `get_metadata`; `use_figma` and `generate_image` to add dummy slides; load the Figma `figma-use` skill before any `use_figma` call and `figma-design-to-code` before `get_design_context`).
- Official Framer MCP server connected (`open_project`, `exec`, `read_docs`).
- A Figma frame link and a Framer project. If no project is given and the Framer MCP offers `create_project`, create one named after the component ("<Component name> Component"); otherwise ask for a blank project link. This is the only thing worth asking up front.

Talk to the user in the language they write in (Peterdraw: usually Indonesian). Never use em dashes in messages; use commas or parentheses.

Run end to end without stopping to ask. Decide open questions from the Figma data and the annotations, record each in an Assumptions log, and report it at the end. Stop only if an MCP is missing, a link cannot be opened, or the user asked for review mode ("tanya dulu", "review mode").

## Non-negotiable rules
These come from earlier builds. Check every one before reporting done:
1. **The annotations are the spec.** The behaviour written by the designer (frame description, annotations, dev notes, comments, or the user's message) decides the interaction. Read all of them before planning. Every sentence of it must map to something you built, or to an entry in the Assumptions log.
2. **Figma stays the source of truth, also for dummy content.** When Figma shows one slide (one material, one testimonial, one product) but the component implies more (progress bars, a list of titles, Prev / Next), add the missing slides in Figma first, then build from Figma. Never invent content only in Framer.
3. **One component, all states inside it.** Slides, tabs and breakpoints are variants of a single `ComponentNode`, created with `tree.createVariant`. Never build separate frames or separate components per slide.
4. **Every element that changes is present in the primary variant.** Replicas cannot get new children. Put all slide layers in the primary, then change `opacity`, `scale`, `top`, `visible` or text per variant.
5. **Motion comes from variant transitions, not from code.** A smooth spring on the variants (for example `transition: { type: "spring", duration: "0.9s", bounce: 0 }`) animates every property that differs between variants: crossfades, scale, and vertical scrolling of a list. Write a code component only when variants cannot express it (drag with momentum, autoplay with pause on hover, an unknown number of items) and log why.
6. **Everything the buyer would change is a control.** Each slide's text and images are component variables ("Title 1", "Description 1", "Image 1", "Background 1"...), bound to the layers, with alt text on every image. Labels and headings shared by all slides get one variable each. Colors the buyer would brand (accent, surface, text) become color variables when the component is meant for other people's projects.
7. **Responsive by variant set.** Build a Desktop set first (Desktop 1..N), then Tablet and Phone sets (Tablet 1..N, Phone 1..N) as variants of the matching Desktop slide with layout overrides. Navigation inside a set stays inside that set (Phone 2 goes to Phone 3, never to Desktop 3). The root fills its parent (`width: "1fr"`, `maxWidth` from Figma, `height: "auto"`); never a fixed page width on the instance.
8. **Navigation must close the loop.** Prev on slide 1 goes to slide N and Next on slide N goes to slide 1, in every set. Progress bars, dots and active titles must match the slide on every variant.
9. **Accessible controls.** Prev / Next and tabs are frames with `cursor: "pointer"`, `ariaLabel` ("Previous material", "Next material") and a role of button; decorative images have short alt text, content images descriptive alt text.
10. **The component must stand alone.** Build it in its own project, never by pasting from a template project. If anything was copied or inserted from another project, convert every external instance with `tree.makeExternalComponentLocal(node, { replaceAll: true })`, then remove leftover `ExternalModuleNode`s from that project and their `VirtualReferenceNode`s in the Assets folders (`tree.remove`). Check with `api.components.list().external` and a walk for instances whose `component` is external: only Framer's own icon sets may remain. Color and text styles used by the component must be local to the project.

## Workflow

### 1. Read the Figma frame and the annotations
- `create_session` with the file key, then `get_design_context` (with screenshot) on the frame. If the response is sparse, request the visible child nodes in parallel.
- Collect the behaviour notes: the frame's description and annotations from `get_design_context`, `get_comments` on the file, and anything the user pasted. Write them down as a numbered behaviour list.
- Measure: frame width and max width, paddings, gaps, radii, text styles (family, size, weight, line height), colors, icon set, image sizes and aspect ratios, and which elements change per slide versus stay fixed.
- If the file also has Tablet or Phone frames, use them. If not, derive them (step 2) and log it.

### 2. Plan the component
Write a short plan before building:
- **Content model**: number of slides N (from progress segments, list length, tabs or the annotation; otherwise 5) and the fields per slide (title, description, image, background, icon...).
- **What changes per slide and how**: for every changing element, the technique from the table below.
- **Breakpoints**: Desktop (Figma size, usually 1200 to 1440 wide), Tablet (810), Phone (390). For each, the layout change (columns to stack, which card goes first, sizes, hidden decorations).
- **Controls**: the full variable list with names in the order they appear in the panel (shared fields first, then slide 1 fields, slide 2 fields...).

Technique table (pick per element, mix freely):
| Behaviour in the annotation | Build |
| --- | --- |
| Image or card content changes on Next / Prev | Stack one layer per slide inside a clipped frame (`position: "absolute"`, inset 0). The active slide has `opacity: 1, scale: 1`, the others `opacity: 0` and a slight scale (0.94 for content images, 1.08 for backgrounds) so the spring gives a soft zoom crossfade. |
| Text scrolls from bottom to top when the slide changes (an active title in a list) | A window frame with `overflow: "clip"` and a fixed height of the visible lines; inside it a vertical list of all titles, `position: "absolute"`, whose `top` moves up by one line height per slide (for example 60, 30, 0, -30, -60 px for a 30px line with the active line centered). Fade the inactive lines by distance (1, 0.8, 0.35, 0.12). |
| Text replaces itself (title, description) | Simplest: one text layer per field whose `text` binding switches per variant (`tree.ref("Title 2", comp)` on variant 2, and so on). For a visible crossfade or vertical slide, stack one text layer per slide instead and animate `opacity` plus `top` or `translateY`. |
| Progress bar or dots | One segment per slide; fill color per variant (active segment dark, others light), or a single fill bar whose width changes per variant. |
| Tabs that pick a slide | Each tab gets `onTap: SET_VARIANT` to its slide in the same set; the active tab style changes per variant. |
| Auto-advance | Avoid unless the annotation asks for it; if it does, use a code component or a timed `onAppear` transition and log it. |

### 3. Add dummy slides in Figma
Only for slides Figma does not design. Load the Figma `figma-use` skill first.
- Duplicate the designed slide frame N-1 times next to it, named "Slide 2"..."Slide N", so the structure stays identical.
- Write copy in the same tone, length and casing as the real slide (a title within one or two words of the original's length, a description of similar length). Keep it on the template's topic.
- Generate images with `generate_image` (or reuse images from the same file) matching the original's subject, crop, lighting and background, and place them in the same image frames.
- Keep a Dummy content list (slide, field, value, image prompt) for the report. Screenshot the Figma slides to check them before moving on.

### 4. Build in Framer
- `open_project`, follow its instructions, and load Framer's project skills (`style`, `component`, `breakpoint`, `project-organization`) with `api.skills.load` in one program.
- Upload all images of all slides with `tree.assetReference` in one `Promise.all`.
- Create text styles and color styles only for the demo project if the component uses them; the component itself must still look right in a project that has none of them (rule 6).
- Create the `ComponentNode`, insert the primary variant frame first, then create variables with `tree.var` and bind every layer.
- Build the primary variant as Desktop slide 1 with every slide layer present (rule 4). Set the root `fill: null` unless Figma has a background, because new primary variants get `#FFFFFF`.
- Create Desktop 2..N with `tree.createVariant`, then override only what changes per slide. Give every variant its own canvas position so ground nodes do not overlap.
- Create the Tablet and Phone sets as variants and apply layout overrides on each (direction, order with `tree.move` on the replica, widths, heights, paddings, font sizes through text styles or overrides).
- Wire Prev, Next and tabs with `onTap: [{ action: "SET_VARIANT", controls: { variant: <target id> } }]` per variant, following rule 8. Build a table of every variant with its Prev and Next targets and check it in a read-only program.
- Set the spring `transition` on every variant root.
- Hover states on buttons: `hoverEffect` or a hover gesture variant on a small button component; if a fill darkens, switch the text to a light color too.

### 5. Demo page
- One page ("Home" or the component name) with the component instance centered in a section with a neutral background, `width: "1fr"`, on Desktop, Tablet and Phone breakpoints, the variant set per breakpoint (Desktop 1, Tablet 1, Phone 1).
- Site title: the component name; meta description of at least 2 sentences describing what the component does; page heights from `tree.screenshot` of each breakpoint.
- File the component, styles and any code files in Assets folders (`VirtualFolderNode` plus `VirtualReferenceNode`).

### 6. Verify
- Screenshot every variant (all slides on all breakpoints) and compare each with the Figma slide: sizes, spacing, alignment, image crops, the active line sitting exactly in the window, progress state.
- Read the onTap table and confirm every Prev and Next target, including the wrap-around.
- Stress test: the longest title and description from the dummy content, one very long title, a missing optional image. Nothing may overflow or clip text.
- Gesture variants and interactions cannot be screenshotted; check them by reading node values, and tell the user to confirm the motion in Preview.

### 7. Report
Send in the user's language:
- What was built, with the demo page link and screenshots of slide 1 on each breakpoint.
- The behaviour list from step 1 with how each line was implemented.
- The controls list (what the buyer can edit).
- The Dummy content list, so the designer can keep or replace it in Figma and Framer.
- The Assumptions log.
- What stays with the designer: confirming the motion in Preview, the remix or copy link, and the Marketplace listing (search Framer's current component submission requirements before listing them).

## Worked example (Peterdraw content showcase)
Figma `9SHW8Kswl3ke04UgF39LjU`, frame `1:193` ("Component", 1440 x 778): a Left card (interior photo with a list of material names) and a Right card (label, heading, material image, icon, title, subtitle and a Slide control with Prev, a five-segment bar and Next). Annotation: Next and Prev show the other materials; the Right card content changes, and the active title in the Left card follows it with a bottom-to-top scroll; other slides use dummy content generated in Figma.

Built in Framer as "Material Showcase" (Kaayu project, component `yhI2VBvUg`), illustrating the level of detail, not defaults:
- 15 variants: Desktop 1..5, Tablet 1..5, Phone 1..5. Variables Title 1..5, Description 1..5, Image 1..5, Background 1..5.
- Left card: five stacked backgrounds (active `opacity 1, scale 1`, others `opacity 0, scale 1.08`) and a 148px clipped "Materials Window" holding the title list, whose `top` goes 60, 30, 0, -30, -60 px across slides 1 to 5, with line opacities 1, 0.8, 0.35, 0.12 by distance.
- Right card: five stacked material images (others `opacity 0, scale 0.94`); one title and one description layer whose binding switches per variant (Title 2 and Description 2 on slide 2, and so on); five progress segments, the active one Legacy Wood and the rest Cashmere Sand.
- Every variant root has `transition: spring 0.9s, bounce 0`. Prev on Desktop 1 targets Desktop 5, Next on Desktop 5 targets Desktop 1, and the same inside the Tablet and Phone sets. Phone stacks the cards vertically.

## Framer MCP API notes
- `tree.insert(type, id, { parent, index, ...attrs })`; the id may be renamed, read `renamedIds`.
- New ComponentNode: insert the primary variant frame first, then call `tree.var`; calling `tree.var` on an empty component creates a 200x200 white "Variant" that cannot be removed.
- Variants: `tree.createVariant(primaryId, id, { gesture: null, name: "Desktop 2" })`; hover states with `gesture: "hover"`. Replica layers are patched through their own ids (`variantId + nodeId`); never insert into a replica.
- Variable bindings: `tree.ref(variable, componentId)`; image variables take `{ src: assetReference, alt }`.
- `aspectRatio` needs a non-auto width and height: set a fixed height first, then `aspectRatio`.
- `overflowX` is rejected; use `overflow: "clip"` or `"auto"`.
- `gridColumnCount` cannot be dynamic and grid span `"all"` collapses; use stacks with per-variant overrides.
- Component events (when a child component such as a reusable slider control fires Prev / Next): an `eventhandler` variable, `onTap: TRIGGER_EVENT` inside the child, and on the instance the key `$control__<eventVarId>` with `SET_VARIANT`.
- Effects are node properties: `appearEffect`, `loopEffect`, `hoverEffect`, `codeOverride` (see `references/script/node-properties`).
- A thrown error does not undo earlier writes in the same program; re-read before retrying. Keep programs focused and verify with screenshots. Gesture variants cannot be screenshotted.
