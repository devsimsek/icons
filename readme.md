# icons

Public icon and logo hosting. SVG preferred; PNG allowed when SVG is not available.

## Layout

```
avatars/<name>/       personal avatars
companies/<name>/     company logos
projects/<name>/      project icons and logos
```

One folder per subject. Keep the source SVG and any exported PNG together, named after the subject (for example `projects/trakyl/trakyl.svg`).

## Usage

GitHub raw URLs work anywhere, but they send `content-type: text/plain`, so they will not render inside an `<img>` tag on other sites. For that, use the jsDelivr CDN, which serves the same files from this repo with correct content types and caching.

Raw (hotlinking, API responses, anything that does not need `image/*`):

```
https://raw.githubusercontent.com/devsimsek/icons/main/<category>/<name>/<file>.svg
```

jsDelivr CDN (`<img>` tags, favicons, app UIs):

```
https://cdn.jsdelivr.net/gh/devsimsek/icons@main/<category>/<name>/<file>.svg
```

Example, the Trakyl logo:

```html
<img src="https://cdn.jsdelivr.net/gh/devsimsek/icons@main/projects/trakyl/trakyl.svg" alt="Trakyl" width="32" height="32">
```

Pin the branch with `@main`, or pin a tag or commit SHA (`@v1.0.0`, `@<sha>`) for immutable, cache-forever URLs.

## Adding an icon

1. Create a folder under the right category: `<category>/<name>/`.
2. Commit the SVG (source of truth) plus any raster exports.
3. Push to `main`. The CDN picks it up within minutes.
