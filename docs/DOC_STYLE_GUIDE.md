# Documentation Style Guide

This guide defines standards for writing, organizing, and maintaining documentation in the MovieList project. All documentation should follow these guidelines to ensure consistency, discoverability, and maintainability.

## Table of Contents

- [Documentation Philosophy](#documentation-philosophy)
- [Documentation Lifecycle](#documentation-lifecycle)
- [File Naming Conventions](#file-naming-conventions)
- [Documentation Structure](#documentation-structure)
- [Writing Style](#writing-style)
- [Formatting Standards](#formatting-standards)
- [Code Examples](#code-examples)
- [Maintenance Guidelines](#maintenance-guidelines)

## Documentation Philosophy

### Core Principles

1. **Write for both humans and AI agents**: Documentation should be clear enough for developers to read and structured enough for AI agents to parse and understand
2. **Documentation lives with code**: Keep docs in the repository, version-controlled alongside code
3. **Examples over descriptions**: Show concrete examples rather than abstract explanations
4. **Keep it current**: Update documentation when code changes
5. **Progressive disclosure**: Provide quick starts for beginners, deep dives for advanced users

### Documentation Goals

- **Discoverability**: Easy to find the right documentation
- **Clarity**: Clear, concise, and accurate information
- **Completeness**: Cover all aspects of the system
- **Maintainability**: Easy to update and keep current
- **Consistency**: Uniform structure and style

## Documentation Lifecycle

All documentation follows a lifecycle from creation to archival. We use file suffixes to indicate the lifecycle stage.

### Lifecycle Stages

#### Short-Lived Documentation (`_S.md`)

**Purpose**: Temporary documentation for specific tasks, experiments, or short-term needs

**Characteristics**:
- Created for a specific purpose or time period
- Expected to become obsolete within weeks or months
- Often task-specific or feature-specific
- Should be archived or deleted when no longer relevant

**Examples**:
- `migration-plan_S.md` - Plan for a specific migration
- `bug-investigation_S.md` - Notes on debugging a specific issue
- `experiment-new-ui_S.md` - Experimental UI exploration notes
- `v2-rollout-plan_S.md` - Short-term rollout planning
- `dependency-upgrade-notes_S.md` - Notes for a specific upgrade

**When to use**:
- Tracking progress on a specific feature or bug
- Documenting experiments or explorations
- Short-term planning or decision-making
- Temporary reference material
- Investigation notes

**Lifecycle**:
```
Create as *_S.md → Use during task → Archive as *_A.md or delete when complete
```

#### Long-Lived Documentation (`_L.md`)

**Purpose**: Permanent or semi-permanent documentation that remains relevant over time

**Characteristics**:
- Core documentation that's always relevant
- Updated regularly but not replaced
- Foundational knowledge or reference material
- Expected to exist for the lifetime of the project

**Examples**:
- `ARCHITECTURE_L.md` - System architecture (permanent reference)
- `DEVELOPMENT_L.md` - Development guide (ongoing reference)
- `API_REFERENCE_L.md` - API documentation (maintained reference)
- `DEPLOYMENT_L.md` - Deployment procedures (ongoing guide)

**When to use**:
- Core project documentation
- Architecture and design documents
- Development guides and references
- Style guides and standards
- API documentation
- Deployment and operations guides

**Lifecycle**:
```
Create as *_L.md → Maintain and update continuously → Keep indefinitely
```

**Note**: Our current core docs (ARCHITECTURE.md, DEVELOPMENT.md, etc.) should be considered long-lived and could be renamed with `_L.md` suffix for consistency, though this is optional for root-level core docs.

#### Archived Documentation (`_A.md`)

**Purpose**: Historical documentation that's no longer actively used but preserved for reference

**Characteristics**:
- Was once relevant but no longer applies
- Kept for historical context or reference
- Not actively maintained or updated
- Should include archival date and reason

**Examples**:
- `migration-plan_A.md` - Completed migration plan
- `old-api-v1_A.md` - Deprecated API documentation
- `legacy-deployment_A.md` - Old deployment process (replaced)
- `experiment-failed-approach_A.md` - Failed experiment (kept for learning)

**When to use**:
- Short-lived docs that are complete
- Deprecated features or approaches
- Superseded documentation
- Historical decisions or explorations
- Failed experiments (for learning)

**Archival format**:
Add an archival notice at the top:
```markdown
# [Original Title]

> **ARCHIVED**: [Date]
> **Reason**: [Why this was archived]
> **Superseded by**: [Link to replacement if applicable]
> **Historical context**: [Why we're keeping this]

[Original content below...]
```

**Lifecycle**:
```
Short-lived or long-lived doc → No longer needed → Add archival notice → Rename to *_A.md
```

### Special Cases

#### Core Documentation (No Suffix)

Root-level core documentation files may omit the `_L.md` suffix for simplicity:
- `CLAUDE.md` - AI agent guide (implicitly long-lived)
- `README.md` - Project README (implicitly long-lived)

#### Docs Directory Core Files

Standard documentation in `/docs/` that are clearly long-lived may omit suffix:
- `ARCHITECTURE.md` (or `ARCHITECTURE_L.md`)
- `DEVELOPMENT.md` (or `DEVELOPMENT_L.md`)
- `STYLE_GUIDE.md` (or `STYLE_GUIDE_L.md`)

**Recommendation**: Use suffixes for consistency, but it's optional for obviously permanent core documentation.

## File Naming Conventions

### General Rules

1. **Use descriptive names**: Clearly indicate the content
2. **Use hyphens for spaces**: `api-reference.md` not `api_reference.md` or `apiReference.md`
3. **Use CAPS for major docs**: `README.md`, `ARCHITECTURE.md`
4. **Lowercase for specific docs**: `deployment-procedures.md`
5. **Add lifecycle suffix**: `_S.md`, `_L.md`, or `_A.md`

### Naming Patterns

```
# Short-lived documentation
feature-implementation-plan_S.md
bug-123-investigation_S.md
database-migration-2024-11_S.md
experiment-tailwind-v4_S.md

# Long-lived documentation
ARCHITECTURE_L.md
API_REFERENCE_L.md
deployment-guide_L.md
testing-strategy_L.md

# Archived documentation
old-api-v1_A.md
migration-2024-01-completed_A.md
experiment-failed-approach_A.md
deprecated-feature-docs_A.md

# Core documentation (suffix optional)
CLAUDE.md
README.md
ARCHITECTURE.md
```

### Examples by Category

**Planning & Design**:
- `feature-x-design_S.md` - Short-term design doc
- `architecture-decisions_L.md` - Long-term design decisions

**Investigations**:
- `performance-investigation_S.md` - Specific performance issue
- `debugging-guide_L.md` - General debugging guide

**Processes**:
- `release-v2-checklist_S.md` - Specific release checklist
- `release-process_L.md` - General release process

**Reference**:
- `api-endpoints_L.md` - API reference (ongoing)
- `old-api-v1_A.md` - Deprecated API (archived)

## Documentation Structure

### Required Sections

Every documentation file should include:

1. **Title** (H1 heading)
2. **Brief description** (1-2 sentences)
3. **Table of Contents** (for docs > 100 lines)
4. **Main content** (organized with H2, H3 headings)
5. **Footer** with metadata

### Standard Template

```markdown
# Document Title

Brief description of what this document covers (1-2 sentences).

## Table of Contents

- [Section 1](#section-1)
- [Section 2](#section-2)
- [Section 3](#section-3)

## Section 1

Content here...

## Section 2

Content here...

## Section 3

Content here...

---

**Document Type**: [Short-lived / Long-lived / Archived]
**Last Updated**: YYYY-MM-DD
**Author**: [Name or "AI Agent" or "Development Team"]
**Status**: [Draft / Active / Archived]
```

### Archival Template

```markdown
# Document Title

> **⚠️ ARCHIVED**: 2025-11-17
> **Reason**: Migration completed successfully
> **Superseded by**: [Link if applicable]
> **Kept for**: Historical reference and lessons learned

[Original content below...]
```

## Writing Style

### General Guidelines

1. **Use active voice**: "Run the command" not "The command should be run"
2. **Be concise**: Remove unnecessary words
3. **Use present tense**: "This function returns" not "This function will return"
4. **Write in second person for instructions**: "You should..." or use imperative "Run..."
5. **Use inclusive language**: "they/them" for generic pronouns

### Tone

- **Professional but approachable**: Friendly without being casual
- **Clear and direct**: No jargon unless necessary
- **Helpful**: Anticipate questions and confusion
- **Consistent**: Maintain the same tone throughout

### Word Choice

**Prefer**:
- "Use" over "utilize"
- "Start" over "initiate"
- "End" over "terminate"
- "Show" over "display"
- "Remove" over "delete" (unless specifically about deletion)

**Technical terms**:
- Use technical terms correctly and consistently
- Define acronyms on first use: "Single Page Application (SPA)"
- Link to external docs for complex concepts

## Formatting Standards

### Headings

```markdown
# H1 - Document Title (only one per document)

## H2 - Major Section

### H3 - Subsection

#### H4 - Minor Subsection

##### H5 - Rarely used
```

**Rules**:
- Only one H1 per document
- Don't skip levels (H1 → H3)
- Use sentence case: "Getting started" not "Getting Started"
- Keep headings concise (< 60 characters)

### Lists

**Unordered lists** for non-sequential items:
```markdown
- First item
- Second item
  - Nested item
  - Another nested item
- Third item
```

**Ordered lists** for sequential steps:
```markdown
1. First step
2. Second step
   1. Substep
   2. Another substep
3. Third step
```

**Guidelines**:
- Use `-` for unordered lists (not `*` or `+`)
- Capitalize first word of each item
- End with period if item is a complete sentence
- Don't end with period if item is a fragment
- Maintain parallel structure

### Emphasis

```markdown
**Bold** for important terms, UI elements, filenames
*Italic* for emphasis or introducing new terms
`Code` for inline code, commands, variables
```

**Examples**:
- Click the **Save** button
- The *repository* is where code lives
- Run `npm install` to install dependencies

### Links

```markdown
[Link text](URL)
[Internal link](#heading-id)
[Relative link](./other-doc.md)
```

**Guidelines**:
- Use descriptive link text (not "click here")
- Link to specific sections when possible
- Use relative links for internal docs
- Check links when updating docs

### Code Blocks

Use fenced code blocks with language specification:

````markdown
```typescript
function example() {
    return "Hello";
}
```

```bash
npm install
php artisan serve
```

```php
class Example {
    public function method() {
        // Code here
    }
}
```
````

**Guidelines**:
- Always specify language for syntax highlighting
- Keep examples short and focused
- Include comments for complex logic
- Show complete, runnable examples when possible

### Tables

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data     | Data     | Data     |
| Data     | Data     | Data     |
```

**Guidelines**:
- Use tables for structured data comparison
- Keep tables simple (< 5 columns)
- Use lists for simple information
- Ensure tables are readable in plain text

### Callouts and Admonitions

Use blockquotes for callouts:

```markdown
> **Note**: Additional information that's helpful but not critical

> **Warning**: Important information to prevent errors

> **Tip**: Helpful suggestions or best practices

> **Important**: Critical information that must not be missed
```

## Code Examples

### Example Quality

**Good examples**:
- Complete and runnable
- Follow project style guide
- Include necessary imports
- Show realistic use cases
- Include comments for complex logic

**Example structure**:

```markdown
### Example: Creating a New Component

Here's how to create a new React component:

```tsx
// resources/js/components/example-component.tsx
import { ReactElement } from "react";
import { Card } from "@/components/ui/card";

interface ExampleProps {
    title: string;
    description: string;
}

export default function ExampleComponent({
    title,
    description
}: ExampleProps) {
    return (
        <Card>
            <h2>{title}</h2>
            <p>{description}</p>
        </Card>
    );
}
```

**Usage**:

```tsx
<ExampleComponent
    title="Hello"
    description="This is an example"
/>
```
```

### Good vs Bad Examples

Use ✅ and ❌ to show best practices:

```markdown
```tsx
// ✅ Good: Proper TypeScript types
interface User {
    id: number;
    name: string;
}

// ❌ Bad: Using any
interface User {
    id: any;
    name: any;
}
```
```

## Maintenance Guidelines

### Keeping Documentation Current

1. **Update with code changes**: When code changes, update relevant docs
2. **Review periodically**: Review docs quarterly for accuracy
3. **Archive obsolete docs**: Move completed short-lived docs to archive
4. **Track changes**: Note significant updates in document footer
5. **Version alignment**: Keep docs aligned with code version

### Document Lifecycle Management

#### Weekly
- Review short-lived docs for completion
- Archive completed task docs
- Delete unnecessary drafts

#### Monthly
- Review long-lived docs for accuracy
- Update examples with current code
- Check links for broken references

#### Quarterly
- Audit all documentation
- Archive deprecated features
- Update version information
- Review and improve unclear sections

### Archival Process

When archiving a document:

1. Add archival notice at top of document
2. Rename file with `_A.md` suffix
3. Update any links pointing to this document
4. Add entry to archive index if it exists
5. Commit with clear message: `docs: archive [doc name] - [reason]`

### Deletion Guidelines

Delete documentation when:
- Short-lived doc is complete and has no historical value
- Draft was never finished and is no longer relevant
- Duplicate content exists elsewhere
- Information is completely obsolete with no reference value

**Before deleting**:
- Ensure no other docs link to it
- Consider if it has historical value (if yes, archive instead)
- Document deletion in commit message

## Documentation Directory Structure

### Organization

```
docs/
├── README.md                          # Documentation index
├── DOC_STYLE_GUIDE.md                 # This file
├── ARCHITECTURE.md (or _L.md)         # Long-lived architecture docs
├── DEVELOPMENT.md (or _L.md)          # Long-lived dev guide
├── STYLE_GUIDE.md (or _L.md)          # Long-lived code style guide
├── api/
│   ├── endpoints_L.md                 # API endpoint reference
│   └── authentication_L.md            # Auth documentation
├── guides/
│   ├── deployment_L.md                # Deployment guide
│   └── testing_L.md                   # Testing guide
├── planning/
│   ├── feature-x-plan_S.md            # Short-lived feature plan
│   └── migration-strategy_S.md        # Short-lived migration plan
└── archive/
    ├── old-deployment_A.md            # Archived deployment docs
    ├── completed-migration_A.md       # Archived migration plan
    └── ARCHIVE_INDEX.md               # Index of archived docs
```

### Directory Guidelines

- **Root docs/**: Core documentation and guides
- **Subdirectories**: Organized by topic or category
- **archive/**: All archived documentation
- Keep structure shallow (max 2-3 levels deep)
- Use clear directory names

## Examples

### Short-Lived Documentation Example

**Filename**: `database-migration-2024-11_S.md`

```markdown
# Database Migration Plan - November 2024

Plan for migrating user authentication tables to support OAuth providers.

## Timeline

- Start: 2024-11-15
- Completion target: 2024-11-30

## Migration Steps

1. Create OAuth provider table migration
2. Update User model with relationships
3. Test in development environment
4. Deploy to staging
5. Monitor for 1 week
6. Deploy to production

## Rollback Plan

[Rollback procedures...]

---

**Document Type**: Short-lived
**Last Updated**: 2024-11-15
**Author**: Development Team
**Status**: Active
```

### Long-Lived Documentation Example

**Filename**: `API_REFERENCE_L.md`

```markdown
# API Reference

Complete reference for the MovieList API endpoints.

## Table of Contents

- [Authentication](#authentication)
- [Movies](#movies)
- [Users](#users)

## Authentication

[Auth documentation...]

## Movies

### GET /api/movies

[Endpoint documentation...]

---

**Document Type**: Long-lived
**Last Updated**: 2024-11-17
**Author**: Development Team
**Status**: Active
```

### Archived Documentation Example

**Filename**: `v1-api-endpoints_A.md`

```markdown
# API Endpoints (v1)

> **⚠️ ARCHIVED**: 2024-11-17
> **Reason**: API v1 deprecated in favor of v2
> **Superseded by**: [API_REFERENCE_L.md](./API_REFERENCE_L.md)
> **Kept for**: Supporting legacy clients during transition period

Complete reference for deprecated v1 API endpoints.

[Original content...]

---

**Document Type**: Archived
**Last Updated**: 2024-11-17
**Author**: Development Team
**Status**: Archived
```

## Best Practices Checklist

Before committing documentation:

- [ ] File has appropriate lifecycle suffix (`_S.md`, `_L.md`, or `_A.md`)
- [ ] File is in correct directory
- [ ] Title (H1) is clear and descriptive
- [ ] Table of contents included (if > 100 lines)
- [ ] Code examples are complete and runnable
- [ ] All links work correctly
- [ ] Language is clear and concise
- [ ] Formatting is consistent
- [ ] Footer includes metadata
- [ ] Spell check passed
- [ ] No sensitive information included

---

**Document Type**: Long-lived
**Last Updated**: 2025-11-17
**Author**: AI Agent
**Status**: Active
