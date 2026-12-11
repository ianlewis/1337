# Copyright 2024 Ian Lewis
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

include ../include.mk

SOLUTIONS_REPO ?= ../../advent-of-code-solutions

## Build
#####################################################################

.PHONY: all
all: test

## Tests
#####################################################################

.PHONY: test
test: integration-test ## Run all tests.

.PHONY: integration-test
integration-test: ## Run integration tests.
	@echo "Running integration tests..."
	for i in day*; do
		cargo build --manifest-path "$(REPO_ROOT)/Cargo.toml" --bin "aoc2024-$${i}"
		SOLUTION=$$("$(REPO_ROOT)/target/debug/aoc2024-$${i}" < "$(SOLUTIONS_REPO)/2024/$${i}/input.txt")
		EXPECTED="$$(cat "$(SOLUTIONS_REPO)/2024/$${i}/solution.txt")"
		[ "$${SOLUTION}" == "$${EXPECTED}" ] || (echo "$${i} failed!" && exit 1)
	done

## Linters
#####################################################################

.PHONY: lint
lint: ## Run all linters.

## Maintenance
#####################################################################

.PHONY: clean
clean: ## Clean up build files.
