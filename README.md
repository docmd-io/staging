# docmd Staging Playground

Single-workflow GitHub Pages deployer for `docmd-io/docmd`'s internal [`_playground`](https://github.com/docmd-io/docmd/tree/main/_playground).

Every run checks out `docmd-io/docmd` (`main` by default, or any branch/tag via `workflow_dispatch`), builds all monorepo packages, packs consumer tarballs via `tools/sim.mjs`, installs and builds `_playground`, and deploys `_playground/site/` to GitHub Pages.
