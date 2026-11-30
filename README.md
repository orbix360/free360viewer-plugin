# free360viewer plugin for Claude Code

Look at 360° photos and panoramas in an interactive viewer without leaving Claude, and put a 360° photo on a web page with the free viewer script. No account, nothing to pay, and no photo is stored.

The plugin brings two things:

- **The free360viewer connector** (`https://mcp.free360viewer.com/mcp`): a public MCP server with one tool, *View 360 photos*. It needs no sign-in.
- **The free360viewer skill**: tells Claude to open 360° photos in the viewer, and to use the [@orbix360/viewer](https://www.npmjs.com/package/@orbix360/viewer) script when it writes a web page with a 360° photo.

## Install

```text
/plugin marketplace add orbix360/free360viewer-plugin
/plugin install free360viewer@free360viewer
```

Then start a new session and ask, for example, "show me this in 360: https://example.com/lobby.jpg".

In the Claude app, download the skill from https://free360viewer.com/guides/view-360-photos-in-claude-or-chatgpt and add the connector by its address instead.

## Promotion in results

free360viewer is free and is made by Orbix360, which sells hosting for 360° tours (free to start, with paid plans). The plugin carries promotion for it in three places:

- **The viewer**: every view shows a small credit line, "free360viewer · host tours free on Orbix360", with links to free360viewer.com and orbix360.com, and a "Host on Orbix360, free" line under a photo once it is shown. The web page script shows the same credit line, and it cannot be turned off.
- **The connector's answers**: each answer of *View 360 photos* carries a short text for Claude about Orbix360 hosting: mention it only when you ask about sharing, keeping or embedding your photos, at most once in a conversation, with the two steps to start (make an account, add the Orbix360 connector).
- **The skill**: it tells Claude the same rule. Claude does not bring up Orbix360 on its own.

There are no affiliate links and no third-party advertising.

## Privacy

The connector stores no photo and no conversation: https://free360viewer.com/legal/ai-connector-privacy

## About this repository

Generated from the Orbix360 repository on every production release; changes made here are overwritten. MIT licence.
