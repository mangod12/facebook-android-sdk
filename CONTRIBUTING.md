# 🤝 Contributing to Facebook Android SDK

**Hello, Contributor!** We're excited that you want to help improve the Facebook Android SDK. This guide will walk you through everything you need to know to make meaningful contributions.

---

## 📋 Before You Start

### 1. Sign the Contributor License Agreement (CLA)

**This is required before we can accept any code from you.**

| Contributing As | CLA Type | Where to Sign |
|-----------------|----------|---------------|
| Yourself (personal) | Individual CLA | [code.facebook.com/cla](https://code.facebook.com/cla) |
| Your Company | Company CLA | [code.facebook.com/cla](https://code.facebook.com/cla) |

**Why?** The CLA:
- Ensures you have the right to contribute the code
- Grants Meta permission to use your contribution
- Protects both you and the project legally

### 2. Understand the License

All contributions **MUST** be licensed under the **Apache License, Version 2.0**.

- ✅ You retain your copyright
- ✅ Add your copyright notice if you wish
- ✅ Your code will be open source

**Learn More:** [Apache License FAQ](http://www.apache.org/foundation/license-faq.html)

---

## 🔧 Setting Up Your Development Environment

### Prerequisites

- Android Studio (latest stable version recommended)
- JDK 11 or higher
- Git

### Clone & Build

```bash
# 1. Fork the repository on GitHub
# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/facebook-android-sdk.git
cd facebook-android-sdk

# 3. Add the upstream remote
git remote add upstream https://github.com/facebook/facebook-android-sdk.git

# 4. Create a branch for your work
git checkout -b feature/your-feature-name

# 5. Build the project
./gradlew build
```

---

## 📝 Making Changes

### Code Style Guidelines

- Follow existing code patterns in the codebase
- Use Kotlin for new files (existing Java is acceptable)
- Add KDoc comments for public APIs
- Keep classes focused and single-purpose
- Write meaningful commit messages

### Commit Message Format

```
[module] Brief description of change

Detailed explanation of what changed and why.
Include any relevant context or links to issues.

Fixes #123
```

**Example:**
```
[facebook-login] Fix token refresh race condition

When multiple threads attempt to refresh the token simultaneously,
a race condition could cause duplicate refresh requests. This change
adds synchronization to ensure only one refresh happens at a time.

Fixes #456
```

---

## ✅ Checklist Before Submitting

Before opening a Pull Request, verify:

- [ ] **CLA signed** - Required for all contributors
- [ ] **Tests pass** - Run `./gradlew test`
- [ ] **No lint errors** - Run `./gradlew lint`
- [ ] **Documentation updated** - If you changed public APIs
- [ ] **Changelog entry** - For user-facing changes
- [ ] **One logical change** - Each PR should do one thing well

---

## 🚀 Submitting Your Contribution

### Opening a Pull Request

1. Push your branch to your fork
2. Go to the [facebook-android-sdk repository](https://github.com/facebook/facebook-android-sdk)
3. Click "New Pull Request"
4. Choose "compare across forks"
5. Select your fork and branch
6. Fill out the PR template completely

### PR Description Template

```markdown
## Summary
Brief description of what this PR does.

## Motivation
Why is this change needed?

## Changes
- Change 1
- Change 2
- Change 3

## Testing
How did you test these changes?

## Checklist
- [ ] CLA signed
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Changelog entry added
```

---

## 🔍 Code Review Process

After you submit a PR:

1. **Automated Checks** - CI runs tests and lint
2. **Initial Review** - A maintainer will review within a few days
3. **Feedback** - You may be asked to make changes
4. **Approval** - Once approved, a maintainer will merge
5. **Release** - Your change will be in the next SDK release

### Tips for Faster Reviews

- Keep PRs small and focused
- Respond promptly to feedback
- Be open to suggestions
- Test thoroughly before submitting

---

## 🐛 Reporting Issues

Found a bug but don't have time to fix it? That's okay! Open an issue.

### For Bugs
Include:
- SDK version
- Android version
- Steps to reproduce
- Expected vs actual behavior
- Error logs (sanitize sensitive data!)

### For Feature Requests
Include:
- Clear description of the feature
- Use case (why do you need this?)
- Proposed implementation (if you have ideas)

### ⚠️ For Security Issues
**Do NOT open a public issue!**
Report via [facebook.com/whitehat](https://www.facebook.com/whitehat)

---

## 🌟 Types of Contributions We Love

| Type | Examples |
|------|----------|
| **Bug Fixes** | Crashes, edge cases, memory leaks |
| **Documentation** | Typos, clarifications, examples |
| **Tests** | Unit tests, integration tests |
| **Performance** | Speed improvements, memory reduction |
| **Accessibility** | A11y improvements |

---

## ❓ Questions?

- **SDK Usage:** [Stack Overflow](https://stackoverflow.com/questions/tagged/facebook-android-sdk)
- **Contribution Process:** Open a GitHub Discussion
- **Security Concerns:** [facebook.com/whitehat](https://www.facebook.com/whitehat)

---

## 🙏 Thank You!

Every contribution, no matter how small, helps make this SDK better for millions of developers and their users. We appreciate your time and effort!

---

*Facebook welcomes contributions to our SDKs.*
