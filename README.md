# laravel-face-search-guide

A plain explanation of what a face search can and cannot tell you, with a tool built in.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

**Be upfront about limits.** Similar faces are not the same person; results need checking.

**Small.** Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.

## Using it

- [ ] `composer require` this package (or add it as a path repository).
- [ ] Set `FACESEEK_REF` in `.env`.
- [ ] Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Blade component version
- Publishable config
- Pest tests

## Related

Related Space on Hugging Face: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/. Handy for checking your expectations before you build anything.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
