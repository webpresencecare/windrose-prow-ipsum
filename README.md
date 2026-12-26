# Windrose Prow for Ipsum

> Part of **[the Windrose Suite](https://www.webpresencecare.com/windrose/)**: WordPress for networks of sites, private by default, multilingual if you want it, free for everyone. Each Windrose plugin and theme works on its own.

A thin child theme of **Ipsum** (WordPress 7.2's default theme) for the Windrose Suite. It keeps Ipsum's templates, parts, patterns and fonts and adds **style variations**. Until 0.2.0 its name was Windrose Prow (folder `windrose-prow`); other parents have their own Windrose Prow theme.

- Requires WordPress 7.2 and PHP 8.4. Works on single sites and networks, with or without the other Windrose components.
- No PHP and no `theme.json` of its own (Ipsum's applies): `style.css` and `styles/*.json`.
- The variations here are for everyone. Your own brand's variation does not need a theme: Windrose Livery keeps style variations in the database.

## Style variations

Each variation is a file in `styles/`. It sets Ipsum's six colors by role, so content and patterns made for Ipsum keep their meaning:

| Slug | Ipsum's name and role | Open Sea |
|---|---|---|
| `base` | Base: page background | Foam `#f6f9fb` |
| `contrast` | Contrast: text, links, buttons | Deep water `#12263a` (14.6 on Foam) |
| `accent-1` | Accent (free for content) | Teal `#0b6e78` (5.7 on Foam) |
| `accent-3` | Strong Contrast: strong ink (hover, overlay) | Night sea `#0a2540` |
| `accent-5` | Surface: soft backgrounds | Mist `#e3eef3` |
| `accent-6` | Border: lines (20 %) | `#12263a33` |

These six slugs are the ones Ipsum has in WordPress 7.2, and Twenty Twenty-Five has them too. A variation sets all six and adds no slug of its own.

Fonts: Archivo (headings, 600) and Inter (text), both Ipsum's. Buttons: Night sea, Teal on hover, 6 px corners (set for buttons in general and for the Button block, whose corners Ipsum sets apart at 10 px).

What a variation can hold: anything `theme.json` holds (colors, gradients, duotone, fonts, sizes, spacing, widths, shadows, borders, element and block styles, custom CSS). Not templates, parts, patterns or code. A variation that brings its own font files needs them in the theme; a child's `fontFamilies` list replaces Ipsum's (it does not add to it), so such a theme lists Ipsum's fonts again.

Choosing a variation copies its values into the site's saved styles (`wp_global_styles`): a change to a variation file reaches a site only when the variation is chosen again.

To add a variation: a new `styles/<name>.json` (same palette slugs), then a release.

## Development

**Browser tests.** The Playwright test in `tests/e2e/` is not run on GitHub, and nothing in this repository installs or configures Playwright. To run it you need `@playwright/test` and `@axe-core/playwright` installed yourself, where Node finds them from that folder (from the theme's folder, `npm install --prefix tests/e2e --no-save @playwright/test @axe-core/playwright` puts them in `tests/e2e/node_modules`, which git ignores and the zip leaves out) and one of Playwright's browsers; a Playwright configuration of your own (`testDir` this folder, `baseURL` the main site's `https://` address, certificate errors ignored when the server's certificate is self-signed, and the stored login of a network administrator who uses the admin screens in English); and WP-CLI (`wp`) on the same machine, working on that network and able to delete a folder in its uploads folder. The test reads three environment variables: `WINDROSE_E2E_HOST` (the network's host, default `localhost`), `WINDROSE_E2E_WP_PATH` (the WordPress folder; without it WP-CLI finds WordPress from the folder the test runs in, and the test asks it for the folder) and `PROW_SCREENSHOT` (a file path: the test saves a 1200 × 900 picture of the front page with Open Sea there; not set, no picture). It expects a test network, never a live one: a subdirectory network at the root of its host, with Ipsum as WordPress 7.2 ships it (its style Blue Hour is looked for), this theme in the folder `windrose-prow-ipsum`, the Arabic language pack (`ar`) installed, and nothing active that makes a front page ask another host for a file. It creates the site `/prow-e2e/` (deleting one left by an interrupted run first), chooses Open Sea in the Site Editor, checks the colors and fonts on the front page, that the fonts come from the site and no request goes to another host, the page with axe (WCAG 2.2 AA) and Arabic right to left, then deletes the site and its uploads folder.

**Translations.** `languages/windrose-prow-ipsum.pot` is the template translators start from, made with WP-CLI from `style.css`, and the style files. WordPress loads a theme's translations from its `languages` folder itself, from files named by the language (`fr_FR.po` and `fr_FR.mo`, for example). Refresh the template when a name or the version has changed, from the theme's folder:

```
wp i18n make-pot . languages/windrose-prow-ipsum.pot --exclude=node_modules,vendor,tests,src,bin,dist --headers='{"Report-Msgid-Bugs-To":"https://github.com/webpresencecare/windrose-prow-ipsum/issues"}'
```

**On GitHub** (`.github/workflows/ci.yml`, every push to `main` and every pull request): every file in `styles/` against core's theme.json schema (https://schemas.wp.org/trunk/theme.json, with `ajv-cli`; the command is in the workflow), the headers of `style.css` that WordPress and the release need, and the zip built by `bash bin/build-zip.sh`, which refuses a variation that is not valid JSON. The three need no WordPress: Node for the first, and Bash with Python 3, rsync and zip for the build. Playwright stays local (it needs a running network). A tag `vX.Y.Z` that matches the `Version` header builds `windrose-prow-ipsum.zip` and publishes the release (`release.yml`).

## Status

Releases are on this repository's GitHub releases page: install the zip, and update the theme by hand from there (it has no updater). The theme is not on wordpress.org.

## Security

Please report vulnerabilities privately, never in a public issue: see [SECURITY.md](SECURITY.md).

## Contributing

Reviews, tests and issues are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## How this code is written

I write this theme with Claude Code (Anthropic's AI coding assistant): I design each feature, test it on real sites and review every release. Commits written with Claude say so in a `Co-Authored-By` line. Human review is especially welcome.
