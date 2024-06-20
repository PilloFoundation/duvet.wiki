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

## Versioning Examples

We also maintain a separate repository for examples, organised by major version of the software. This repository is used to ensure backward compatibility and provide clear guidance on using different versions of our project. By maintaining examples for each major version, we can ensure that new changes in the project do not break functionality in older versions. This helps in identifying breaking changes early and maintaining a stable API.

### Repository Structure

The examples are organised into directories named after each major version:

```
project-examples/
├── v1/
│ ├── example1
│ └── example2
├── v2/
│ ├── example1
│ └── example2
└── v3/
  ├── example1
  └── example2
```

### GitHub Actions for Backward Compatibility Testing

The GitHub Action is designed to ensure that all examples in the `project-examples` repository are compatible with the latest major version of our software. Here's what the action does:

1. **Triggered Events**: The action is triggered on every push to the `main` branch and on pull requests to the `main` branch. This ensures that any new changes are immediately tested for compatibility.

2. **Matrix Strategy**: The action uses a matrix strategy to run tests for each major version of the software. This allows parallel testing across different versions, ensuring comprehensive coverage.

3. **Checkout Repository**: The action checks out the `project-examples` repository to access the example files.

4. **Set Up Node.js**: The action sets up the Node.js environment required for running the examples.

5. **Install Project Dependencies**: For each major version specified in the matrix, the action installs the corresponding version of the project package.

6. **Run Examples**: The action navigates to each example directory for the current major version and runs the example code. This is done to ensure that each example works correctly with the installed version of the project.

By performing these steps, the action helps maintain backward compatibility, ensuring that changes to the project do not break existing examples. This automated testing process provides immediate feedback on the impact of code changes, helping to catch and address issues early.

