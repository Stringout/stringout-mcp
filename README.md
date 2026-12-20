# Stringout MCP server

Give GitHub Copilot in VS Code access to screen recordings, customer interviews, and product demos alongside your code. [Stringout](https://stringout.com) finds the relevant moments so you can trace a recorded bug, check a design decision against customer feedback, or cut a release video from your changelog.

**Original recordings stay on the Mac where you index them.** A screen recording can expose customer data, internal tools, or unreleased features. Stringout indexes and searches local footage on that Mac, so you can use it without uploading entire recordings or attaching them to an issue.

Requests and results pass through Stringout’s servers. Your assistant can receive selected frames, transcript text, and metadata. Those results can still contain sensitive information and are subject to your AI provider’s privacy terms.

## Try these prompts in Copilot Chat

### Trace a bug from a screen recording

> Find the recording where the export dialog freezes. Show me the last few actions before it stops responding, with timestamps. Then find the handler for that action in this workspace and suggest a test that could reproduce the failure.

### Connect customer feedback to code

> Search our interviews for people who struggled to invite a teammate. Quote two examples with timestamps. Compare what they expected with the invite flow in this repo and suggest one change.

### Make a release demo

> Read the latest entry in CHANGELOG.md. Find a screen recording for each new feature and flag anything we haven’t captured. Assemble a 60-second walkthrough in changelog order and save it as a new sequence in Stringout.

## Connect your footage

For local footage, [install Stringout on your Mac](https://stringout.com/download), sign in, and index a folder of media. Keep Stringout running and your Mac online while you work. The Free plan includes search and editing on your own computers. A paid team can also search its published library.

Stringout hosts the [Model Context Protocol](https://modelcontextprotocol.io/) server. Connect directly with this URL.

```text
https://api.stringout.com/mcp
```

### Set up GitHub Copilot in VS Code

1. Open the Command Palette and run **MCP: Add Server**.
2. Choose **HTTP**, paste `https://api.stringout.com/mcp`, and name the server `stringout`.
3. Choose **Global → Copilot Global** to use it across workspaces. Review the server details before trusting it.
4. In Copilot Chat, ask **“Which team and computers can I access in Stringout?”** Sign in to Stringout when prompted, select your team, and approve access.

If your Mac is missing, ask the assistant to connect your computer, then confirm the request in Stringout. For setup options and organization policies, see [VS Code’s MCP guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

### Other assistants

- **ChatGPT** — [Install the official Stringout plugin](https://chatgpt.com/plugins/plugin_asdk_app_6afc86bc4b088191ab67da683affbcf8) and sign in with your Stringout account.
- **Claude and Codex** — Follow the [Stringout setup guide](https://stringout.com/assistants).
- **Other MCP clients** — Use the same endpoint with Streamable HTTP and OAuth. Choose Client ID Metadata Documents (CIMD) if prompted. You don’t need an API key.

## Edit an interview

Start with an interview and a few supporting shots. Adapt these prompts to your footage.

> Find the moment in the interview where the chef explains why she opened the restaurant. Show me three exact quotes with source filenames and timecodes.

> Find shots of the kitchen before service and the first guests arriving. Show me the matches before you edit.

> Build a 30-second rough cut around the second quote. Start on the chef, then cut to the kitchen while her voice continues. Save it as a new sequence in Stringout.

Open the cut in Stringout to review the timeline or export it to Premiere Pro, DaVinci Resolve, Final Cut Pro, or Avid Media Composer.

### Inside ChatGPT

The [official Stringout plugin](https://chatgpt.com/plugins/plugin_asdk_app_6afc86bc4b088191ab67da683affbcf8) lets you review a cut right in the conversation. Here, ChatGPT assembled a 30-second vertical video and opened the timeline for review.

![ChatGPT showing a Stringout preview, source clips, Spanish transcript, and a 30-second timeline with video and audio tracks](assets/stringout-chatgpt.jpg)

## Manage access

Connecting an assistant lets it search footage and save changes within your team’s permissions. To revoke access, open **Settings → AI** in the Stringout desktop app, open the assistant’s menu, and choose **Disconnect**.

[Privacy policy](https://stringout.com/legal/privacy-policy) · [Support](mailto:support@stringout.com) · [Report a security issue](SECURITY.md)
