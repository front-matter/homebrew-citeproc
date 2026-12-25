# homebrew-citeproc

Homebrew tap for [citeproc](https://github.com/front-matter/citeproc), a
Citation Style Language (CSL) processor written in Go.

```bash
brew install --cask front-matter/citeproc/citeproc
```

Since v0.2.0 citeproc is a cask (`Casks/citeproc.rb`), written by
GoReleaser on each release. The v0.1.x formula is gone; `tap_migrations.json`
moves existing installs to the cask on `brew update`.
