# The Handoff

**Pass the project, not the guesswork.**

The Handoff inspects a coding project and generates a portable, reviewed handoff package for the next developer or AI assistant. It runs entirely in the browser, without accounts, uploads or executing the project's commands.

[Try The Handoff](https://michaelyblackwell-sys.github.io/handoff/)

## Use it

1. Open the web edition, or download and open `The Handoff.html` in a current Chrome or Safari browser.
2. Choose a folder or drop in source files. Try the synthetic Garden Notes example if you don't want to use your own project.
3. Inspect the detected technologies, dependencies, suggested commands and important files. ZIP archives must be extracted before import.
4. Optionally add owner notes, include the file inventory, or select bounded source excerpts.
5. Review the package and export Markdown or JSON.

Common generated directories, binaries, excluded private paths, large files and detected secret patterns are filtered. No uploaded project data is sent to a server; the page is self-contained, with a Content Security Policy that disallows network connections. Automatic secret detection is a precaution, not a guarantee. Always inspect the final export yourself. Suggested commands have not been run.

## Source

- `engine.js`: deterministic inventory, manifest parsing, evidence ranking, and export generation.
- `app.js`: browser UI, input handling, preview and download logic.
- `template.html`: Blueprint layout and CSS.
- `index.html` and `The Handoff.html`: identical self-contained web and offline builds.
- `build.js`: assembles the single-file builds.

```sh
npm run build
npm test
```

All 18 engine tests passed. The browser integration test is available in `tests/browser.test.js` (requires Playwright and Chromium); the browser executable can be configured through the test's environment. No dependency installation is needed to use the compiled HTML.

Copyright 2026 Michael Blackwell. All rights reserved.
