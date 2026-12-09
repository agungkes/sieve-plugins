# sieve plugins

A Claude Code plugin marketplace for [sieve](https://www.npmjs.com/package/@agungkes/sieve), an MCP server that keeps large tool output out of Claude's context.

## Install

In Claude Code:

```
/plugin marketplace add agungkes/sieve-plugins
/plugin install sieve@sieve-plugins
```

Then start a new session. The plugin needs Node 24.2 or newer on `PATH`.

## What the plugin adds

- The sieve MCP server with its ten `sieve_*` tools: sandboxed shell, TypeScript and Python execution whose large output is indexed instead of returned, full-text search over that output and over files and URLs you index, memories, session resume and stats.
- A PreToolUse hook that steers large file reads, WebFetch and curl output through sieve.
- Session journal hooks that record prompts, commands and edits, and bring a digest of the previous session into the next one.
- The sieve agent rules, injected at session start.

Everything stays on your machine (`~/.sieve`) unless you connect a sieve cloud project with `sieve login`.

## Updates and removal

The plugin follows the version of the `@agungkes/sieve` npm package. Update with `/plugin` or `claude plugin update sieve@sieve-plugins`, and remove it the same way. To use sieve without the plugin, or with Cursor or Gemini CLI, install the package (`npm install -g @agungkes/sieve`) and run `sieve setup`. `sieve setup` skips Claude Code when this plugin is enabled.
