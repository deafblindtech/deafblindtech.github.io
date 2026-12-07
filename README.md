# deafblindtech.github.io

Source for https://deafblindtech.github.io/, the website for the DeafBlind Tech Research Initiative (built with Jekyll)

Contributing guidelines, the Code of Conduct and the accessibility policy are shared across the organization, in the [deafblindtech/.github](https://github.com/deafblindtech/.github) repository. Please read the [accessibility policy](https://github.com/deafblindtech/.github/blob/main/ACCESSIBILITY.md) before contributing.

## Writing pages

- Each page's `title` becomes its only top-level heading, so start page content at `##`.
- To add a page to the menu, add it to `nav` in `_config.yml`. Keep the menu short.
- The website's accessibility statement for visitors is `accessibility.md`. Update its "What we have tested" section as testing happens.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/.

Close any files you have open in Emacs first. Jekyll 3 crashes on the `.#filename` lock files that Emacs creates.

## Automated accessibility check

On every push and pull request, `.github/workflows/accessibility.yml` builds the site and runs [pa11y-ci](https://github.com/pa11y/pa11y-ci) on every page in the sitemap. Its settings are in `.pa11yci.json`.
