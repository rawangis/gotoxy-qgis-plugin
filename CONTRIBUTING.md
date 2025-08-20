# Contributing to GoToXY QGIS Plugin

Thank you for your interest in contributing to the GoToXY QGIS Plugin! This document provides guidelines and information for contributors.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [How to Contribute](#how-to-contribute)
4. [Development Setup](#development-setup)
5. [Coding Standards](#coding-standards)
6. [Testing](#testing)
7. [Submitting Changes](#submitting-changes)
8. [Issue Guidelines](#issue-guidelines)

## Code of Conduct

This project adheres to a code of conduct that we expect all contributors to follow:

- **Be respectful** and inclusive in all interactions
- **Be constructive** when providing feedback
- **Be patient** with new contributors and users
- **Focus on the issue**, not the person
- **Help create a welcoming environment** for everyone

## Getting Started

### Prerequisites

- **QGIS 3.0+** installed and working
- **Git** for version control
- **Python 3.6+** (included with QGIS)
- **Qt Designer** (optional, for UI modifications)
- **Text editor** or IDE of your choice

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/gotoxy-qgis-plugin.git
   cd gotoxy-qgis-plugin
   ```
3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/rawan-na/gotoxy-qgis-plugin.git
   ```

## How to Contribute

### Types of Contributions

We welcome various types of contributions:

- 🐛 **Bug fixes**
- ✨ **New features**
- 📚 **Documentation improvements**
- 🌐 **Translations**
- 🧪 **Tests**
- 💡 **Feature suggestions**
- 🎨 **UI/UX improvements**

### Before You Start

1. **Check existing issues** to avoid duplicating work
2. **Create an issue** for new features or major changes
3. **Discuss your approach** in the issue before coding
4. **Keep changes focused** - one feature/fix per pull request

## Development Setup

### Install Plugin for Development

1. **Locate QGIS plugins directory**:
   - Windows: `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\`
   - macOS: `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/`
   - Linux: `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/`

2. **Create symbolic link** (recommended for development):
   ```bash
   # Linux/macOS
   ln -s /path/to/gotoxy-qgis-plugin/plugin ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/gotoxy
   
   # Windows (run as administrator)
   mklink /D "%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\gotoxy" "C:\path\to\gotoxy-qgis-plugin\plugin"
   ```

3. **Restart QGIS** and enable the plugin

### Development Workflow

1. **Create a branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** in the `plugin/` directory

3. **Test your changes** in QGIS

4. **Commit your changes**:
   ```bash
   git add .
   git commit -m "Add: brief description of changes"
   ```

5. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

## Coding Standards

### Python Style

- Follow **PEP 8** style guidelines
- Use **4 spaces** for indentation
- **Maximum line length**: 88 characters
- Use **descriptive variable names**
- Add **docstrings** for functions and classes

### Code Structure

```python
def function_name(parameter1, parameter2):
    """
    Brief description of function.
    
    Args:
        parameter1 (type): Description
        parameter2 (type): Description
        
    Returns:
        type: Description of return value
    """
    # Implementation here
    return result
```

### QGIS Specific Guidelines

- Use **qgis.PyQt** imports instead of direct PyQt
- Handle **CRS transformations** properly
- Implement **error handling** for QGIS operations
- Follow **QGIS plugin conventions**

### UI Guidelines

- Keep **dialogs responsive** and properly sized
- Use **tooltips** for user guidance
- Implement **proper validation** for user inputs
- Follow **QGIS UI conventions**

## Testing

### Manual Testing

1. **Test basic functionality**:
   - Navigate to coordinates
   - Add points
   - Toggle labels
   - Use coordinate history

2. **Test edge cases**:
   - Invalid coordinates
   - Different CRS combinations
   - Large coordinate values
   - Empty inputs

3. **Test compatibility**:
   - Different QGIS versions
   - Different operating systems
   - Various project CRS settings

### Test Checklist

- [ ] Plugin loads without errors
- [ ] All buttons function correctly
- [ ] Coordinate transformation works
- [ ] Labels toggle properly
- [ ] History functions correctly
- [ ] Error handling works
- [ ] UI is responsive and properly sized

## Submitting Changes

### Pull Request Process

1. **Update documentation** if needed
2. **Update CHANGELOG.md** with your changes
3. **Ensure all tests pass**
4. **Create pull request** with clear description

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
- [ ] Tested manually in QGIS
- [ ] Tested on multiple operating systems
- [ ] Added/updated tests

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
```

### Review Process

1. **Automated checks** will run on your PR
2. **Maintainer review** will be conducted
3. **Feedback** will be provided if changes needed
4. **Merge** will occur after approval

## Issue Guidelines

### Bug Reports

Include the following information:

- **QGIS version** and operating system
- **Plugin version**
- **Steps to reproduce** the issue
- **Expected behavior**
- **Actual behavior**
- **Error messages** (if any)
- **Screenshots** (if helpful)

### Feature Requests

Include the following information:

- **Clear description** of the feature
- **Use case** and motivation
- **Proposed implementation** (if you have ideas)
- **Alternative solutions** considered

### Issue Labels

We use the following labels:

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Improvements to documentation
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `question` - Further information requested

## Development Resources

### QGIS Development

- [QGIS Plugin Development](https://docs.qgis.org/3.16/en/docs/pyqgis_developer_cookbook/plugins/index.html)
- [PyQGIS API Documentation](https://qgis.org/pyqgis/3.16/)
- [QGIS Plugin Builder](http://g-sherman.github.io/Qgis-Plugin-Builder/)

### Python Resources

- [Python Style Guide (PEP 8)](https://www.python.org/dev/peps/pep-0008/)
- [Python Documentation](https://docs.python.org/3/)

### Git Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

## Recognition

Contributors will be recognized in:

- **CHANGELOG.md** for their contributions
- **README.md** acknowledgments section
- **GitHub contributors** list

## Questions?

If you have questions about contributing:

1. **Check existing documentation** first
2. **Search existing issues** for similar questions
3. **Create a new issue** with the `question` label
4. **Contact maintainers** via email if needed

## License

By contributing to this project, you agree that your contributions will be licensed under the GNU General Public License v2.0.

---

Thank you for contributing to the GoToXY QGIS Plugin! Your contributions help make this tool better for the entire QGIS community.

