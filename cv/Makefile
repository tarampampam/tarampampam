#!/usr/bin/make

HUGO_VERSION := 0.173.1
CURRENT_ARCH := $(shell dpkg --print-architecture)

bin/hugo: ## Download hugo binary
	mkdir -pv ./bin
	case "$(CURRENT_ARCH)" in \
		amd64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-amd64.tar.gz" ;; \
		arm64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-arm64.tar.gz" ;; \
		*) echo "Unsupported architecture: $(CURRENT_ARCH)" >&2 && exit 1 ;; \
	esac; \
	curl -fsSL "https://github.com/gohugoio/hugo/releases/download/v$(HUGO_VERSION)/$${HUGO_FILE_NAME}" | tar -xz -C ./bin hugo

start: bin/hugo ## Start local hugo live server
	./bin/hugo server --watch --baseURL 'http://127.0.0.1:1313/' --port 1313

build: bin/hugo ## Build static site
	HUGO_RELATIVEURLS=true ./bin/hugo --minify -d ./dist

#SHELL = /bin/bash
#
## Image page: <https://hub.docker.com/r/klakegg/hugo>
#HUGO_IMAGE := klakegg/hugo:0.101.0-ext-alpine
#RUN_ARGS = --rm -v "$(shell pwd):/src:rw" --user "$(shell id -u):$(shell id -g)"
#
#.PHONY : help shell start clean
#.DEFAULT_GOAL : help
#
#help: ## Show this help
#	@printf "\033[33m%s:\033[0m\n" 'Available commands'
#	@awk 'BEGIN {FS = ":.*?## "} /^[a-zA-Z_-]+:.*?## / {printf "  \033[32m%-18s\033[0m %s\n", $$1, $$2}' $(MAKEFILE_LIST)
#
#shell: ## Open shell into container with hugo
#	docker run $(RUN_ARGS) -ti --entrypoint /bin/sh $(HUGO_IMAGE)
#
#start: ## Start local hugo live server
#	docker run $(RUN_ARGS) -p 1313:1313 -ti $(HUGO_IMAGE) server \
#		--watch \
#		--logFile /dev/stdout \
#		--baseURL 'http://127.0.0.1:1313/' \
#		--port 1313 \
#		--bind 0.0.0.0
#
#build: ## Build static site
#	docker run $(RUN_ARGS) -e "HUGO_RELATIVEURLS=true" -e "HUGO_GOOGLEANALYTICS=" $(HUGO_IMAGE) --minify -d ./dist
#
#pdf: build ## Generate PDF files
#	wkhtmltopdf --lowquality ./dist/ru/index.html ./cv.pdf
#
#clean: ## Make some clean
#	-rm -R ./dist ./public ./resources ./.hugo_build.lock
