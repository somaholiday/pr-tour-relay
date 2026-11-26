# PR Tour relay

A static page that passes [Figma Embed API](https://developers.figma.com/docs/embeds/embed-api/)
messages between the PR Tour Chrome extension and an embedded Figma prototype.

Figma only accepts messages from `https` origins listed on an OAuth app, and it
rejects `chrome-extension://` origins. The extension frames this page, and this
page frames the prototype.

- Served at `https://somaholiday.github.io/pr-tour-relay/?src=<embed.figma.com/proto URL>`
- Only works when framed by a Chrome extension or `http://localhost`.
- Add `https://somaholiday.github.io` to your OAuth app's allowed embed origins.
