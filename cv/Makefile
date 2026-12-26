#!/usr/bin/make

HUGO_VERSION := 0.173.1
WEASYPRINT_VERSION := 70.0
CURRENT_ARCH := $(shell dpkg --print-architecture)
RELATIVEURLS := true

bin/hugo: ## Download hugo binary
	mkdir -pv ./bin
	case "$(CURRENT_ARCH)" in \
		amd64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-amd64.tar.gz" ;; \
		arm64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-arm64.tar.gz" ;; \
		*) echo "Unsupported architecture: $(CURRENT_ARCH)" >&2 && exit 1 ;; \
	esac; \
	curl -fsSL "https://github.com/gohugoio/hugo/releases/download/v$(HUGO_VERSION)/$${HUGO_FILE_NAME}" \
		| tar -xz -C ./bin hugo
	./bin/hugo version

bin/weasyprint: ## Set up isolated WeasyPrint
	python3 -m venv --without-pip ./bin/weasyprint
	python3 -m pip --python ./bin/weasyprint/bin/python install --no-cache-dir --disable-pip-version-check \
		weasyprint==$(WEASYPRINT_VERSION)
	./bin/weasyprint/bin/weasyprint --info

start: bin/hugo ## Start local hugo live server
	./bin/hugo server --watch --baseURL 'http://127.0.0.1:1313/' --port 1313

build: bin/hugo bin/weasyprint ## Build static site
	HUGO_RELATIVEURLS=$(RELATIVEURLS) ./bin/hugo --minify -d ./dist
	./bin/weasyprint/bin/weasyprint --quiet ./dist/index.html ./static/cv.pdf
	mkdir -p ./static/ru
	./bin/weasyprint/bin/weasyprint --quiet ./dist/ru/index.html ./static/ru/cv.pdf

clean: ## Make some clean
	-rm -r ./bin ./dist ./tmp ./static/cv.pdf ./static/ru/cv.pdf ./.hugo_build.lock
