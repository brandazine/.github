# CLAUDE.md - AI Assistant Guide for brandazine/.github

This document provides essential context for AI assistants working with this repository.

## Repository Overview

This is the **`.github` repository** for the `brandazine` organization. It is a special GitHub repository that serves as the organization's central configuration hub for:

- **Organization profile** (displayed on the org's GitHub page)
- **Default community health files** (applied to all repos lacking their own)
- **Reusable workflow templates** (for GitHub Actions)
- **Issue and PR templates** (organization-wide defaults)

## Current Repository State

The repository is in its initial setup phase with the following structure:

```
.github/
└── CLAUDE.md                    # This file - AI assistant guidelines
```

## Target Directory Structure

As the repository grows, it should follow this standard `.github` organization structure:

```
.github/
├── CLAUDE.md                    # AI assistant guidelines (current)
├── profile/
│   └── README.md               # Organization profile README (displays on org page)
├── ISSUE_TEMPLATE/
│   ├── config.yml              # Issue template chooser configuration
│   ├── bug_report.md           # Bug report template
│   └── feature_request.md      # Feature request template
├── PULL_REQUEST_TEMPLATE/
│   └── pull_request_template.md # Default PR template
├── workflow-templates/
│   ├── *.yml                   # Reusable workflow templates
│   └── *.properties.json       # Workflow template metadata
├── CONTRIBUTING.md             # Default contributing guidelines
├── CODE_OF_CONDUCT.md          # Community code of conduct
├── SECURITY.md                 # Security policy
├── SUPPORT.md                  # Support resources
└── FUNDING.yml                 # GitHub Sponsors configuration
```

## Key Conventions

### File Naming
- Use **UPPERCASE** for community health files: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`
- Use **lowercase** for template directories: `ISSUE_TEMPLATE/`, `workflow-templates/`
- GitHub Actions workflows use `.yml` extension (not `.yaml`)

### Template Guidelines
- Issue templates should include clear labels and assignees where applicable
- PR templates should prompt for description, testing, and checklist items
- Workflow templates must have accompanying `.properties.json` files with `name`, `description`, and `iconName`

### Markdown Standards
- Use ATX-style headers (`#`, `##`, `###`)
- Include a title and brief description at the top of each document
- Use proper link formatting: `[text](url)`
- Keep line lengths reasonable (under 120 characters for prose)

## Development Workflow

### Making Changes
1. Create a feature branch from the default branch
2. Make changes following the conventions above
3. Test templates by previewing in a test repository if needed
4. Submit a pull request with clear description of changes

### Testing Templates
- **Issue templates**: Create a test issue in a repo using this org's defaults
- **Workflow templates**: Verify YAML syntax and test in a non-production repository
- **Profile README**: Preview using GitHub's markdown preview or commit to see rendered output

### Validation Checklist
- [ ] YAML files are valid (use a YAML linter)
- [ ] Markdown renders correctly
- [ ] Links are not broken
- [ ] Templates include all required frontmatter (for issue/PR templates)

## Important Notes for AI Assistants

### Do's
- Maintain consistency with existing file formats and naming conventions
- Keep templates clear, concise, and actionable
- Include helpful comments in workflow templates
- Update this CLAUDE.md when adding new file types or conventions

### Don'ts
- Don't add repository-specific configurations (those belong in individual repos)
- Don't include sensitive information (secrets, tokens, credentials)
- Don't create overly complex templates - simplicity aids adoption
- Don't modify workflow templates without understanding downstream impacts

### Organization Context
Files in this repository serve as **defaults** that apply across the organization. Changes here affect all repositories that don't override these files locally. Exercise caution when modifying templates, as changes propagate organization-wide.

## Common Tasks

### Adding a New Issue Template
1. Create a new file in `ISSUE_TEMPLATE/` with `.md` extension
2. Include YAML frontmatter with `name`, `description`, `title`, `labels`, and `assignees`
3. Add the template body with clear sections and prompts

### Adding a Workflow Template
1. Create the workflow file in `workflow-templates/` with `.yml` extension
2. Create matching `.properties.json` file with metadata
3. Use `$default-branch` placeholder for branch references

### Updating the Organization Profile
1. Edit `profile/README.md`
2. This content displays on the organization's GitHub page
3. Include relevant information about the organization, key projects, and contact info

## File Reference

| File | Purpose | Scope | Status |
|------|---------|-------|--------|
| `CLAUDE.md` | AI assistant guidelines | This repo | ✅ Exists |
| `profile/README.md` | Organization landing page | Org page only | ⏳ Planned |
| `CONTRIBUTING.md` | Contribution guidelines | All repos (default) | ⏳ Planned |
| `CODE_OF_CONDUCT.md` | Community standards | All repos (default) | ⏳ Planned |
| `SECURITY.md` | Vulnerability reporting | All repos (default) | ⏳ Planned |
| `SUPPORT.md` | Support resources | All repos (default) | ⏳ Planned |
| `FUNDING.yml` | Sponsor button config | All repos (default) | ⏳ Planned |
| `ISSUE_TEMPLATE/*` | Issue creation forms | All repos (default) | ⏳ Planned |
| `PULL_REQUEST_TEMPLATE/*` | PR templates | All repos (default) | ⏳ Planned |
| `workflow-templates/*` | Actions starter workflows | Available in Actions tab | ⏳ Planned |

## Recommended Setup Order

When building out this repository, prioritize files in this order:

1. **`profile/README.md`** - Creates the organization's public face on GitHub
2. **`CONTRIBUTING.md`** - Essential for open source collaboration
3. **`CODE_OF_CONDUCT.md`** - Sets community standards
4. **`SECURITY.md`** - Critical for vulnerability reporting
5. **`ISSUE_TEMPLATE/`** - Standardizes issue reporting across repos
6. **`PULL_REQUEST_TEMPLATE/`** - Ensures consistent PR quality
7. **`workflow-templates/`** - Provides reusable CI/CD patterns
8. **`FUNDING.yml`** / **`SUPPORT.md`** - Additional community files

---

*Last updated: 2026-01-29*
