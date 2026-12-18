# Mail Helper website

[Visit the website](https://ddtomtom.github.io/mail-helper-site/)

Mail Helper is a command-line tool for one person's Gmail account. This repository hosts the public information pages. The tool itself is private, and there is no sign-up or download.

## Pages

| Page | What you'll find |
| --- | --- |
| [Overview](https://ddtomtom.github.io/mail-helper-site/) | What the tool does and why it requests each Google permission |
| [Privacy policy](https://ddtomtom.github.io/mail-helper-site/privacy.html) | How the tool accesses, uses, and stores data |
| [Terms of use](https://ddtomtom.github.io/mail-helper-site/terms.html) | Who can use the tool and the limits of that use |

## Preview the site locally

Open the local copy of [index.html](index.html) in a browser. All three pages share [style.css](style.css) and [logo.png](logo.png).

To preview the site over HTTP, run this command from the repository root with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000/) and follow the links in the footer. Press `Ctrl+C` to stop the server.

The site uses static HTML and CSS. Previewing it requires no build step, Google sign-in, or access to an inbox.
