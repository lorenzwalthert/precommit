<!-- README.md is generated from README.Rmd. Please edit that file -->

# Useful git pre-commit hooks for R

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/precommit)](https://CRAN.R-project.org/package=precommit)
[![Lifecycle:
stable](https://img.shields.io/badge/lifecycle-stable-green.svg)](https://lifecycle.r-lib.org/articles/stages.html#stable)
[![R build
status](https://github.com/lorenzwalthert/precommit/workflows/R-CMD-check/badge.svg)](https://github.com/lorenzwalthert/precommit/actions)

<!-- badges: end -->

[Pre-commit hooks](https://pre-commit.com) are tests that run each time
you attempt to commit. If the tests pass, the commit will be made,
otherwise not. A very basic test is to check if the code is parsable,
making sure you have not forgotten a comma, brace or quote. You can run
hooks locally and/or in the cloud:

- As a check before local commits: This requires installing pre-commit.

- As a CI check in the cloud: If you want to enforce passing hooks on
  pull requests (and auto-fix trivial problems like styling) even if the
  committer does not have a local installation. Three options are
  supported — see `vignette("ci", package = "precommit")` for a full
  comparison:

  - [pre-commit.ci lite](https://github.com/apps/pre-commit-ci-lite)
    (`ci = "lite"`, default): runs on GitHub Actions, auto-fixes PRs via
    a GitHub App.
  - [pre-commit.ci](https://pre-commit.ci) (`ci = "native"`): a fully
    managed service by the creator of pre-commit, no workflow files
    needed.
  - [GitHub Actions](https://github.com/features/actions)
    (`ci = "gha"`): self-contained workflow, no GitHub App required.

## Goals of the package

The goal of this package is to twofold:

- Provide a [set of
  hooks](https://lorenzwalthert.github.io/precommit/articles/available-hooks.html)
  that are useful when your git repo contains R code.

- Provide [usethis](https://github.com/r-lib/usethis)-like functionality
  for common tasks such as installation and set-up and config file
  modification.

## Why do I need pre-commit hooks?

<figure>
<img src="man/figures/pre-commit-meme.jpeg" width="500" align="center" href="https://twitter.com/dataandme/status/1255510799273132032"/>
<figcaption>
By <a href=https://twitter.com/dataandme/status/1255510799273132032>Mara
Averick</a>
</figcaption>
</figure>

For a more in-depth explanation and even more reasons, see
`vignette("why-use-hooks")`.

## Documentation

The following online docs are available:

- [latest CRAN release](https://lorenzwalthert.github.io/precommit/).

- [GitHub development
  version](https://lorenzwalthert.github.io/precommit/dev/).

- [UseR 2022 talk on pre-commit for
  R](https://www.youtube.com/watch?v=r3QXwfxQBLM&t=1280s)

These only cover the functionality added on top of the pre-commit
framework by this package. Everything else is covered in the extensive
[online documentation](https://pre-commit.com) of the pre-commit
framework itself, including how to create hooks for actions like
`git push` or `git checkout`, create local hooks etc.
