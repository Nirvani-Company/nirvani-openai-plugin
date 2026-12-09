# Nirvani ERP for ChatGPT and Codex

Connect to your Nirvani workspace to look up contacts, review your pipeline, manage appointments, and use the operations your membership allows. Both clients discover tools from the hosted MCP server at `https://mcp.nirvani.ai/mcp`. This unfiltered address requests the full catalog. The tools available in a session depend on the client, your role, and the permissions you grant.

## ChatGPT

In a workspace with custom MCP apps enabled, open **Settings → Apps**, enable developer mode in advanced settings if required, and choose the option to create a custom app. Workspace administrators may manage this setting.

1. Name the app **Nirvani ERP**, enter `https://mcp.nirvani.ai/mcp` as the server URL, and select OAuth.
2. Connect with your Nirvani work email, select the intended workspace, and review the read and write permissions.
3. Select Nirvani ERP in a new chat. Ask “Use Nirvani to tell me which workspace and permissions I connected.” Verify the result of `nirvani_whoami` before working with records.

This is the custom app installation path. OpenAI manages publication in its public app directory separately. [ChatGPT developer mode](https://platform.openai.com/docs/guides/developer-mode)

## Codex

In a Codex CLI with plugin support, add the Nirvani Company marketplace and install the plugin:

```sh
codex plugin marketplace add Nirvani-Company/nirvani-openai-plugin
codex plugin add nirvani-erp@nirvani-company
```

Follow the sign-in prompt, open a new Codex session, and ask it to run `nirvani_whoami`. The plugin includes eight workflow skills covering workspace access, sales, inbox, scheduling, billing, marketing, reports, and automations. The skills point to the full tool reference, which marks every destructive and admin only tool, in the [Nirvani for Claude README](https://github.com/Nirvani-Company/nirvani-claude-plugin#tools).

For a standalone MCP connection without the plugin, use:

```sh
codex mcp add nirvani --url https://mcp.nirvani.ai/mcp
codex mcp login nirvani
```

## Tool discovery and access

To work with a smaller catalog in a manually configured connection, use a URL such as `https://mcp.nirvani.ai/mcp?toolsets=core,money`. Toolsets filter discovery. Choose read-only access at sign-in when a connection must be unable to write. For a first read, ask for the workspace's pipelines. Use a sandbox workspace for trial writes.

[Tool documentation](https://mcp.nirvani.ai/docs) · [Privacy](https://mcp.nirvani.ai/privacy) · [Support](https://mcp.nirvani.ai/support) · [Nirvani for Claude](https://github.com/Nirvani-Company/nirvani-claude-plugin)

## License

[Nirvani Plugin License](LICENSE). Copyright 2026 Nirvani Company. All rights reserved. You may install and run the plugin, unchanged, to use Nirvani with an account you are allowed to use. Beyond that, you may not copy, change, redistribute or resell it. Version 1.0.0 was released under the MIT License and stays under it. Nirvani and the Nirvani logo are trademarks of Nirvani Company; the license does not grant rights to them.
