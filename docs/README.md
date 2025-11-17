# MovieList Documentation

Welcome to the MovieList documentation! This directory contains comprehensive guides for developers and AI agents working on the MovieList project.

## Documentation Structure

### 📖 [ARCHITECTURE.md](./ARCHITECTURE.md)
**System architecture and technical design**

Covers:
- Overall system architecture and component interactions
- Technology stack details (Laravel, React, Inertia.js)
- Data flow and request lifecycle
- Database schema
- Security considerations
- Performance optimization strategies
- Deployment architecture

**Read this to understand**: How the system is built and how components work together.

### 🛠️ [DEVELOPMENT.md](./DEVELOPMENT.md)
**Development workflows and practical guides**

Covers:
- Getting started and environment setup
- Available commands (npm, artisan, etc.)
- Step-by-step guides for common tasks
- Code patterns and examples
- Database operations
- Testing and debugging
- Troubleshooting common issues

**Read this to learn**: How to work with the codebase and complete common development tasks.

### 📐 [STYLE_GUIDE.md](./STYLE_GUIDE.md)
**Coding conventions and best practices**

Covers:
- TypeScript/React coding standards
- PHP/Laravel coding standards
- CSS/Tailwind conventions
- File organization and naming
- Code formatting rules
- Git commit conventions
- Code review checklist

**Read this to ensure**: Your code is consistent with project standards.

### 📝 [DOC_STYLE_GUIDE.md](./DOC_STYLE_GUIDE.md)
**Documentation standards and lifecycle management**

Covers:
- Documentation philosophy and goals
- Documentation lifecycle (`_S.md`, `_L.md`, `_A.md` conventions)
- File naming conventions
- Writing style and formatting standards
- Code example best practices
- Maintenance and archival guidelines

**Read this before**: Writing or updating any documentation.

## For AI Agents

If you're an AI agent working on this codebase, start with the root-level **[CLAUDE.md](/CLAUDE.md)** file, which provides:
- Quick reference guide for AI agents
- Project overview and key features
- Common tasks and workflows
- Best practices for AI development
- Links to detailed documentation

## Quick Links

### Getting Started
1. Read [CLAUDE.md](/CLAUDE.md) for an overview
2. Follow [DEVELOPMENT.md](./DEVELOPMENT.md) to set up your environment
3. Review [STYLE_GUIDE.md](./STYLE_GUIDE.md) before writing code
4. Refer to [ARCHITECTURE.md](./ARCHITECTURE.md) when making architectural decisions

