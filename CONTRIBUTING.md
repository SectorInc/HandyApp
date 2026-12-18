# Contributing to HandyApp

Thanks for helping improve this static website prototype! Open an issue before making a large change; focused fixes, accessibility improvements, and documentation updates are welcome.

## Run the site

There is no build step or dependency installation. From the repository directory, run `python -m http.server 8000` and open `http://localhost:8000/handyapp.html`.

## Make and verify your change

1. Fork the repository and create a branch for your change.
2. Keep changes focused. Preserve the existing page links and the case-sensitive `IMG/` asset paths unless you update all references.
3. Manually check the affected page in a browser, including a narrow/mobile viewport and keyboard navigation. There is no automated test suite yet.
4. Open a pull request with a short explanation and screenshots for visual changes.

HandyApp is currently a static prototype: forms navigate between pages and do not provide real account or booking services. Please don't submit real personal information.
