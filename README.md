# 1337 Code

[![tests](https://github.com/ianlewis/1337/actions/workflows/pre-submit.units.yml/badge.svg)](https://github.com/ianlewis/1337/actions/workflows/pre-submit.units.yml) [![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/ianlewis/1337/badge)](https://securityscorecards.dev/viewer/?uri=github.com%2Fianlewis%2F1337)

This repository contains various LEET (1337) code examples and solutions to
coding problems, challenges, and algorithms. The goal is to provide a collection
of well-documented and efficient code snippets that can be used as references.

## Contents

- [Advent of Code 2024](./aoc2024)
- [Cassidoo Interview Questions of the Week](./cassidoo)
- [Project Euler Solutions](./euler)
- [LeetCode Solutions](./leetcode)

## `Makefile`

The `Makefile` is used for managing files and maintaining code quality. It
includes a default `help` target that prints all make targets and their
descriptions grouped by function.

```shell
1337$ make
1337 Makefile
Usage: make [COMMAND]

  help                      Print all Makefile targets (this message).
Tests
  unit-tests                Run unit tests.
  integration-tests         Run integration tests.
Tools
  license-headers           Update license headers.
Formatting
  format                    Format all files
  go-format                 Format Go files.
  js-format                 Format YAML files.
  json-format               Format JSON files.
  md-format                 Format Markdown files.
  rust-format               Runs rustfmt.
  ts-format                 Format YAML files.
  yaml-format               Format YAML files.
Linting
  lint                      Run all linters.
  actionlint                Runs the actionlint linter.
  fixme                     Check for outstanding FIXMEs.
  golangci-lint             Runs golangci-lint linter.
  markdownlint              Runs the markdownlint linter.
  renovate-config-validator Validate Renovate configuration.
  textlint                  Runs the textlint linter.
  yamllint                  Runs the yamllint linter.
  zizmor                    Runs the zizmor linter.
Maintenance
  todos                     Check for outstanding TODOs.
  clean                     Delete temporary files.
```

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for contributor documentation.
