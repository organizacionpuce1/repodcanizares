# Contributing to repodcanizares

Thank you for your interest in contributing to this project! This document provides guidelines for contributing.

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on what is best for the community

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in [Issues](https://github.com/organizacionpuce1/repodcanizares/issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (OS, version, etc.)

### Suggesting Enhancements

1. Check existing issues and pull requests
2. Create a new issue describing:
   - The enhancement
   - Use cases
   - Potential implementation approach

### Pull Requests

1. **Fork and Clone**
   ```bash
   git clone https://github.com/YOUR-USERNAME/repodcanizares.git
   cd repodcanizares
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**
   - Follow the coding standards
   - Write clear commit messages
   - Add tests if applicable
   - Update documentation

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "[feat] Brief description of changes"
   ```

5. **Push to GitHub**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create Pull Request**
   - Go to the repository on GitHub
   - Click "New Pull Request"
   - Provide a clear description
   - Link related issues

## Development Workflow

1. **Branching Strategy**
   - `main` - Production-ready code
   - `feature/*` - New features
   - `bugfix/*` - Bug fixes
   - `hotfix/*` - Urgent fixes

2. **Commit Message Format**
   ```
   [type] Brief description
   
   Detailed explanation if needed
   
   Refs: #issue-number
   ```
   
   Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

3. **Code Review**
   - All PRs require review
   - Address feedback promptly
   - Keep discussions focused and professional

## Style Guidelines

### General
- Use clear, descriptive names
- Comment complex logic
- Keep functions focused and small
- Follow DRY (Don't Repeat Yourself)

### Language Specific
(To be added based on project language)

## Testing

- Write tests for new features
- Ensure all tests pass before submitting PR
- Aim for high code coverage

## Documentation

- Update README.md for user-facing changes
- Update technical documentation for architecture changes
- Add inline comments for complex code

## Questions?

If you have questions:
- Check the [Project Plan](PLAN.md)
- Open an issue for discussion
- Contact the repository maintainer

---

Thank you for contributing! 🎉
