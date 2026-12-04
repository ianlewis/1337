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

.PHONY: all
all: test ## Build everything.

## Testing
#####################################################################

.PHONY: test
test: lint ## Run all tests.

## Linters
#####################################################################

.PHONY: lint
lint: golangci-lint ## Run all linters.

.PHONY: golangci-lint
golangci-lint: ## Runs golangci-lint
	@echo "Running golangci-lint..."
	exit_code=0
	proj_files=$$(
		git ls-files --deduplicate \
			'go.mod' '*/go.mod' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${proj_files}; do
		echo "Running golangci-lint for $${f}"
		(
			# Get absolute path to .golangci.yml file
			cd ../
			golangci_config_file="$$(pwd)/.golangci.yml"
			cd - >/dev/null

			cd "$$(dirname "$${f}")"
			if ! golangci-lint run -c "$${golangci_config_file}" ./...; then
				exit_code=1
			fi
		)
	done

## Fix
#####################################################################

.PHONY: fix
fix: go-fix golangci-lint-fix ## Runs all automated fixes

.PHONY: go-fix
go-fix: ## Runs go fix
	@echo "Running go fix..."
	exit_code=0
	proj_files=$$(
		git ls-files --deduplicate \
			'go.mod' '*/go.mod' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${proj_files}; do
		echo "Running go fix for $${f}"
		(
			cd "$$(dirname "$${f}")"
			if ! go fix ./...; then
				exit_code=1
			fi
		)
	done

.PHONY: golangci-lint-fix
golangci-lint-fix: ## Runs golangci-lint --fix
	@echo "Running golangci-lint --fix..."
	exit_code=0
	proj_files=$$(
		git ls-files --deduplicate \
			'go.mod' '*/go.mod' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${proj_files}; do
		echo "Running golangci-lint --fix for $${f}"
		(
			# Get absolute path to .golangci.yml file
			cd ../
			golangci_config_file="$$(pwd)/.golangci.yml"
			cd - >/dev/null

			cd "$$(dirname "$${f}")"
			if ! golangci-lint run -c "$${golangci_config_file}" --fix ./...; then
				exit_code=1
			fi
		)
	done

## Tests
#####################################################################

.PHONY: unit-test
unit-test: go-unit-test ## Run all unit tests.

.PHONY: go-unit-test
go-unit-test: ## Run Go unit tests.
	@echo "Running Go unit tests..."
	exit_code=0
	proj_files=$$(
		git ls-files --deduplicate \
			'go.mod' '*/go.mod' \
			| while IFS='' read -r f; do [ -f "$${f}" ] && echo "$${f}" || true; done
	)
	for f in $${proj_files}; do
		echo "Running unit tests for $${f}"
		(
			cd "$$(dirname "$${f}")"
			if ! go test -v ./...; then
				exit_code=1
			fi
		)
	done

## Maintenance
#####################################################################

.PHONY: clean
clean: clean-node-modules ## Delete temporary files.
	@echo "Cleaning up temporary files..."
