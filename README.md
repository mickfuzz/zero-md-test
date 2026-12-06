# Zero-md + Pages CMS proof of concept

## Local preview
From this directory run `python3 -m http.server 8000` and open http://localhost:8000. Internet access is needed for the Zero-md CDN module. Do not open index.html directly from disk.

## GitHub
Create a public repository and upload all files, including `.pages.yml` and `.nojekyll`. In Settings > Pages select Deploy from a branch, main, / (root). Open the published URL.

## Pages CMS
Open https://app.pagescms.org/, connect the repository and open Home page. Type `/` on a new line and search for Image on left, Image on right, Centred image or Full-width image. Insert the snippet. Replace the sample image using the editor image controls (or remove it and insert a new image inside the same container). Edit the text and save. Inspect the Markdown source and check that the div class survives. Check the published site after deployment.

The image paths are relative to the website root document, so this one-page demo is intended to work on a GitHub project site as well as a custom domain. Check the actual path produced by the CMS after an upload. If it adds a leading slash, configure the media output to match your deployment base path. If CMS adds front matter, remove it or configure Zero-md to handle it before extending the demo.

The layout is illustrative, not Judy's actual design. The CMS round-trip and CDN rendering have not been live-tested. Snippets require the current Pages CMS rich-text editor with html.keep support. The visual editor may not show the final CSS layout; check the published page. No custom build workflow is included.
