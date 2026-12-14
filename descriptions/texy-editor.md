Texy Editor adds a toolbar, a preview and image insertion to an ordinary form field for the Texy markup language. It is meant for websites, mostly on Nette, that store articles or comments in Texy and have so far used Texyla. Texyla depends on jQuery and is no longer developed; Texy Editor is a rewrite in TypeScript without runtime dependencies.

## What it does

- Draws the preview in the browser without asking the server. It can also use the output of Texy on the server.
- Switches between editing and preview or shows both side by side. F11 enlarges the editor to the whole window.
- Inserts an image from the clipboard or by drag and drop; your own function uploads it.
- Lets you set the toolbar buttons, keyboard shortcuts and colours. The interface is in Czech and English, and another language is added as a dictionary.
- Has plugins for YouTube videos, smileys, BBCode and your own syntax.
- Offers Markdown instead of Texy as a separate entry point.

## What to keep in mind

The parser drops javascript: links, but the `/--html` block passes HTML through unchanged, as the Texy syntax defines. Text from untrusted users therefore has to be sanitized on the server.

## How to start

```sh
npm install @nks-hub/texy-editor
```

The [playground](https://nks-hub.github.io/texy-ts-editor/) shows the editor without installation. The licence is MIT, and the code is on [GitHub](https://github.com/nks-hub/texy-ts-editor). The version is still below 1.0, so options may change between releases.
