# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Agent OS is a meta-framework for AI-driven software development that transforms AI coding assistants into structured, productive developers. It uses spec-driven development workflows with role-based agent specialization and configurable standards enforcement.

## Key Architecture

**Profile-Based System**: The framework uses a hierarchical profile system where profiles inherit from others (e.g., `python` profile inherits from `default`). Each profile contains:
- `agents/` - Specialized AI agent definitions
- `commands/` - Multi-agent and single-agent workflow commands 
- `roles/` - YAML-based role definitions for implementers and verifiers
- `standards/` - Development standards organized by domain (global, backend, frontend, testing)
- `workflows/` - Reusable workflow templates with placeholder replacement

**Dual-Mode Architecture**:
- **Multi-agent mode**: For tools supporting sub-agents (like Claude Code) - orchestrates multiple specialized agents
- **Single-agent mode**: For traditional AI tools - delivers step-by-step prompts

## Common Commands

### Installation & Setup
```bash
# Install Agent OS into a project (run from project root)
~/agent-os/scripts/project-install.sh

# Install with specific profile
~/agent-os/scripts/project-install.sh --profile python

# Update existing installation
~/agent-os/scripts/project-update.sh

# Create custom profile
~/agent-os/scripts/create-profile.sh

# Create custom role
~/agent-os/scripts/create-role.sh
```

### Core Development Workflow Commands
These are the primary commands users invoke for development workflows:

**Specification Process**:
- `/new-spec` - Initialize a new feature specification
- `/create-spec` - Generate detailed specification and task breakdown
- `/implement-spec` - Execute the implementation based on specification

**Product Planning**:
- `/plan-product` - Create product mission, roadmap, and tech stack

### Key Configuration Files

**Main Config**: `/config.yml` - Controls modes, tools, and default profile
**Profile Configs**: `/profiles/{profile-name}/profile-config.yml` - Inheritance and exclusions
**Role Definitions**: `/profiles/{profile-name}/roles/implementers.yml` and `verifiers.yml`

## Development Standards Structure

Standards are organized hierarchically and automatically injected into agent prompts:
- `standards/global/` - Universal coding practices
- `standards/backend/` - API design, database patterns, queries, migrations
- `standards/frontend/` - Components, CSS, accessibility, responsive design  
- `standards/testing/` - Test writing practices

## Template System

The framework uses a powerful template compilation system:
- `{{workflows/path/to/template}}` - Include workflow templates
- `{{standards/pattern}}` - Include standards (supports wildcards like `backend/*`)
- `{{role.field}}` - Role-specific data replacement
- Recursive workflow inclusion with circular reference protection

## Script Utilities

**Common Functions** (`scripts/common-functions.sh`):
- YAML parsing functions for complex hierarchical configurations
- Template compilation with placeholder replacement
- Profile inheritance resolution
- File copying with dry-run support
- Colored output functions

## File Processing Notes

- All agent and command files are compiled at installation time with template replacements
- Profile inheritance allows overriding specific files while inheriting others
- Standards are dynamically injected based on role configurations
- Workflow templates support recursive inclusion for modular reuse

## Development Workflow

1. **Specification Phase**: Initialize spec → Research requirements → Generate detailed spec
2. **Implementation Phase**: Break down tasks → Assign to specialized roles → Execute with standards
3. **Verification Phase**: Run tests → Verify against spec → Update documentation

The system emphasizes spec-driven development where AI agents work from detailed specifications rather than vague requirements, ensuring consistent, quality output.