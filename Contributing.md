Duvet is built using TypeScript.

To get started, cd into the root directory and run `yarn install` followed by `yarn prepare`. This will install all of the necessary dependencies, as well as setting up any pre-commit hooks.

## Testing

We have two methods of testing new features. One is through examples, and two is through writing tests. We want duvet to be a framework that our users can count on, so we settle for no less than 100% test coverage. On top of this, we also have an extensive examples repository that every new version of duvet is tested against. New examples must be added which correspond to new features.

To run tests locally, run `yarn test`. We recommend using the Jest VSCode extension which allows you to debug tests within the editor.

## Git

We develop using the Gitflow methodology.

### Branches

1. **main**: The main branch contains the stable, production-ready code. Only tagged releases are merged into this branch.
2. **develop**: The development branch contains the latest development changes and is the default branch for all new pull requests.
3. **feature/**: Feature branches are used to develop new features. These branches are created off of `develop`.
4. **bugfix/**: Bugfix branches are used to fix bugs in the development branch. These branches are created off of `develop`.
5. **release/**: Release branches are used to prepare for a new production release. These branches are created off of `develop`.
6. **hotfix/**: Hotfix branches are used to quickly patch production releases. These branches are created off of `main`.
7. **tooling/**: Tooling branches are used for anything to do with general repository admin such as setting up new linting features, actions etc.

### Workflow

#### Feature Development

1. **Create a Feature Branch**:

```sh
git checkout develop
git pull origin develop
git checkout -b feature/feature-name
```

After making your changes, run `yarn test` to ensure all your tests pass and that you have 100% coverage. Also run `yarn lint` to make sure you have no linting errors. If you don't the pre-commit hook should do it for you anyway. Then, push your changes by running

```sh
git push --set-upstream origin/feature/feature-name
```

Finally, create a Pull Request on GitHub into develop.

