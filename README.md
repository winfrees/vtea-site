# vtea.wiki

The source of [vtea.wiki](https://vtea.wiki), the website for VTEA (Volumetric Tissue Exploration and Analysis). GitHub Pages builds it from the `main` branch with Jekyll and the [Just the Docs](https://just-the-docs.com) theme.

| Folder or file | Contents |
|---|---|
| `index.md` | Home page |
| `v2/` | VTEA 2.0 for napari |
| `v1/` | VTEA 1.x for Fiji. Every page here shows the 1.x banner. |
| `v1/drafts/` | Unfinished 1.x tutorials, not built into the site |
| `vignettes/` | Images for the 1.x tutorials, kept at their original addresses |
| `datasets.md`, `cite.md`, `moving-to-2.md` | Pages shared by both versions |
| `redirects/` | One small file per old address, so links in papers keep working |

## Moving or renaming a page

Add a file to `redirects/` with the old address as `permalink` and the new one as `to`. Links to a section (`#...`) are carried over, so keep the section's heading the same.

## Building it on your computer

```bash
gem install bundler
printf 'source "https://rubygems.org"\ngem "github-pages"\ngem "webrick"\n' > /tmp/Gemfile
BUNDLE_GEMFILE=/tmp/Gemfile bundle install
BUNDLE_GEMFILE=/tmp/Gemfile bundle exec jekyll serve
```
