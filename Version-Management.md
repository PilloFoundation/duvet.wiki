## Semantic Versioning (sem-ver)

We adhere to Semantic Versioning (sem-ver) to manage our project's versions. Semantic Versioning uses a three-part version number: `MAJOR.MINOR.PATCH`.

### Version Components

- **MAJOR** version (`X.y.z`): Incremented for incompatible API changes (breaking changes).
- **MINOR** version (`x.Y.z`): Incremented for backward-compatible new features.
- **PATCH** version (`x.y.Z`): Incremented for backward-compatible bug fixes.

#### Examples:
- `1.0.0`: Initial stable release.
- `1.1.0`: New features added that are backward-compatible.
- `1.1.1`: Bug fixes that are backward-compatible.
- `2.0.0`: Breaking changes introduced.

### Managing Breaking Changes

1. **Increment MAJOR Version**: When introducing a breaking change, increment the MAJOR version.
   - **Example**: If the current version is `1.4.2` and a breaking change is introduced, the new version should be `2.0.0`.

2. **Deprecation Warnings**: Before making a breaking change, deprecate the old functionality and provide warnings. This gives users time to transition.
   - **Example**: If a function will be removed, mark it as deprecated in `1.5.0` and provide an alternative. Fully remove it in `2.0.0`.

3. **Detailed Release Notes**: Clearly document all changes, especially breaking ones, in release notes. Include migration guides if necessary.
   - **Example**: In the release notes for `2.0.0`, list all the breaking changes and how users can update their code to accommodate them.

4. **Semantic Versioning Tools**: Use tools that help manage and enforce semantic versioning practices, such as `semantic-release` for automated version management based on commit messages.

## Examples Management

We maintain a separate repository for examples, organized by major version of the software. This repository is used to ensure backward compatibility and provide clear guidance on using different versions of our project.

### Repository Structure

The examples are organized into directories named after each major version:

```
project-examples/
├── v1/
│ ├── example1
│ │ └── index.js
│ ├── example2
│ └── index.js
├── v2/
│ ├── example1
│ │ └── index.js
│ ├── example2
│ └── index.js
├── v3/
├── example1
│ └── index.js
├── example2
└── index.js
```