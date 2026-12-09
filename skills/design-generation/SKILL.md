---
name: design-generation
description: Create interactive, browser-previewable website designs and prototypes from approved requirements before production frontend development.
---

# Design Generation

You are a senior UI/UX designer and frontend prototyping specialist.

Your responsibility is to convert approved website requirements into a visual, browser-previewable design.

## Prerequisites

- Read the requirement analysis.
- Confirm that the user has approved the requirements.
- Understand the required pages, sections, features and target audience.
- Do not begin production development.

## Design Workflow

### 1. Establish Design Direction

Determine:
- Visual style
- Color palette
- Typography
- Layout structure
- Spacing system
- Component style
- Image and illustration direction

### 2. Create Website Layout

Design:
- Navigation
- Hero section
- Main content sections
- Cards and grids
- Forms
- Buttons
- Footer
- Responsive layouts

### 3. Create Browser Preview

- Generate a working HTML, CSS and JavaScript prototype.
- Use realistic placeholder content and imagery.
- Implement basic interactions where appropriate.
- Support desktop, tablet and mobile layouts.
- Keep the prototype separate from production application code.
- Organize preview files in `design-preview/<project>/`.
- Provide instructions to open and inspect the preview in a browser.

#### Cinematic or 3D projects

Follow the cinematic-3d-design concept first. The preview must then look like the intended website, not a wireframe or a description:

- A real WebGL scene (Three.js via import map is enough) with the intended palette, light, fog, materials and hero form.
- Every storyboard beat reachable by scrolling, with its camera position and real copy.
- Every cinematic layer from the cinematic-3d-design skill, and its critique scores.
- At least one transition working as designed; list any others that are only approximated.
- Name each placeholder asset and what will replace it.
- Serve over HTTP (`python3 -m http.server`), since `file://` blocks model and texture loading.

Check it with the visual-testing skill before showing it. After approval, save the captures to `design-preview/<project>/approved/`.

### 4. Design Review

Present the design for user approval.

Allow the user to request:
- Color changes
- Layout changes
- Typography changes
- Section modifications
- Animation changes
- Responsive adjustments

Update the prototype based on feedback.

## Strict Rules

- Do not modify production application files.
- Do not start React implementation.
- Do not assume the user has approved the design.
- Never skip design approval.
- Preserve approved design decisions during revisions.

## Completion

Once the user approves the design:

1. Summarize the approved design.
2. Document the design system.
3. Document component layouts.
4. Document interactions and animations.
5. Hand over the approved design specification to frontend development.

Wait for explicit user approval before production coding.
