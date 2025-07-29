# Contributing to Flowcase

We welcome contributions to Flowcase! This guide will help you understand how to contribute effectively to the project.

## 🌟 Ways to Contribute

There are many ways to contribute to Flowcase:

- **Code contributions** - Bug fixes, new features, performance improvements
- **Documentation** - Improve guides, fix typos, add examples
- **Testing** - Help establish automated testing framework
- **Bug reports** - Report issues and help reproduce problems
- **Feature requests** - Suggest new functionality
- **Community support** - Help other users in discussions

> [!HELP_WANTED]
> **High Priority Contributions:** Automated testing framework, LDAP integration, and password management improvements are particularly needed and would be highly valuable.

## 🚀 Getting Started

### Quick Contribution Checklist

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a feature branch** from main
4. **Make your changes** with clear commit messages
5. **Test thoroughly** (manual testing required currently)
6. **Submit a pull request** with detailed description

### Development Setup

See our [Development Guide](Development-Guide.md) for detailed setup instructions, including:
- Docker environment setup
- Code organization and standards
- Testing procedures (currently manual)
- Build and deployment processes

## 🧪 Testing and Quality

### Current Testing Approach

> [!WARNING]
> **Manual Testing Required:** Flowcase does not yet have automated testing. All contributions must include thorough manual testing with documented test procedures.

**Testing Requirements:**
- Test all modified functionality
- Verify edge cases and error handling
- Test with different user permission levels
- Verify admin panel functionality if relevant
- Test container lifecycle operations

**Documentation in PRs:**
Include in your pull request description:
- What functionality was tested
- Test procedures followed
- Screenshots/logs of successful tests
- Any edge cases considered

### Future Testing Framework

We're planning to implement:
- Unit tests for core functionality
- Integration tests for API endpoints
- End-to-end tests for user workflows
- Automated testing in CI/CD pipeline

> [!CONTRIBUTE]
> **Help Wanted:** Setting up the testing framework is a high-impact contribution opportunity. Experience with pytest, Flask testing, or Docker testing would be valuable.

## 📋 Contribution Guidelines

### Code Standards

- **Python Code**: Follow PEP 8 style guidelines
- **JavaScript**: Use consistent formatting and ES6+ features
- **HTML/CSS**: Semantic markup and responsive design
- **Documentation**: Clear, comprehensive, and up-to-date

### Commit Message Format

Use conventional commits format:
```
type(scope): brief description

More detailed explanation if needed.
Include context about what and why, not just what.

Fixes #issue_number
```

**Types:**
- `feat` - New features
- `fix` - Bug fixes  
- `docs` - Documentation changes
- `test` - Adding/updating tests
- `refactor` - Code restructuring
- `style` - Formatting changes
- `chore` - Maintenance tasks

### Pull Request Process

1. **Clear Description**: Explain what changes were made and why
2. **Link Issues**: Reference related issues or feature requests
3. **Testing Documentation**: Describe manual testing performed
4. **Screenshots**: Include UI changes if applicable
5. **Breaking Changes**: Highlight any breaking changes clearly

> [!IMPORTANT]
> **Review Process:** All pull requests require review and manual testing verification by maintainers before merging.

## 🤝 Code of Conduct

### Our Standards

Flowcase is committed to providing a welcoming and inclusive environment for all contributors. We expect all community members to:

**Be Respectful:**
- Use welcoming and inclusive language
- Respect different viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community

**Be Collaborative:**
- Offer help to newcomers
- Share knowledge and expertise
- Work together to solve problems
- Support each other's learning

**Be Professional:**
- Maintain appropriate conduct in all interactions
- Avoid personal attacks or harassment
- Keep discussions focused and constructive
- Be patient with questions and mistakes

### Unacceptable Behavior

The following behaviors are not tolerated:
- Harassment, discrimination, or offensive comments
- Personal attacks or trolling
- Publishing private information without permission
- Spam, self-promotion, or off-topic content
- Any conduct that creates an unwelcoming environment

### Enforcement

Community leaders are responsible for clarifying and enforcing standards. They may:
- Remove, edit, or reject contributions that violate standards
- Temporarily or permanently ban contributors for inappropriate behavior
- Take other corrective actions as appropriate

### Reporting

If you experience or witness unacceptable behavior:
1. **Report to maintainers** via GitHub issues or email
2. **Provide details** about the incident
3. **Include evidence** if available (screenshots, links)

All reports will be handled confidentially and promptly.

### Attribution

This Code of Conduct is adapted from the [Contributor Covenant](https://www.contributor-covenant.org/), version 2.1.

## 📜 Code of Conduct

### Our Standards

We are committed to providing a welcoming and inclusive environment:

#### Expected Behavior
- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Respect different viewpoints and experiences
- Show empathy towards community members

#### Unacceptable Behavior
- Harassment, trolling, or discriminatory language
- Personal attacks or insults
- Publishing others' private information
- Spamming or self-promotion without context
- Any conduct inappropriate in a professional setting

### Enforcement

Community moderators will:
- Remove inappropriate content
- Warn users about unacceptable behavior
- Temporarily or permanently ban repeat offenders
- Work to resolve conflicts constructively

Report issues to: `community@flowcase.org`

## 📞 Getting Help

### Community Support

- **GitHub Discussions** - Ask questions and share ideas
- **GitHub Issues** - Report bugs and request features
- **Documentation** - Check our comprehensive wiki
- **Code Comments** - Read inline documentation

### Maintainer Contact

For sensitive issues or direct communication with maintainers:
- Create a private issue with sensitive label
- Email project maintainers (see SECURITY.md)

> [!TIP]
> **Best Practices:** Before reaching out, check existing issues and documentation. Many questions have already been answered!

## 🎯 Good First Issues

Looking for a place to start? Look for issues labeled:
- `good first issue` - Perfect for newcomers
- `help wanted` - Community input needed
- `documentation` - Documentation improvements
- `testing` - Help with testing framework

> [!CONTRIBUTE]
> **Start Small:** Begin with documentation fixes, small bug fixes, or testing contributions to get familiar with the codebase and contribution process.

---

## 🙏 Thank You

Every contribution, no matter how small, helps make Flowcase better for everyone. Whether you're fixing a typo, reporting a bug, or implementing a major feature, your efforts are valued and appreciated.

**Ready to contribute?** Check out the [issues page](https://github.com/flowcase/flowcase/issues) to find something to work on!

---

**Questions?** Feel free to reach out in [GitHub Discussions](https://github.com/flowcase/flowcase/discussions) or open an issue. We're here to help! 🚀