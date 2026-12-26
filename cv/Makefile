#!/usr/bin/make

HUGO_VERSION := 0.173.1
CHROME_VERSION := 159.0.8154.112
CURRENT_ARCH := $(shell dpkg --print-architecture)
RELATIVEURLS := true
CHROME_FLAGS := --headless \
	--no-sandbox \
	--disable-gpu \
	--disable-dev-shm-usage \
	--hide-scrollbars \
	--no-pdf-header-footer \
	--run-all-compositor-stages-before-draw

bin/hugo: ## Download hugo binary (https://github.com/gohugoio/hugo)
	mkdir -pv ./bin
	case "$(CURRENT_ARCH)" in \
		amd64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-amd64.tar.gz" ;; \
		arm64) HUGO_FILE_NAME="hugo_$(HUGO_VERSION)_linux-arm64.tar.gz" ;; \
		*) echo "Unsupported architecture: $(CURRENT_ARCH)" >&2 && exit 1 ;; \
	esac; \
	curl -fsSL "https://github.com/gohugoio/hugo/releases/download/v$(HUGO_VERSION)/$${HUGO_FILE_NAME}" \
		| tar -xz -C ./bin hugo
	./bin/hugo version

bin/chrome/chrome-headless-shell: ## Download headless Chrome
	mkdir -pv ./bin ./tmp
	case "$(CURRENT_ARCH)" in \
		amd64) CHROME_FILE_NAME="linux64/chrome-headless-shell-linux64.zip" ;; \
		arm64) CHROME_FILE_NAME="linux-arm64/chrome-headless-shell-linux-arm64.zip" ;; \
		*) echo "Unsupported architecture: $(CURRENT_ARCH)" >&2 && exit 1 ;; \
	esac; \
	curl -fsSL "https://storage.googleapis.com/chrome-for-testing-public/$(CHROME_VERSION)/$${CHROME_FILE_NAME}" \
		-o ./tmp/chrome-headless.zip
	unzip -q -o ./tmp/chrome-headless.zip -d ./tmp
	mv ./tmp/chrome-headless-* ./bin/chrome
	rm -f ./tmp/chrome-headless.zip
	./bin/chrome/chrome-headless-shell --version

pdf: bin/chrome/chrome-headless-shell ## Render PDFs
	mkdir -p ./static/ru
	./bin/chrome/chrome-headless-shell $(CHROME_FLAGS) --print-to-pdf=./static/cv.pdf "file://$(CURDIR)/dist/index.html"
	mkdir -p ./static/ru
	./bin/chrome/chrome-headless-shell $(CHROME_FLAGS) --print-to-pdf=./static/ru/cv.pdf "file://$(CURDIR)/dist/ru/index.html"

start: bin/hugo pdf ## Start local hugo live server
	./bin/hugo server --watch --baseURL 'http://127.0.0.1:1313/' --port 1313

build: bin/hugo pdf ## Build static site and render CV PDFs
	HUGO_RELATIVEURLS=$(RELATIVEURLS) ./bin/hugo --minify -d ./dist

clean: ## Make some clean
	-rm -r ./bin ./dist ./tmp ./static/cv.pdf ./static/ru/cv.pdf ./.hugo_build.lock
