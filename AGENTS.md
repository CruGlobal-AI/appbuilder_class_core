# AGENTS.md

Notes for AI coding agents working in `appbuilder_class_core`.

- Part of the **CruGlobal-AI** AppBuilder stack (fork of the upstream CruGlobal / digi-serve repo). Start from `CruGlobal-AI/ab_runtime` and `CruGlobal-AI/ab-cli` for the big picture.
- Use `CruGlobal-AI/*` repos and `ghcr.io/cruglobal-ai/*` images. Never point back at upstream orgs or Docker Hub `digiserve/*`.
- CI uses reusable workflows from `CruGlobal-AI/ab-workflows`. Images are pushed to GHCR, never deployed to Cru infrastructure.
- `@digiserve/ab-utils` comes from `github:CruGlobal-AI/ab-utils#<tag>`.
- Before you finish, run the lint and test scripts in `package.json` if there are any.

## Changes that span repos

E2E builds the services, `ab_platform_web` and `kitchensink_app` with this PR's core. Each one
uses a branch with the **same name as this PR's branch** if it exists, else its default branch
(see `match-branch` in `ab-workflows`). So for a change that also needs a platform class, a
web change or new specs:

1. Push the same branch name to `appbuilder_platform_service`, `ab_platform_web`,
   `kitchensink_app` as needed, and open their PRs. CI here tests them all together.
2. Merge the other repos first (their master is what runs after merge), then this PR.
3. Don't rerun to wait for another repo to merge. Push the matching branch instead.
