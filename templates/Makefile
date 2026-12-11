SHELL := /bin/bash
.DEFAULT_GOAL := help

.PHONY: help dev fmt fmt-check lint test test-slow bench build check product-check repo-check \
        social-card site api mcp cli release publish

help: ## List every target
	@awk 'BEGIN {FS = ":.*## "} /^[a-zA-Z0-9_-]+:.*## / {printf "  %-12s %s\n", $$1, $$2}' $(MAKEFILE_LIST)

dev: ## Run it locally
	@echo "TODO: replace with the real command"

fmt: ## Format the code
	@echo "TODO: replace with the real command"

fmt-check: ## Fail if the code is not formatted
	@echo "TODO: replace with the real command"

lint: ## Run the linter
	@echo "TODO: replace with the real command"

test: ## Run the unit and contract tests
	@echo "TODO: replace with the real command"

test-slow: ## Run the slow tests (nightly)
	@echo "TODO: replace with the real command"

bench: ## Run the benchmarks (nightly)
	@echo "TODO: replace with the real command"

build: ## Build the artifact
	@echo "TODO: replace with the real command"

check: fmt-check lint test repo-check product-check ## The gate: format, lint, tests, repository and product checks

repo-check: ## Verify the baseline files and workflows
	@bash scripts/check-repo.sh

product-check: ## Verify the web product checklist, or skip when there is none
	@if [ -f PRODUCT-CHECKLIST.md ]; then \
	  echo "product-check: wire the checks for PRODUCT-CHECKLIST.md" >&2; \
	  exit 1; \
	fi
	@echo "product-check: no PRODUCT-CHECKLIST.md; skipped"

social-card: ## Render assets/social/card.png from its source
	@echo "TODO: render the 1200x630 card from assets/social/card.svg"

site: ## Build site/ for GitHub Pages
	@echo "TODO: build site/ from the marketing sources"

api: ## Serve the HTTP API locally against the dev issuer
	@echo "TODO: serve the API"

mcp: ## Serve the MCP server locally over stdio
	@echo "TODO: serve the MCP server against the local API"

cli: ## Run the CLI against the local API
	@echo "TODO: run the CLI against the local API"

release: ## Build dist/ and SHA256SUMS from the tag
	@echo "TODO: write dist/ and SHA256SUMS"

publish: ## Publish the release
	@echo "TODO: publish the release"
