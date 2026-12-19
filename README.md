# phonometry-assets

The rendered animation clips of the [phonometry](https://github.com/jmrplens/phonometry) documentation, and the poster frame each one shows before it plays.

Nothing here is edited by hand. Every file is written by `make animations` or `make posters` in the phonometry repository, which renders the clips from the code under `scripts/figures/` and pushes the result here. The code that draws a clip lives there; this repository holds only what it produced.

They live apart from the code because they are binary and large. A clip is re-encoded whenever the code that draws it changes, and each re-encode stores the whole file again, which is what made cloning the main repository download gigabytes it did not need. Splitting them out keeps the code repository small and leaves this one to grow at its own pace.

## Layout

```
images/
  anim_<name>.webm            English, light theme
  anim_<name>_dark.webm       English, dark theme
  anim_<name>_es.webm         Spanish, light theme
  anim_<name>_es_dark.webm    Spanish, dark theme
  anim_<name>_poster.webp     poster frame, one per variant
  anim_<name>.gif             GIF edition of the two English variants, for README previews
```

The phonometry READMEs and the GitHub edition of its guides load them through `raw.githubusercontent.com`. The phonometry repository records which commit of this one its clips were rendered into, in `assets.lock`, and the hash each clip is served under in `site/src/data/clip-names.json`, and its CI checks that every clip its code expects is present here.

## The clip host

The documentation site serves the clips from the R2 bucket `phonometry-media` at `media.phonometry.dev`, not from this repository. Nothing here writes to that bucket or needs a Cloudflare secret: the phonometry deploy uploads the clips its `assets.lock` pins, each under a name its bytes give (`anim_<name>.<hash>.webm`, the hash being the start of the clip's git blob id), and never overwrites a key. A push to `main` here, a clip rendered for a pull request that has not merged included, therefore changes nothing the live site plays; the site moves to it when the phonometry commit that locks it is deployed.

## License

MIT, the same as phonometry. See `LICENSE`.
