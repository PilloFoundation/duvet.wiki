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

1. **Checkout Examples**: The action checks out the `duvet-examples` repository

2. **Identify Version**: The action establishes what major version is receiving a bug fix or new feature update. It will then checkout the corresponding folder for examples.

4. **Set Up Node.js**: The action sets up the Node.js environment required for running the examples.

5. **Install Project Dependencies**: In the correct examples repository, we install the version of `duvetjs` from the pull request.

6. **Run Examples**: For each example in the version directory, we build and run the examples.

By performing these steps, the action helps maintain backward compatibility, ensuring that changes to the project do not break existing examples. This automated testing process provides immediate feedback on the impact of code changes, helping to catch and address issues early.

