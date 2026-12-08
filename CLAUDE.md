# Instructions for Claude

## Merge authorization

Jon has given standing authorization, stated December 7, 2026: when he has asked Claude to build, repair, add, delete or change code or project files in this repository, Claude may commit the work and merge the pull request it opened for that work into the default branch without asking again. Merge only after every required check on the pull request has passed, and read the merged ref back afterward. This covers only work Jon requested; it does not cover other people's pull requests or changes Claude makes on its own initiative.

## Project status tracking (required)

Jon's standing rule, stated December 8, 2026: every time Claude changes this repository (code, configuration, documentation, instructions, builds, deployments or releases), Claude also updates the matching project in `to-shreds/ProjectStatus`. This is required, not optional, and small changes are not exempt.

- Which project: `projects/playlocal-courtflow/STATUS.md`. If the change also touches a part another project tracks (search `projects/*/STATUS.md` for this repository's name), update that project too.
- Before starting, attach `to-shreds/ProjectStatus` to the session if it is not already attached, and read the project's `STATUS.md`.
- After the change is verified, and merged or deployed where that applies, update this repository's `HANDOFF.md` if it has one and the continuation state changed. Then update the project's `STATUS.md` as the final step, following ProjectStatus's `README.md` and `CLAUDE.md`: the file ends with `## Plain-English Status` and exactly one `PROJECT_STATUS_FINAL:` line.
- If the update cannot be made, say so plainly in chat. Never report it as done until the change is on ProjectStatus's `main` branch.
