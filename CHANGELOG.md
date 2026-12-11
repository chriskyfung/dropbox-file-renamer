# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.5] - 2026-11-23

### ⬆️ Dependencies

- **re2**: Bump from 1.27.1 to 1.27.2 (#78)
- **tar**: Bump from 7.5.23 to 7.5.24 (#79)
- **cross-spawn**: Bump from 7.0.6 to 7.1.2 (#80)
- **minimatch**: Bump from 11.0.8 to 11.0.10 (#81)

## [2.1.4] - 2026-11-17

### ⬆️ Dependencies

- **dropbox**: Bump from 10.44.0 to 10.45.0 (#63), 10.46.0 (#64), and 10.66.0 (#75)
- **dotenv**: Bump from 17.4.2 to 18.0.9 (#66, #67, #70, #71, #72, #73)
- **undici**: Bump from 8.10.0 to 8.12.3 (#69, #74)
- **re2**: Bump from 1.26.1 to 1.27.1 (#70, #76)
- **jest**: Bump in dev-dependencies from 30.4.2 to 30.5.2 (#65, #68)

### 🔧 Chore

- **package.json, package-lock.json, pnpm-lock.yaml**: Migrate project tooling from npm to pnpm.
- **pnpm-workspace.yaml**: Enable re2 support in dependencies.

### 📝 Documentation

- **README.md**: Switch from npm to pnpm.
- **GEMINI.md**: Switch from npm to pnpm.

### ⚙️ Continuous Integration

- **.github/workflows/ci.yml**: Migrate CI workflow from npm to pnpm.

## [2.1.3] - 2026-08-11

### 🔧 Chore

- **package.json**: Enable install scripts for `re2` and `unrs-resolver` via `allowScripts` to ensure their native binaries are built/downloaded during installation.

### ⬆️ Dependencies

- Bump `brace-expansion` and `js-yaml` to patch CVE-2026-59870 (#61)
- Bump `dropbox` from 10.37.1 to 10.44.0 (#57)
- Bump `re2` from 1.26.0 to 1.26.1 (#57)
- Bump `undici` from 6.27.0 to 6.28.0 (#58)

### ⚙️ Continuous Integration

- Drop Node 20.x and add Node 26.x to CI test matrix (#60)

## [2.1.2] - 2026-07-22

### ⬆️ Dependencies

- Update node engine requirements for compatibility (#56)
- Bump `dotenv` from 17.4.1 to 17.4.2 (#41)
- Bump `dropbox` from 10.34.0 to 10.37.1 (#53)
- Bump `form-data` from 3.0.4 to 3.0.5 (#47)
- Bump `ip-address` from 10.1.0 to 10.2.0 (#42)
- Bump `jest` from 30.3.0 to 30.4.2 (#43)
- Bump `re2` from 1.24.0 to 1.26.0 (#44, #51, #52)
- Bump `tar` from 7.5.15 to 7.5.21 (#48, #55)
- Bump `undici` from 6.25.0 to 6.27.0 (#49)

### ⚙️ Continuous Integration

- Bump `actions/checkout` from 6 to 7 (#50)
- Bump `actions/setup-node` from 6 to 7 (#54)

## [2.1.1] - 2026-04-07

### ⬆️ Dependencies

- Bump `lodash` from 4.17.21 to 4.18.1 (#24, #38)
- Bump `tar` from 7.5.2 to 7.5.11 (#22, #23, #26, #32, #33)
- Bump `re2` in the production-dependencies group (#21, #25, #29)
- Bump `dotenv` in the production-dependencies group (#27, #28)
- Bump `minimatch` and `brace-expansion` (#30, #31, #36)
- Bump `jest` in the development-dependencies group (#34)
- Bump `picomatch` from 2.3.1 to 2.3.2 (#35)
- Bump `word-wrap` and `js-yaml` in the production-dependencies group (#29, #37)

### ⚙️ Continuous Integration

- Bump `actions/checkout` from 5 to 6 (#20)
- Bump minimum Node.js version to 20.17.0 (#39)
- Add permissions block following security best practice (#40)

## [2.1.0] - 2025-11-18

### ✨ Features

- **cli**: Add `--config` option to allow using a custom configuration file.

### ✅ Testing

- Add new test suite (`runDefaultMode.test.js`) to cover default mode execution with both default and custom configurations.

### ♻️ Refactoring

- **core**: Replace hard-coded default config file name with a `DEFAULT_CONFIG_FILE` constant.
- **core**: Move `require` of config file inside `try...catch` block to handle file not found errors gracefully.

### ⬆️ Dependencies

- Bump `re2` in the production-dependencies group (#17)
- Bump `js-yaml` from 3.14.1 to 3.14.2 (#18)
- Add `glob` package version override (#19)

## [2.0.0] - 2025-11-03

### ⚠ BREAKING CHANGES

- **rename**: The syntax for backreferences in replacement strings has been changed from the standard `$1` to `{{1}}`. This is a security measure to prevent string replacement vulnerabilities. Users relying on the old backreference syntax will need to update their renaming rules.

### ✨ Features

- **rename**: Introduce a new, safer syntax for backreferences (`{{n}}`) in replacement strings to prevent potential string replacement vulnerabilities.
- **cli**: Add interactive mode for on-the-fly renaming with previews and confirmations.

### 📝 Documentation

- Update `README.md`, `GEMINI.md`, and other documentation to reflect the new `{{n}}` backreference syntax.
- Update `README.md` and all SDLC documents in `docs/` directory to reflect the new interactive feature and its usage.

### ✅ Testing

- Add a new test suite (`interactive.test.js`) for interactive workflow coverage.
- Update existing tests in `index.test.js`.

### ♻️ Refactoring

- Refactor core logic in `index.js` into `runDefaultMode` and `runInteractiveMode` for modularity.

## [1.4.0] - 2025-11-01

### ✨ Features

- **deps**: Add `re2` dependency to mitigate ReDoS vulnerabilities.
- **testing**: Add comprehensive tests for `RE2.replace` functionality.
- **testing**: Add unit tests for core functionality.

### 🐛 Bug Fixes

- **security**: Mitigate ReDoS vulnerability by using `re2` for regex processing.
- **core**: Correct typo in '0 items to rename' console log from "reanme" to "rename".

### ⚡️ Performance

- Pre-compile rename rule regex patterns with `RE2` to improve performance.

### ♻️ Refactoring

- **main**: Encapsulate script execution in a named `main()` function to improve modularity and testability.

### ⚙️ Continuous Integration

- **dependabot**: Configure dependency grouping for npm packages and enable weekly updates for GitHub Actions.
- Add a CI workflow to automate build and test processes across multiple Node.js versions (18, 20, 22, 24).

### 🔧 Chore

- **package.json**: Enhance test scripts for granular execution (`test:all`, `test:index`, `test:re2`).

### ⬆️ Dependencies

- Bump `jest` from 30.0.5 to 30.2.0.
- Bump `dotenv` from 17.2.1 to 17.2.3.

## [1.3.0] - 2025-08-03

### ✨ Features

- Introduce `config.js` for external configuration of search queries and rename rules.

### ♻️ Refactoring

- Modernize codebase by switching to `async/await` syntax in `index.js`.

### ✅ Testing

- Add Jest for automated testing and include initial tests for core functionality.

### ⬆️ Dependencies

- Bump `dotenv` from 16.0.3 to 17.2.1.

### 📝 Documentation

- Add a Code of Conduct.
- Add `GEMINI.md` for AI-assisted development guidance.
- Update documentation to reflect recent changes.
