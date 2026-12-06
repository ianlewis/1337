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

DAYS = $(wildcard day*)

## Build
#####################################################################

.PHONY: all
all: test build

.PHONY: build
build: $(DAYS) ## Build all solutions

define GEN_RULE
.PHONY: $1
$1: ## Make each day's solution binary.
	cargo build --manifest-path "$1/Cargo.toml"
endef

$(foreach var,$(DAYS),$(eval $(call GEN_RULE,$(var))))

## Tests
#####################################################################

.PHONY: test
test: lint unit-test integration-test ## Run all tests.

.PHONY: unit-test
unit-test: ## Run unit tests.
	@echo "Running unit tests..."
	for i in day*; do
		cargo test --manifest-path "$${i}/Cargo.toml"
	done

.PHONY: integration-test
integration-test: ## Run integration tests.
	@echo "Running integration tests..."
	for i in day*; do
		cargo build --manifest-path "$${i}/Cargo.toml"
		SOLUTION=$$("$${i}/target/debug/$${i}" < "$(SOLUTIONS_REPO)/2024/$${i}/input.txt")
		EXPECTED="$$(cat "$(SOLUTIONS_REPO)/2024/$${i}/solution.txt")"
		[ "$${SOLUTION}" == "$${EXPECTED}" ] || (echo "$${i} failed!" && exit 1)
	done

## Linters
#####################################################################

.PHONY: lint
lint: clippy ## Run all linters.

.PHONY: clippy
clippy: ## Runs clippy linter.
	@echo "Running clippy..."
	exit_code=0
	files=$$(
		git ls-files --deduplicate \
			'Cargo.toml' \
			'*/Cargo.toml' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${files}; do
		echo "Running clippy on $${f}"
		if ! cargo clippy --manifest-path "$${f}" -- -D warnings; then
			exit_code=1
		fi
	done
	exit "$${exit_code}"

## Maintenance
#####################################################################

.PHONY: clean
clean: ## Clean up build files.
	@echo "Cleaning up build files..."
	for i in day*; do
		echo "Cleaning up $${i}..."
		$(RM) -rf "$${i}/target"
	done
