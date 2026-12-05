> **This package is no longer maintained.** Since django-lfs 1.6 the default theme is part of django-lfs as
> `lfs.theme`, in `LFS_APPS`, with its URLs in `lfs.core.urls`. Remove `lfs_theme` from `INSTALLED_APPS` and its URL
> include, and uninstall lfs-theme; see the
> [upgrade notes](https://docs.django-lfs.com/introduction/upgrade_notes.html). The history of this repository
> continues in [django-lfs](https://github.com/diefenbach/django-lfs/tree/main/lfs/theme).

# What is it?

The default theme for LFS (django-lfs), an online shop based on Django: a responsive Bootstrap 5 storefront with
category navigation, live search, cart, and a three-step checkout.

# Installation

Add `lfs_theme` to `INSTALLED_APPS` before the LFS apps, so its templates win, and include its URLs:

```python
urlpatterns += [
    path("theme/", include("lfs_theme.urls")),
]
```

The mobile menu is then loaded when it is first opened, instead of being part of every page; without the URLs it is
part of every page.

# Optional add-ons

The theme works without any optional add-on. When one is installed, the theme shows its parts automatically:

* lfs_carousel: image slider on the home page (Swiper is loaded only there)
* lfs_bulk_prices, lfs_samples: bulk discounts and free samples on the product page
* lfs_cookie_consent: cookie banner and a "Cookie settings" link in the footer
* lfs_gtm: Google Tag Manager and e-commerce events
* lfs_stripe: card payment fields in the checkout

# Shop content

* Logo: the shop's image (Manage > Shop); without one the shop name is shown.
* Footer columns: the first three static blocks.
* Footer links (imprint, terms, privacy, ...): the actions of the group "Footer".
* Colours: `static/lfs_theme/scss/_colors.scss`; other Bootstrap settings (fonts, radii, spacing): `static/lfs_theme/scss/bootstrap-custom.scss`. Then `npm run build:css`.

# Development

CSS and the vendored libraries (Bootstrap, Bootstrap Icons, Swiper, htmx) are built with npm:

```sh
cd lfs_theme
npm install
npm run build        # vendor files and CSS
npm run build:css    # theme CSS and Bootstrap, after changing the SCSS
npm run watch:css    # the same, again on every save of an SCSS file
```

Commit the built CSS with the SCSS; CI rebuilds it and fails when the two differ.

Tests, with the published django-lfs and add-ons from PyPI (needs uv):

```sh
uv sync --all-groups
bin/test
uv run ruff check . && uv run ruff format --check .
```

# License

BSD (see LICENSE.txt). The vendored libraries in `static/lfs_theme/vendor` are MIT (Bootstrap, Bootstrap Icons,
Swiper) and 0BSD (htmx).
