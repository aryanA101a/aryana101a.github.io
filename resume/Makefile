TYPST_VERSION ?= 0.15.1
TYPST ?= .tools/bin/typst
PYTHON ?= python3
PHONE_NUMBER ?=
export PHONE_NUMBER

SRC := resume.typ
TEMPLATE := template-fork/coral-cv/lib.typ
STYLE := template-fork/coral-cv/style.css
DIST := dist
PDF := $(DIST)/Aryan_Arora_Resume.pdf
HTML := $(DIST)/index.html
HEADERS := $(DIST)/_headers
REDIRECTS := $(DIST)/_redirects
INFRA_SRC := infrastructure.typ
INFRA_DIST := $(DIST)/infrastructure
INFRA_PDF := $(INFRA_DIST)/Aryan_Arora_Infrastructure_Resume.pdf
INFRA_HTML := $(INFRA_DIST)/index.html

.PHONY: all site pdf html tools serve clean check cloudflare
.PHONY: FORCE
.PHONY: infrastructure infrastructure-pdf infrastructure-html infrastructure-serve

all: site

# Cloudflare Pages build target.
cloudflare: site

# Build both resume variants for local previews and deployment.
site: pdf html infrastructure

# The systems resume remains at the site root.
infrastructure: infrastructure-pdf infrastructure-html

infrastructure-pdf: tools $(INFRA_PDF)

$(INFRA_PDF): FORCE $(INFRA_SRC) $(TEMPLATE) $(STYLE)
	@mkdir -p $(INFRA_DIST)
	$(TYPST) compile --input "phone=$$PHONE_NUMBER" --format pdf $(INFRA_SRC) $(INFRA_PDF)

infrastructure-html: tools $(INFRA_HTML)

$(INFRA_HTML): FORCE $(INFRA_SRC) $(TEMPLATE) $(STYLE)
	@mkdir -p $(INFRA_DIST)
	$(TYPST) compile --input "phone=$$PHONE_NUMBER" --features html --format html $(INFRA_SRC) $(INFRA_HTML)

infrastructure-serve: site
	$(PYTHON) -m http.server 8000 --directory $(DIST)

tools:
ifeq ($(TYPST),.tools/bin/typst)
	./scripts/bootstrap-typst.sh $(TYPST_VERSION) .tools/bin
else
	@command -v $(TYPST) >/dev/null 2>&1 || { echo "Typst not found: $(TYPST)" >&2; exit 127; }
endif

pdf: tools $(PDF)

# PHONE_NUMBER is a build input, so rebuild artifacts even when only its value changes.
$(PDF): FORCE $(SRC) $(TEMPLATE) $(STYLE)
	@mkdir -p $(DIST)
	$(TYPST) compile --input "phone=$$PHONE_NUMBER" --format pdf $(SRC) $(PDF)

html: tools $(HTML) $(HEADERS) $(REDIRECTS)

$(HTML): FORCE $(SRC) $(TEMPLATE) $(STYLE)
	@mkdir -p $(DIST)
	$(TYPST) compile --input "phone=$$PHONE_NUMBER" --features html --format html $(SRC) $(HTML)

$(HEADERS): _headers
	@mkdir -p $(DIST)
	cp _headers $(HEADERS)

$(REDIRECTS): _redirects
	@mkdir -p $(DIST)
	cp _redirects $(REDIRECTS)

FORCE:

serve: site
	$(PYTHON) -m http.server 8000 --directory $(DIST)

check:
	@echo "Typst version pin: $(TYPST_VERSION)"
	@echo "Typst path: $(TYPST)"
	@echo "Cloudflare output: $(DIST)"
	@bash -n scripts/bootstrap-typst.sh
	@$(MAKE) --no-print-directory -n site >/dev/null
	@test ! -e resume.html
	@grep -q -- '--features html --format html' Makefile
	@grep -q 'target() == "html"' $(TEMPLATE)
	@test -f $(STYLE)
	@grep -q 'html.style(read("style.css"))' $(TEMPLATE)
	@echo "Project checks passed."

clean:
	rm -rf $(DIST) .tools
