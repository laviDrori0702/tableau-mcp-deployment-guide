# Tableau MCP deployment guide

A short, practical guide to self-hosting the [Tableau MCP server](https://github.com/tableau/tableau-mcp)
next to your Tableau Server, so everyone in your organization can use Claude Code or Cursor with
Tableau, each signed in as themselves (per-user OAuth, no shared credentials).

**Read it:** [index.html](index.html) — open it in a browser, or view the published page at
<https://laviDrori0702.github.io/tableau-mcp-deployment-guide/>.

## What it covers

1. The values you need (placeholders with fictional examples)
2. Prerequisites: Tableau Server 2025.3+, Node.js 22.7.5+, a TLS certificate
3. Setup: install, OAuth signing key, `tsm` redirect host, certificate, `.env`, first run
4. Running it at boot as a Windows scheduled task
5. Connecting Claude Code and Cursor
6. Troubleshooting by symptom

The examples are for a Windows host. Every hostname and value is a placeholder.

## Using Tableau's plugin

[tableau-plugin.html](tableau-plugin.html) is for readers who already run a server from the base guide.
It covers what Tableau's official Claude plugin needs from a self-hosted server: community changes
that keep uploads, the data-app template and workbook downloads on the server's own disk instead of
Amazon S3. You apply them to your own clones with your coding agent. The page has:

1. Copy-paste prompts for your agent: one for your `tableau-mcp` clone, one for the plugin.
2. What changed in the MCP server: the local file store, settings, feature flags, administrator
   steps and troubleshooting.
3. What changed in the plugin: a self-hosted build variant, Windows paths in the data-app skill,
   and the file size passed on workbook uploads.

## Not official

This is a community guide, not a Tableau document. For the full reference (Docker, Linux, every
environment variable) see Tableau's own
[deployment guide for Tableau Server](https://github.com/tableau/tableau-mcp/blob/main/docs/docs/enterprise/tableau-server.md).
