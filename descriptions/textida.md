Textida reads files in parts, so it can open logs larger than the computer's memory. For JSON, XML, YAML and NEON it links the source text with a tree view. It also has search, comparison of versions, encoding conversion and a Markdown preview.

## What it does

- Jumps to a line or byte in a large file, even while the lines are still being numbered.
- Saves only what changed. Untouched bytes, the encoding and line endings stay as they were.
- Shows the same document as text or as hexadecimal values.
- Edits CSV and TSV in a table, and JSON values directly in the tree.
- Replaces text in a whole folder with a preview where single matches can be skipped.
- Opens Markdown as a page to read, or next to a live preview while you write.
- Works with Git: commits by individual changes, and a pull that fetches first.

## Where it runs

Public releases are for Windows 10 22H2 and later on x64 and macOS 14 and later on Apple silicon and Intel. Linux packages for x64 and ARM64 are marked as a preview. The application is free under the MIT licence. It has a local plugin API and a bundled MCP server, textida-mcp, that uses stdio.

The macOS package is signed and notarized. The Windows one has no publisher signature yet, so SmartScreen may show a warning at first launch.

## Where to start

Downloads, screenshots and guides are at [textida.nks-hub.cz](https://textida.nks-hub.cz/en). For Debian and Ubuntu there is also an [APT repository](https://repo.nks-hub.cz/) that updates the editor together with the system.
