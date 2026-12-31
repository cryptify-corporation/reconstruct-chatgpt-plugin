# Reconstruct for ChatGPT and Codex

Turn published products into code and editable designs from ChatGPT and Codex. The plugin adds the [Reconstruct](https://reconstruct.dev) MCP server at `https://reconstruct.dev/mcp` and agent skills.

## Install

Clone this repository and import its directory as a local plugin in Codex, then sign in to Reconstruct when Codex asks for it. To connect without the plugin, follow the [connection guide](https://reconstruct.dev/docs/connect-ai-agents).

`plugin.json` and `mcp.json` describe the portable plugin; `.codex-plugin/plugin.json` and `.mcp.json` describe the same plugin for Codex.

## What you can do

- Find interface examples and compare how several products solve the same task.
- Find a published product and get its code: the whole product, one page, one section, its components or its design tokens.
- Put the result into an existing project.
- Turn a generated project into your own site: texts, links, pictures, brand colors and sections.
- Restore original assets you have the rights to with Reconstruct CLI, on your computer.
- Map design tokens, export web designs to Figma or Penpot, and get fonts and images that are available for download.
- Compare your code with the reference and get a list of the differences.

The agent skills are the same in every plugin: [Reconstruct AI skills](https://github.com/cryptify-corporation/reconstruct-ai-skills).

## Example

```text
Add the pricing page of <product> from Reconstruct to this project.
```

More prompts: [prompt examples](https://reconstruct.dev/docs/prompt-examples).

## Access

Reading reconstructions requires a Reconstruct account. New code and design results use your [monthly allowance](https://reconstruct.dev/docs/mcp-tools#usage-limits). See the [privacy policy](https://reconstruct.dev/privacy), the [terms](https://reconstruct.dev/terms) and [support](https://reconstruct.dev/support).

## License

Part of Reconstruct, a product owned by Cryptify. Copyright (c) 2026 Cryptify. All rights reserved. Provided under a proprietary license for personal or internal business use with Reconstruct; see [LICENSE](LICENSE).
