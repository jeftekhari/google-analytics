# Contributing to Claude Google Analytics Plugin

First off, thanks for taking the time to contribute!

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When you create a bug report, include as many details as possible:

- **Framework** you're using (Next.js, Vue, etc.)
- **Claude Code version**
- **Steps to reproduce**
- **Expected behavior**
- **Actual behavior**
- **Screenshots** if applicable

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- Use a clear and descriptive title
- Provide a detailed description of the proposed functionality
- Explain why this enhancement would be useful

### Adding Framework Support

Want to add support for a new framework? Here's how:

1. Fork the repo and create a branch: `git checkout -b feature/framework-name`
2. Add the framework detection logic in `skills/add-analytics/SKILL.md`
3. Add the implementation template for the framework
4. Test with a real project using that framework
5. Update the README.md with the new framework
6. Submit a PR

### Pull Request Process

1. Update the README.md with details of changes if applicable
2. Follow the existing code style and formatting
3. Write clear commit messages
4. Reference any related issues in your PR description

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR-USERNAME/claude-google-analytics-skill.git
cd claude-google-analytics-skill

# Test with Claude Code
claude --plugin-dir .
```

## Style Guide

### Skill Files

- Use clear, actionable headers
- Include code examples with proper syntax highlighting
- Document edge cases and error handling
- Keep framework-specific code in clearly labeled sections

### Code Templates

- Use TypeScript for all code examples
- Include proper type definitions
- Follow each framework's conventions and best practices
- Add comments explaining non-obvious code

## Questions?

Feel free to open an issue with the "question" label.
