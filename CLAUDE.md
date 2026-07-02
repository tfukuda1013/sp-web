# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repository is currently a placeholder/skeleton — it contains only a `README.md` with stub content (in Japanese) and no source code, build configuration, package manifest, or tests yet. There is no build, lint, or test tooling to run because no project has been scaffolded.

Since there is no established structure or convention to follow yet, when a task requires adding the first real code to this repo:

- Ask the user what stack/framework they intend for "sp-web" if it isn't specified in the task, rather than assuming one.
- Once a project is scaffolded (e.g. `package.json`, build config, source directories), update this file with real build/lint/test commands and the actual architecture — replace this section rather than layering on top of it.
