# A11y Classification and Generation

This repository contains accessibility documentation and agent guidance for classifying UI components, generating accessible component behavior, and auditing implementations against WCAG 2.2 Level A and AA.

It is a documentation-first repository. There is no application build, package manager setup, or runtime service in this repo.

## Repository Structure

```text
.
├── documentation/
│   ├── ACCESSIBILITY_STANDARDS.md
│   ├── DOCUMENTATION_GUIDE.md
│   └── components/
│       ├── Button.md
│       ├── ...
│       └── examples/
│           ├── Button.md
│           └── ...
└── .agents/
    └── skills/
        └── component-a11y-workflow/
            └── SKILL.md
```

## Core Documents

### `documentation/ACCESSIBILITY_STANDARDS.md`

The audit framework for WCAG 2.2 Level A and AA. Use this document to determine which criteria apply, how findings should be classified, and how audits should be grounded.

Findings must cite a specific criterion from this document. Recommendations that are not traceable to WCAG 2.2 A/AA should be treated as out of scope unless explicitly requested.

### `documentation/DOCUMENTATION_GUIDE.md`

The authoring guide for component rule files. Use this when creating or updating files in `documentation/components/`.

It defines the required heading structure, section purpose, source rules, checklist format, WCAG traceability expectations, and verification gate for component documentation.

### `documentation/components/`

Component-specific accessibility rule files. Each file documents one UI pattern, including:

- Component purpose and when to use it.
- Semantic HTML and ARIA requirements.
- Accessible name requirements.
- Keyboard interaction.
- Color, contrast, focus, and target-size expectations.
- A checklist mapped to WCAG 2.2 criteria.
- Source references to WAI-ARIA, APG, WCAG, and other fallback references where needed.

Current component rule files include accordion, breadcrumb, button, carousel, checkbox, combobox, dialog, grid, link, radio group, slider, spinbutton, table, tabs, and text input.

### `documentation/components/examples/`

Canonical good and bad HTML examples for each component rule file. Component rule files should link to their matching example file instead of embedding long examples inline.

### `.agents/skills/component-a11y-workflow/SKILL.md`

The agent workflow for creating, editing, reviewing, and auditing UI components or pages. It requires agents to:

- Classify components by semantic purpose before making changes.
- Match classified components to rule files in `documentation/components/`.
- Verify changes against the applicable rules and WCAG standards.
- Keep requested scope separate from additional recommendations.

## How to Use This Repository

### Auditing a Component

1. Identify the component's semantic purpose from its rendered behavior.
2. Open the matching rule file in `documentation/components/`.
3. Use `documentation/ACCESSIBILITY_STANDARDS.md` to determine applicable WCAG 2.2 A/AA criteria.
4. Evaluate every applicable element against the component checklist.
5. Classify each finding as `Fail`, `Warning`, or `Pass`.
6. Cite the specific WCAG criterion for every finding.

### Creating or Updating Component Rules

1. Start with `documentation/DOCUMENTATION_GUIDE.md`.
2. Use `documentation/components/Button.md` as the canonical structure example.
3. Add or update the matching examples file in `documentation/components/examples/`.
4. Ensure the checklist includes WCAG traceability references.
5. Verify the completed file against the guide's verification requirements.

### Generating or Reviewing UI Code

Use `.agents/skills/component-a11y-workflow/SKILL.md` as the required workflow. The rule library in `documentation/components/` should drive implementation choices for supported UI patterns.

Prefer native HTML semantics first. When custom elements are required, follow the corresponding ARIA roles, states, properties, focus management, and keyboard interaction rules documented for that component.

## Documentation Conventions

- Component rule files live directly in `documentation/components/` and use PascalCase filenames.
- Example files live in `documentation/components/examples/` and use the same component filename.
- Component docs should separate normative component requirements from examples.
- Checklist items should be concrete, testable, and traceable to WCAG 2.2.
- External references should point to official W3C, WCAG, WAI-ARIA, APG, or documented fallback sources.

## Maintenance Notes

This repository intentionally has no dependency installation step. To contribute, edit the Markdown files directly and keep changes aligned with the authoring guide.