### Common Tasks
- **Adding a new page**: See [DEVELOPMENT.md → Creating a New Page](./DEVELOPMENT.md#creating-a-new-page)
- **Creating a component**: See [DEVELOPMENT.md → Creating a Reusable Component](./DEVELOPMENT.md#creating-a-reusable-component)
- **Understanding the tech stack**: See [ARCHITECTURE.md → Technology Stack](./ARCHITECTURE.md#technology-stack)
- **Styling guidelines**: See [STYLE_GUIDE.md → CSS/Tailwind Style](./STYLE_GUIDE.md#csstailwind-style)

### Code Quality
- **Before committing**: Run `npm run lint && npm run format:check && npm run types`
- **Commit message format**: See [STYLE_GUIDE.md → Git Conventions](./STYLE_GUIDE.md#git-conventions)
- **Code review checklist**: See [STYLE_GUIDE.md → Code Review Checklist](./STYLE_GUIDE.md#code-review-checklist)

## Project Overview

MovieList is a self-hosted web application for managing a shared movie watchlist. Built with:
- **Backend**: Laravel 11 (PHP 8.0+)
- **Frontend**: React 19 + TypeScript 5.7
- **Bridge**: Inertia.js 2.1
- **UI**: Radix UI + Tailwind CSS 4.0
- **Build**: Vite 7

## Documentation Philosophy

Our documentation follows these principles:

1. **Comprehensive**: Covers all aspects of development
2. **Practical**: Includes real examples and code snippets
3. **Consistent**: Uses uniform formatting and structure
4. **Accessible**: Written for both humans and AI agents
5. **Maintainable**: Updated alongside code changes

## Documentation Lifecycle

All documentation in this project follows a lifecycle management system using file suffixes to indicate the document's intended lifespan and status.

### Naming Conventions

**IMPORTANT**: All documentation created in the `docs/` directory **MUST** use the appropriate lifecycle suffix:

#### Short-Lived Documentation (`_S.md`)

Use for **temporary** documentation that will be archived or deleted after completion:

```
feature-implementation-plan_S.md
bug-investigation-notes_S.md
migration-checklist_S.md
experiment-results_S.md
```

**When to use**:
- Task-specific planning documents
- Bug investigation notes
- Feature implementation plans
- Experiment documentation
- Migration or deployment checklists
- Temporary reference material

**Lifecycle**: Create → Use → Archive (rename to `_A.md`) or Delete when complete

#### Long-Lived Documentation (`_L.md`)

Use for **permanent** or **semi-permanent** documentation that will be maintained over time:

```
API_REFERENCE_L.md
deployment-guide_L.md
testing-strategy_L.md
troubleshooting_L.md
```

**When to use**:
- Core reference documentation
- API documentation
- Architecture and design docs
- Development guides
- Style guides
- Operational procedures

**Lifecycle**: Create → Maintain and update continuously → Keep indefinitely

#### Archived Documentation (`_A.md`)

Use for documentation that is **no longer actively used** but kept for reference:

```
completed-migration_A.md
old-api-v1_A.md
deprecated-feature_A.md
experiment-failed-approach_A.md
```

**When to use**:
- Completed short-lived documentation
- Deprecated feature documentation
- Superseded guides
- Failed experiments (kept for learning)
- Historical decisions

**Lifecycle**: Add archival notice → Rename with `_A.md` suffix → Keep for historical reference

### Core Documentation Exception

Root-level and primary documentation files may **optionally** omit the `_L.md` suffix:
- `CLAUDE.md` (implicitly long-lived)
- `README.md` (implicitly long-lived)
- `ARCHITECTURE.md` (could be `ARCHITECTURE_L.md`)
- `DEVELOPMENT.md` (could be `DEVELOPMENT_L.md`)
- `STYLE_GUIDE.md` (could be `STYLE_GUIDE_L.md`)

### Quick Reference

| Suffix | Type | Purpose | Example |
|--------|------|---------|---------|
| `_S.md` | Short-lived | Temporary docs for specific tasks | `migration-plan_S.md` |
| `_L.md` | Long-lived | Permanent reference documentation | `API_REFERENCE_L.md` |
| `_A.md` | Archived | Historical/completed documentation | `old-deployment_A.md` |
| *(none)* | Core | Root-level core documentation only | `CLAUDE.md`, `README.md` |

**See [DOC_STYLE_GUIDE.md](./DOC_STYLE_GUIDE.md) for complete details on documentation standards.**

## Contributing to Documentation

When creating or updating documentation:

### Required Steps

1. **Choose the correct location**: Always write documentation in the `docs/` directory
2. **Use appropriate lifecycle suffix**:
   - `_S.md` for short-lived/temporary docs
   - `_L.md` for long-lived/permanent docs
   - `_A.md` for archived docs
3. **Follow the documentation style guide**: See [DOC_STYLE_GUIDE.md](./DOC_STYLE_GUIDE.md)
4. **Keep it current**: Update docs when changing functionality
5. **Be specific**: Provide concrete examples, not abstract concepts
6. **Use code examples**: Show, don't just tell
7. **Update version date**: Change "Last Updated" at the bottom of files

### Documentation Standards

**Read [DOC_STYLE_GUIDE.md](./DOC_STYLE_GUIDE.md) for complete guidelines.**

Key standards:
- **Location**: All documentation must be in `docs/` directory
- **Naming**: Use lifecycle suffixes (`_S.md`, `_L.md`, `_A.md`)
- **Format**: Use Markdown with proper structure
- **Examples**: Include code examples with syntax highlighting
- **Structure**: Add table of contents for long documents
- **Style**: Use **✅ Good / ❌ Bad** examples for best practices
- **Brevity**: Keep lines under 100 characters when possible
- **Emoji**: Use sparingly (only for visual navigation aids)

### Before Committing Documentation

- [ ] File is in `docs/` directory (or root for core docs)
- [ ] File has appropriate lifecycle suffix
- [ ] Document follows [DOC_STYLE_GUIDE.md](./DOC_STYLE_GUIDE.md)
- [ ] Code examples are complete and tested
- [ ] All links work correctly
- [ ] Metadata footer is updated
- [ ] Commit message follows format: `docs: [description]`

## Additional Resources

### External Documentation
- [Laravel Documentation](https://laravel.com/docs)
- [React Documentation](https://react.dev/)
- [Inertia.js Documentation](https://inertiajs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Radix UI Documentation](https://www.radix-ui.com/)

### Project Files
- [README.md](/README.md) - Project README
- [package.json](/package.json) - JavaScript dependencies and scripts
- [composer.json](/composer.json) - PHP dependencies
- [tsconfig.json](/tsconfig.json) - TypeScript configuration

## Support

### For Developers
- Check documentation in this directory
- Review existing code for patterns
- Run diagnostics: `php artisan about`, `npm run types`

### For AI Agents
- Always read [CLAUDE.md](/CLAUDE.md) first
- Follow the [STYLE_GUIDE.md](./STYLE_GUIDE.md) strictly
- Use the TodoWrite tool to track multi-step tasks
- Commit and push changes when complete

## Version History

| Version | Date       | Description                           |
|---------|------------|---------------------------------------|
| 1.0.0   | 2025-11-17 | Initial documentation structure       |

---

**Maintained by**: MovieList Development Team
**Last Updated**: 2025-11-17
