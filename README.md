# persona-oauth-redirect

Static OAuth redirect page for the Persona Android app.

`linkedin.html` forwards LinkedIn's authorization response (`?code=...&state=...`)
to the app's deep link: `persona://oauth/callback?...`.

Register this URL as the LinkedIn app's Authorized redirect URL:
`https://sumitparakh.github.io/persona-oauth-redirect/linkedin.html`
