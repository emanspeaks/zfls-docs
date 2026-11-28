# zfls-docs

A mirror of the documentation site of [zfls](https://github.com/cesiumlang/zfls), published with GitHub Pages under this repository's custom domain.

There is no content here. The workflow `.github/workflows/pages.yml` builds the site from zfls with zfls's own workflow (`site.yml`) and publishes it. To change the documentation, change it in zfls.

It runs when zfls publishes its own site: that workflow commits the hash of the commit it built to `source.txt` here, with a deploy key that can write to this repository alone, and the push starts the build. It also runs every day and by hand.
