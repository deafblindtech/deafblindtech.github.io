# deafblindtech.github.io

Source for https://deafblindtech.github.io/, the home page for the DeafBlind Tech research projects.

It is a GitHub Pages site built with Jekyll and our own minimal layout (no theme). Edit the `.md` files at the root to change the pages.

## Accessibility rules for contributors

- Use one `#` heading per page (it comes from the page `title`). Then use `##` and `###` in order, without skipping levels.
- Write link text that makes sense out of context. Don't use "click here".
- Give every image alt text. If an image is decorative, use empty alt text.
- Give every video a transcript as well as captions.
- Don't add JavaScript widgets, carousels or animations.
- Before publishing, test with a screen reader (VoiceOver or NVDA) and, if possible, a braille display.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/.
