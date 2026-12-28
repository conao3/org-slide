<p align="center"><img src="docs/assets/banner.png" alt="org-slide: Presentation slides written in Org mode, viewable in Emacs or exported to HTML" width="880"></p>
<p align="center"><strong>Presentation slides written in Org mode, viewable in Emacs or exported to HTML</strong></p>
<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/org-slide" alt="License"></a> <a href="https://github.com/conao3/org-slide/stargazers"><img src="https://img.shields.io/github/stars/conao3/org-slide?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#presentations">Presentations</a> | <a href="#usage">Usage</a> | <a href="#license">License</a></p>

# org-slide

Technical talks with code listings and structured outlines are difficult to version and diff in binary slide formats. `org-slide` stores presentation decks as plain-text Org mode files that can be read directly in Emacs or exported to HTML and PDF.

## Quick Start

Clone the repository and open a deck in Emacs:

```sh
git clone https://github.com/conao3/org-slide.git
cd org-slide
emacs 2025-03-27-make-prolog-using-clojure-at-shibuya-lisp/main.org
```

Export from Emacs using one of the supported backends:

- **Reveal.js HTML** (requires `org-re-reveal`): press `C-c C-e R R` to generate `main.html`.
- **LaTeX PDF**: press `C-c C-e l p` to compile `main.pdf`.

## Presentations

| Date | Event | Title | Source |
| :--- | :--- | :--- | :--- |
| 2025-03-27 | Shibuya.lisp lispmeetup #115 | Clojureで学ぶ/作るProlog | [main.org](2025-03-27-make-prolog-using-clojure-at-shibuya-lisp/main.org) |

## Usage

Each talk lives in its own dated directory (`YYYY-MM-DD-<slug>/`) containing a `main.org` file and any local assets for that session.

- View outlines and code blocks directly inside Emacs with standard Org mode navigation.
- Export browser-ready slides with `org-re-reveal` for live presentations.
- Generate printable handouts or archive copies with Org's LaTeX PDF exporter.

## License

Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
