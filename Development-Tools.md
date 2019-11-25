Various tools are used to assist with development.

## Libraries

### [TypeScript](https://www.typescriptlang.org/)

A superset of JavaScript, TypeScript provides static type checking and new ECMAScript features.  TypeScript compiles to plain JavaScript so it is interoperable with the vast amount of JavaScript packages available.  

**Motivation:** JavaScript is a dynamically typed language.  While this means faster prototyping, TypeScript mitigates a number of issues that comes with dynamic typing.  For example, catching mismatched types at compile time instead of runtime, providing developers with accurate and strict data types to follow as compared to documented types that could fall out of date or be in accurate.

### [Yarn](https://yarnpkg.com/lang/en/)

A JavaScript package manager, similar to [npm](https://www.npmjs.com/).

**Motivation:** Yarn is chosen over npm as it provides [workspaces](https://yarnpkg.com/lang/en/docs/workspaces/) which allows multiple packages to be installed all at once and used with each other in a monorepo style structure. 

### [Jest](https://jestjs.io/)

Jest is a JavaScript testing framework which provides parallel testing and code coverage generation.

### [ESLint](https://eslint.org/)

A static code analysis tool that identifies problems and provides consistent coding practices with given rules.  ESLint catches things like unused variables, enforces const for variables that aren't reassigned, and makes sure there are types provided.

### [Prettier](https://prettier.io/)

An opinionated code formatter, it provides a consistent code style for developers and automatically formats code with editor integrations.

## Services

### [GitHub Actions](https://github.com/features/actions)

An automated CI/CD, it is integrated into GitHub and makes sure code pushed to GitHub is working properly via automated install, build, and testing.  This is very useful to make sure pull requests pass tests before they are merged as to keep master from having code that causes problems.

### [Codecov](https://codecov.io/)

Automated test coverage from GitHub Actions + Jest is uploaded to Codecov which provides reports for commits and pull requests.

## GitHub Bots

### [Dependabot](https://dependabot.com/)

Automated dependency updates.  It creates pull requests for updated packages which go through the CI system above and is automatically approved (via GitHub Actions) and merged after passing the build / testing steps.  This prevents the need to manually check for updates, apply them, and make sure they're working correctly without regressions.

### [Mergify](https://mergify.io/)

Automated pull request merging, used in conjunction with Dependabot to automerge after conditions are met.  Also set to automerge pull requests when a label is applied so developers don't need to wait for tests to pass and manually update pull requests and merge them.