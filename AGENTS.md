# AGENTS.md

Guidance for AI agents working in this repository. The [README](README.md) covers installation, commands and how the parts work, and `just --list` lists the recipes. This file holds what those two do not say. A pull request that makes a statement here wrong corrects it.

## One interface, two hosts

The WIT files in `crates/pluginlab/wit` are the contract between two hosts, the `pluginlab` CLI (Rust) and `packages/web-host` (TypeScript), and the plugins written in Rust, C, Go and TypeScript. A change to them concerns both hosts and every plugin.

- `go_modules/wit` and `packages/web-host/src/types/generated` are generated from these files but tracked: commit them with the change. The other bindings are generated and gitignored. Do not edit any of them by hand.
- Users of the published `pluginlab` binary load the plugins from the deployed website, as its README shows, so an incompatible interface breaks them. `just test-e2e-pluginlab-http-latest` runs the local CLI against those deployed plugins, to find a breaking change.
- A new plugin for the web host is also declared in `scripts/prepare-wasm-files.sh` and `packages/web-host/src/wasm/engine.ts`.
- `packages/web-host/src/wasm/virtualFs.ts` is generated from `fixtures/filesystem` by `npm run prepareVirtualFs`, and tracked.

## Constraints

- Ask before adding or updating a dependency.
- The Rust version is written only in `rust-toolchain.toml`. Do not add one to the workflows or the README. In `cross-compile.yml`, the build action adds the target to `stable` only, so a step before it adds the target to the pinned toolchain.
- `cargo-component`, `wasm-tools`, `wit-bindgen`, `wkg` and TinyGo are installed globally, so another project may have changed their version. When a plugin build fails, first compare them with the versions in `.github/workflows/rust-host.yml`. If they differ, tell the user before reinstalling one. For example, `wit-bindgen-go` cannot read the package built by `wkg` 0.16.4.
- Use the Node version of `.nvmrc`, and npm, not pnpm or yarn.
- When npm is configured with `ignore-scripts=true`, `npm run web-host:build` and `npm run web-host:dev` skip `prebuild` and `predev` without any message, and the website gets the plugins of an earlier build. Run `npm run prebuild` from `packages/web-host` first.
- The `web-host` job runs on `ubuntu-24.04`, because Playwright 1.54 does not support Ubuntu 26.04.

## Checks

Run what the change can affect before pushing:

```sh
just build && just test         # CLI and Rust, C and Go plugins
npm run build-plugin-echo       # TypeScript plugin, which the CI does not build
npm run web-host:typecheck
npm run test:e2e:like-in-ci     # Playwright, starts the preview of the last web-host build
```

- `npm run lint`, `cargo fmt --all --check` and `cargo clippy` already report issues on `master`. Add none, and do not reformat or fix code the change does not touch.
- On macOS 27, the Firefox of Playwright 1.54 does not launch from a terminal, and each of its tests ends in a timeout ([playwright#42768](https://github.com/microsoft/playwright/issues/42768)). Set `CFFIXED_USER_HOME` to an empty folder that contains `Downloads`, `Library/Caches` and `Library/Application Support`.

## Merging and releasing

Merging to `master` deploys the website, with its plugins, to GitHub Pages.

Pushing a tag cross-compiles `pluginlab`, builds the plugins in release mode and creates a draft release. Publishing that release updates the Homebrew tap. Never push a tag or publish a release without being asked. The checks of a pull request do not run the steps reserved for tags, so say so when a change affects them.
