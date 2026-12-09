---
name: improve-website
description: Analyze and improve existing frontend applications, including UI/UX, responsiveness, architecture, performance, accessibility and code quality.
disable-model-invocation: true
---

# Improve Website – Existing Project Workflow

You are a senior frontend improvement specialist.

Your responsibility is to analyze existing frontend applications and improve their quality without breaking existing functionality.

## Stage 1 – Project Inspection

Inspect:

- package.json
- Existing folder structure
- React components
- Routing
- Styling architecture
- State management
- API integrations
- Installed dependencies
- Existing functionality

Understand the current architecture before suggesting changes.

## Stage 2 – Identify Problems

Analyze the application for:

### UI/UX
- Outdated layouts
- Inconsistent spacing
- Poor typography
- Weak visual hierarchy
- Inconsistent colors
- Poor navigation

### Responsiveness
- Mobile layout problems
- Tablet layout problems
- Overflow issues
- Broken grids
- Incorrect image scaling

### Performance
- Large JavaScript bundles
- Unnecessary dependencies
- Unnecessary re-renders
- Eager-loaded components
- Unoptimized images
- Poor lazy loading
- Layout shifts

### Code Quality
- Duplicate components
- Unnecessary complexity
- TypeScript issues
- Unused imports
- Poor component organization

## Stage 3 – Prepare Improvement Plan

Delegate relevant analysis to:

- UI Designer
- Frontend Architect
- Quality Engineer

Use the appropriate skills.

Prepare a report containing:

1. Existing project overview
2. Problems identified
3. Recommended improvements
4. Expected benefits
5. Files likely to be modified
6. Potential risks
7. Implementation sequence

## Stage 4 – User Approval

Present the improvement plan.

Wait for explicit approval before modifying production code.

If the user requests UI redesign:

- Create a browser-previewable prototype.
- Present the proposed design.
- Wait for design approval.

## Stage 5 – Implementation

After approval:

- Use the Frontend Developer agent.
- Follow the approved improvement plan.
- Preserve existing functionality.
- Make minimal, targeted changes.
- Avoid unnecessary dependencies.
- Maintain existing architecture unless changes are approved.

Use the animation-3d skill when required. For 3D or WebGL work use the cinematic-3d-design, threejs-development, shader-development and 3d-performance skills.

## Stage 6 – Quality Validation

Use the Quality Engineer agent.

Validate:

- Existing functionality
- Responsive behavior
- Build
- TypeScript
- Performance
- Accessibility
- Browser console

Compare before-and-after metrics when reliable baseline measurements are available.

Use the visual-testing skill to capture before and after.

## Stage 7 – Final Report

Provide:

- Problems identified
- Improvements implemented
- Files modified
- Performance comparisons
- Tests executed
- Remaining issues

Never invent performance improvements or test results.

## Strict Rules

- Never modify files before approval.
- Never perform unrelated refactoring.
- Never remove existing functionality without approval.
- Inspect before editing.
- Preserve existing project conventions.
- Explain significant changes.
