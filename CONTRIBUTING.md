# Contributing to Windrose Prow for Ipsum

Thank you for looking. Windrose Prow for Ipsum is part of [the Windrose Suite](https://www.webpresencecare.com/windrose/). The Suite is young, written with AI help, and I maintain it mostly alone: reviews from human developers are the most useful contribution right now.

## Ways to help

- **Review the code**: security, performance, accessibility, WordPress best practices, multisite edge cases. Open an issue describing what you found, with file and line.
- **Test on your setup**, especially what I do not test daily: Nginx, subdomain networks, mapped domains, large media libraries, many languages, right-to-left languages, object caches.
- **Report bugs**: what you did, what you expected, what happened, WordPress and PHP versions, other active plugins, and anything in `debug.log`.
- **Suggest features**: open an issue first. The Suite adds only what WordPress core lacks, so the first question is often "can core already do this?".

**Security issues are never reported in public issues.** See [SECURITY.md](SECURITY.md).

## Before a pull request

Please open an issue first, so we can agree on the approach. Then:

- Target WordPress 7.2+ and Ipsum as WordPress 7.2 ships it.
- Never modify WordPress core or Ipsum, and do not copy Ipsum's files here: a child theme adds to its parent.
- The theme is `style.css` and `styles/*.json`. No PHP, no `theme.json`, no templates, template parts or patterns of its own unless a change cannot be made without one: say why in the issue.
- A style variation is one file `styles/<name>.json` that core's theme.json schema accepts (CI checks it), with a `title` and Ipsum's six palette slugs (`base`, `contrast`, `accent-1`, `accent-3`, `accent-5`, `accent-6`), each in the role [README.md](README.md) gives it. Settings and presets first, custom CSS last.
- Colors must be readable: 4.5 to 1 or more between text and its background (WCAG 2.2 AA), for links and for buttons in their hover and focus states too.
- Names people see (a variation's `title`, the names of its colors) in US English. WordPress translates them with the theme's text domain, `windrose-prow-ipsum`.
- No request to another server: fonts are Ipsum's or files in the theme, never loaded from a font service.

## Checks

Every pull request must pass the repository's CI (`.github/workflows/ci.yml`). [README.md](README.md) says what it runs and how to run the same checks locally.

## AI-assisted contributions

My own work is written with Claude Code and says so in each commit (`Co-Authored-By`). If you use AI tools, please say so in your pull request too. Either way, you are responsible for having read, run and understood what you submit.

## License

By contributing, you agree that your contribution is licensed under GPL-2.0-or-later, like the rest of the project.
