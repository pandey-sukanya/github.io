# Personal academic website

A self-contained GitHub Pages starter, with a custom Minimal Mistakes-inspired layout and a textured slate chalkboard. The build uses Python, Pandoc and Poppler instead of Jekyll/Jekyll Scholar, so the bibliography and LaTeX conversion can share one build pipeline. No local installation is required for routine editing through GitHub.

## Preview before publishing

Download and unzip the separate `academic_website_preview.zip`. Open `index.html` in your browser. The static preview includes a clearly labelled sample post. Do not upload the preview ZIP as your repository; use the source ZIP instead.

## Publish for the first time

1. Create a **public** GitHub repository named exactly `YOURUSERNAME.github.io` (replace YOURUSERNAME with your GitHub username).
2. Extract the source ZIP. Upload the *contents* of the extracted directory, not the enclosing directory or the ZIP itself. The `.github/workflows/pages.yml` file is essential. On macOS use Command+Shift+. to reveal hidden files. If GitHub's upload dialog omits `.github`, create the workflow separately using Add file → Create new file and type `.github/workflows/pages.yml` as its name; paste in the provided file's contents. Alternatively use GitHub Desktop to commit and push the entire folder, including hidden files.
3. In the repository, open **Settings → Pages** and select **GitHub Actions** as the Source. Open **Actions**, select “Build and publish academic site” and use Run workflow if necessary. The workflow is configured for the `main` branch; change the workflow if you use another default branch.
4. On a successful deployment, Settings → Pages shows the public URL. Every push to `main` rebuilds the site. If a build fails, open Actions, select the run, and expand the failing step. The previous published site remains in place.

## Make the site yours

- Edit `content/profile.json` using GitHub's pencil button. Review the biography, affiliation, teaching and CV entries before publishing. Fill in `email`, `scholar`, and `github` with your professional email and full URLs. Empty links are omitted.
- Upload a profile photo under `assets/` and set `photo` to `assets/your-photo.jpg`. Until then a neutral placeholder appears.
- CV is an HTML page only. Update `appointments`, `education`, and `awards`. Entries are displayed in the order supplied, so list newest first. Empty awards are hidden. There is no CV PDF.
- Add optional `projects` or `talks` entries as objects with `title` and `detail`. Their navigation tabs appear automatically when populated. Teaching uses the same format.
- Delete `posts/example/` once you have your own first post. The sample is not your published work.

## Publications

Paste your own bibliography into `content/papers.bib`. The build reads the BibTeX database and groups by year. Use standard `author`, `title`, `year`, `journal` or `booktitle`, `doi`, `url`, `abstract`, and `keywords` fields. For arXiv use the full https://arxiv.org/abs/... in `url`; a direct PDF URL may be used as the URL field instead. The displayed citation copy is regenerated from parsed fields, not a byte-for-byte copy of your original entry. Research area filtering uses `keywords`. Classification is inferred from entry type. No real publications are included yet.

## Publish an Overleaf article (no Markdown)

1. In Overleaf, use an ordinary article project. You can start from `overleaf-starter.zip` (upload it as a new Overleaf project) or copy `posts/example/` as a reference. Name the main file `main.tex` if possible. For each Ipe figure, export/save a **single-page PDF**. Include it in your document using `\includegraphics{figures/name.pdf}`; keep all figures and bibliography in your project.
2. Download the source ZIP from Overleaf. Rename it with a unique lowercase slug, e.g. `tree-metrics.zip`. Upload it to `posts/uploads/` in your GitHub repository. Alongside it create `tree-metrics.json`, by copying `posts/uploads/metadata-example.json` and editing its values. Both files must be present before a successful build. For convenience, use GitHub Desktop to commit both at once.
3. The build extracts the ZIP into a temporary directory, converts LaTeX to HTML, converts each PDF figure to SVG, copies web-compatible images, resolves citations, and generates the post and homepage excerpt. The original ZIP remains in the repository, not in the published web output. Remember that a public repository exposes source files: never upload private drafts or confidential figures.
4. The article appears in the homepage feed and the archive. If you prefer, use a folder `posts/tree-metrics/` containing `post.json`, `main.tex`, the `.bib` file and figures instead of the ZIP method.

### Metadata

`title`, `date` (YYYY-MM-DD), `categories` (array of strings), `excerpt`, and `source` are the basic fields. `source` is the path to the primary .tex relative to the project. For a full cross-post, add `platform`, `original_url` (only if originally published elsewhere; used for canonical URL) and/or `discussion_url`. Set `sample` to true only for examples. Keep all paths relative and avoid spaces in slugs.

### Supported authoring subset

The example exercises AMS math, theorem and definition environments declared with `\newtheorem`, proofs, labels and refs, a labelled single equation, `\newcommand` for a simple math macro, a citation and BibTeX bibliography, a PDF figure and caption, and a Python verbatim block. MathJax is bundled locally. Use explicit PDF extensions in `\includegraphics`. Source conversion does not run a full TeX engine, so PDF-specific layout packages are not reproduced. TikZ compilation is deliberately not implemented.

Pandoc can handle many ordinary lists, tables, footnotes, hyperlinks and AMS math constructs. Complex theorem styles/counters, `cleveref`, `algorithm2e`/`algorithmicx`, `tcolorbox`, subfigures, intricate macros, and multi-equation numbering have not been validated. Unsupported raw LaTeX triggers a build error when detected; this is not a complete detector for every unsupported TeX construct. Use `\begin{verbatim}` for pseudocode as a fallback. Preview every post before sharing. PDF figures are converted faithfully, not recoloured: choose light strokes on transparent backgrounds in Ipe if you want the chalk effect, or retain a light figure background for dark strokes. Multi-page PDFs are rejected. Only upload trusted projects; no TeX shell escape or full TeX compilation is used.

## LessWrong / Alignment Forum

For an external-only article, add an entry to `content/external-posts.json`, for example (replace all example values before use):

```json
[{"title":"Your article title", "date":"2026-12-05", "categories":["AI alignment"], "excerpt":"Your summary", "platform":"LessWrong", "url":"https://www.lesswrong.com/posts/your-real-post-id", "aliases":[], "discussion_url":"https://www.lesswrong.com/posts/your-real-post-id"}]
```

Use `aliases` for alternative URLs of the same article, e.g. the Alignment Forum counterpart. The build skips an external entry if its URL or aliases match an existing local cross-post or earlier external entry (trailing slash ignored). There is no automatic import or remote posting. For a full cross-post, upload its Overleaf source as usual and supply the external metadata. A portable Markdown export is generated alongside the article for manual copying, but platform-specific formatting, images and math may need adjustment. Do not need to write Markdown yourself. No live posting or automatic importer is enabled.

## Local build (optional)

Install Python 3.11+, Pandoc 3.x and Poppler utilities (pdfinfo/pdftocairo), then `python -m pip install -r requirements.txt` and `python scripts/build.py`. Open `_site/index.html` or run `python -m http.server 8000 --directory _site`. Set `SITE_URL` to your actual site address to generate absolute RSS and sitemap URLs. The deployment workflow sets it automatically. Tested locally with Pandoc 3.1.11.1; GitHub Actions deployment itself has not been run.

The slate texture is procedurally generated for this site. MathJax is distributed with its bundled Apache license. `DESIGN-PROMPT.txt` records the full original design specification; this starter implements the core features with a simpler static generator, not the actual Minimal Mistakes theme. See `TESTS.txt` for verification and limitations.
