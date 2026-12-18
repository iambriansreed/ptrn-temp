# @ptrn/mcp

## 0.1.0

### Minor Changes

- def2c6b: First public release. A Model Context Protocol server (`ptrn-mcp`, over standard input and output) that gives coding assistants the component catalog with props and examples, icon search, the tokens, the consumer guide, and `validate_code`, which checks generated code against the design system. Run in a project, it answers from the `catalog.json` the installed `@ptrn/react` ships, so it describes the version the project uses. `dist/http.js` serves the same tools over HTTP, for any published release at `/v<version>/mcp`.

### Patch Changes

- 5f2caef: Plainer descriptions: component, prop, attribute and spec text no longer uses em dashes, arrows, curly quotes or acronyms, and the Model Context Protocol server's messages use three dots instead of an ellipsis character.
