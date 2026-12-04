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

## Build
#####################################################################

DAYS = $(wildcard */)

.PHONY: all
all: test $(DAYS) ## Build everything.

## Testing
#####################################################################

.PHONY: test
test: lint ## Run all tests.

## Linters
#####################################################################

.PHONY: lint
lint: eslint clippy ## Run all linters.

.PHONY: eslint
eslint: ## Runs eslint linter.
	@echo "Running eslint..."
	exit_code=0
	files=$$(
		git ls-files --deduplicate \
			'package.json' '*/package.json' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		echo "Running eslint on $${f}"
		if ! (
			cd $$(dirname "$${f}")
			npm clean-install
			npm audit signatures
			npm run lint
		); then
			exit_code=1
		fi
	done
	exit "$${exit_code}"

.PHONY: clippy
clippy: ## Runs clippy linter.
	@echo "Running clippy..."
	exit_code=0
	files=$$(
		git ls-files --deduplicate \
			'Cargo.toml' '*/Cargo.toml' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		echo "Running clippy on $${f}"
		if ! cargo clippy --manifest-path "$${f}" -- -D warnings; then
			exit_code=1
		fi
	done
	exit "$${exit_code}"

## Solutions
#####################################################################

define GEN_RULE
.PHONY: $1
$1: ## Make each solution binary.
	cargo build --manifest-path "$1/Cargo.toml"
endef

$(foreach var,$(DAYS),$(eval $(call GEN_RULE,$(var:/=))))

## Tests
#####################################################################

.PHONY: unit-tests
unit-tests: rust-tests ts-tests ## Run unit tests.

.PHONY: rust-tests
rust-tests: ## Run Rust unit tests.
	@echo "Running Rust unit tests..."
	exit_code=0; \
	files=$$(
		git ls-files --deduplicate \
			'Cargo.toml' '*/Cargo.toml' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		echo "Running cargo test on $${f}"
		if ! cargo test --manifest-path "$${f}"; then
			exit_code=1
		fi
	done
	exit "$${exit_code}"

.PHONY: ts-tests
ts-tests: ## Run TypeScript unit tests.
	@echo "Running TypeScript unit tests..."
	exit_code=0
	files=$$(
		git ls-files --deduplicate \
			'package.json' '*/package.json' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		echo "Running test on $${f}"
		if ! (
			cd "$$(dirname "$${f}")"
			npm clean-install
			npm audit signatures
			npm run test
		); then
			exit_code=1
		fi
	done
	exit "$${exit_code}"

## Maintenance
#####################################################################

.PHONY: clean
clean: ## Clean up build files.
	@echo "Cleaning up build files..."
	files=$$(
		git ls-files --deduplicate \
			'Cargo.toml' '*/Cargo.toml' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		(cd $$(dirname "$${f}") && cargo clean)
	done
	files=$$(
		git ls-files --deduplicate \
			'package.json' '*/package.json' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		(cd $$(dirname "$${f}") && npm run clean)
	done
