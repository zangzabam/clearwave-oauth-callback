# clearwave-oauth-callback

Static GitHub Pages site that serves as the OAuth `redirect_uri` for ClearWave's
payroll-agent automation.

The single page at `/callback/` reads `?code=` and `?state=` from the URL,
displays the full URL with a copy-to-clipboard button, and links the user to
the private GitHub Actions workflow where the URL is pasted as input. The
auth code is exchanged for tokens **inside the private workflow** — never
on this page, never on this site, never anywhere outside the user's browser
and the private repo's runner.

No build step. No backend. No analytics. No external requests.

The actual payroll-agent code lives in a private repo.
