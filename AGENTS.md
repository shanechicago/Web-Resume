## Cursor Cloud specific instructions

This is a static HTML/CSS/JS personal web resume with no build system, package manager, or backend.

### Running the site

Serve the site locally with Python's built-in HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/home.html` in a browser.

### Key notes

- There are no dependencies to install, no build step, and no test framework.
- jQuery is loaded from a CDN (`ajax.googleapis.com`); all other assets are vendored locally.
- The entry point is `home.html` (not `index.html`).
