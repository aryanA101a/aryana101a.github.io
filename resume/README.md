# resume


## Cloudflare Workers Builds


Use:

```text
Build command:          make cloudflare
Root directory:         resume
Production branch:      main
Deploy command:         npx wrangler deploy --config ./wrangler.toml --assets ./dist
```

Cloudflare Workers Builds runs the build and deploy commands separately. A blank
deploy command can report a successful build without updating the live resume.
In this setup both commands start in `resume/`. Explicitly passing the config
and asset directory avoids Wrangler resolving `dist` against the repository root.


Set these build environment variables in Cloudflare Workers Builds:

```text
PHONE_NUMBER=<your phone number>
SKIP_DEPENDENCY_INSTALL=1
```


## Local build

```sh
make site
```

The phone number is supplied at build time through the `PHONE_NUMBER`
environment variable. It is included in the PDF and intentionally omitted
from the hosted HTML resume:

```sh
PHONE_NUMBER="(+91) 1234567890" make site
```


The phone number is included in the PDF and omitted from the hosted HTML resume.

By default this downloads Typst 0.15.1 into `.tools/bin/typst`. To use an already-installed Typst instead:

```sh
make TYPST=typst site
```

Preview locally:

```sh
make serve
```

Then open `http://localhost:8000`.

## Targets

```sh
make pdf          # resume.typ -> dist/resume.pdf
make html         # resume.typ -> dist/index.html
make site         # build HTML and PDF for both resume variants
make cloudflare   # Cloudflare Pages build target
make serve        # build + serve dist/ locally
make check        # project sanity checks
make clean        # remove generated output and downloaded tools
```

## Infrastructure-focused resume

`infrastructure.typ` is a secondary resume for platform and infrastructure engineering roles.
It emphasizes Linux, networking, virtualization, and systems tooling.
The original systems resume remains in `resume.typ`.

```sh
make infrastructure             # Build the secondary HTML and PDF
make infrastructure-serve       # Build both versions + serve on port 8000
PHONE_NUMBER="(+91) 1234567890" make infrastructure
```

Outputs are `dist/infrastructure/index.html` and
`dist/infrastructure/Aryan_Arora_Infrastructure_Resume.pdf`. The phone number is included only
in the PDF. Both versions share the template and HTML styles; the secondary
version has its own PDF download link.

The default `site` and `cloudflare` targets build both versions. The HTML pages
include a text link to the other version at the top-left of the page, with a
separate PDF download for each.
The systems version is available at `/` and the infrastructure version at `/infrastructure/`
(locally, `http://localhost:8000/infrastructure/`). Cloudflare redirects the old
`/backend/` page and PDF URLs to their new locations using `_redirects`.

## Theme

The customized PDF and HTML layouts use the Coral CV color palette:

- background: `#F4F3EE`
- text: `#2F2F2D`
- muted text: `#6F6E69`
- accent: `#DE5D3E`
- dividers: `#DEDDDA`

The PDF uses Libertinus Serif; the HTML uses the original Georgia serif stack.

## Typst HTML note

Typst HTML export is currently experimental and requires the `html` compiler feature. This project deliberately uses it so the hosted resume and PDF cannot drift apart. The template uses target-aware rendering instead of trying to force the paged A4 layout directly into the browser.

## Coral CV

The paged layout is derived from `@preview/coral-cv:0.1.0` and customized locally.
The upstream MIT-0 license is preserved in `template-fork/coral-cv/LICENSE`.
