# Don't Post This — Privacy Policy Page

The privacy policy page for the [Don't Post This](https://chromewebstore.google.com/detail/dhncjhcicflegidpbdaijjfccjaepkkd) Chrome extension. Static HTML, served via GitHub Pages at https://rihards-putans.github.io/dont-post-this-privacy/ and linked from the Chrome Web Store listing.

Companion repos:
- Chrome extension: https://github.com/rihards-putans/dont-post-this-extension
- Backend: https://github.com/rihards-putans/dont-post-this-backend

## Why this exists

Chrome Web Store requires every extension to link a privacy policy. The extension collects no personal data and stores nothing, but the policy still has to explain what happens to the text the user submits (sent over HTTPS, forwarded to Anthropic, no logging). A single static HTML file deployed on GitHub Pages is the lightest possible way to host this.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole policy — self-contained HTML with inlined styles, no JS, no assets |
