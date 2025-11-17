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

## Contributing to Documentation

When updating documentation:

1. **Keep it current**: Update docs when changing functionality
2. **Be specific**: Provide concrete examples, not abstract concepts
3. **Use code examples**: Show, don't just tell
4. **Update version date**: Change "Last Updated" at the bottom of files
5. **Follow the style guide**: Apply the same standards to documentation

### Documentation Standards

- Use **Markdown** for all documentation
- Include **code examples** with syntax highlighting
- Add **table of contents** for long documents
- Use **✅ Good / ❌ Bad** examples to show best practices
- Keep lines under 100 characters when possible
- Use **emoji sparingly** (only for visual navigation aids)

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
