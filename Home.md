
# Coding Standards — ChatHaven (SOEN 341)

## Purpose
This document defines simple coding standards for the ChatHaven project to ensure consistency, readability, and maintainability across the team. These standards are tailored for a university project and are easy to follow.

> *Note:* Coding standards were introduced during the development of this project but were not explicitly applied to all parts of the codebase. The project is still in the adoption phase of these coding practices, and future refactoring is required to ensure full compliance with these guidelines.

---

## General Guidelines

- Keep code clean and simple.
- Prioritize readability over optimization.
- Write comments only when necessary (complex logic).
- Remove unused code, console logs, and debug statements before pushing.
- Follow existing code style in the file you are editing.

---

## JavaScript Guidelines

- Use `const` when the variable does not change.
- Use `let` for variables that can change.
- Avoid using `var`.
- Use arrow functions when possible:
```js
const example = () => { ... }
```
- Use 2 spaces for indentation.
- Use meaningful variable and function names:
```js
// Bad
let a = 10;

// Good
let userCount = 10;
```

---

## File Naming Convention

| Type            | Naming Style   | Example               |
|-----------------|----------------|----------------------|
| JavaScript File | camelCase.js   | userController.js    |
| Component       | PascalCase.js  | UserDashboard.js     |
| Folder          | kebab-case     | user-dashboard/      |

---

## Git Commit Guidelines

Follow a simple commit message format:
```
[Type] Short message
```

Example Types:
- [Feature] — New feature
- [Fix] — Bug fix
- [Refactor] — Code cleanup
- [Docs] — Documentation update
- [Test] — Adding or fixing tests

Examples:
```
[Feature] Add direct messaging functionality
[Fix] Resolve login validation bug
[Refactor] Clean channelController.js
```

---

## Tools Used

- SonarQube for static code analysis and bug detection.

---

## Responsibility

All team members are expected to follow these simple guidelines to keep the code clean and consistent. Coding standards are currently being adopted progressively throughout the project. Some parts of the code may still require refactoring to fully comply with these guidelines.

