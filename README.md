<div align="center">
  <br />
  <br />
  <a href="https://wangchujiang.com/paste-quick/">
  <img src="./assets/logo.png" alt="Paste Quick LOGO" width="160" height="160">
  </a>
  <h1>Paste Quick</h1>
  <!--rehype:style=border: 0;-->
  <p>
    <a href="./README.zh.md">中文</a> • 
    <a target="_blank" href="https://github.com/jaywcjlove/paste-quick/issues/new?template=bug_report.yml">Contact & Support</a> • 
    <a href="./CHANGELOG.md">Changelog</a>
  </p>
  <p>
    <a target="_blank" href="https://apps.apple.com/app/paste-quick/6723903021" title="Paste Quick for macOS">
      <img alt="Paste Quick for macOS" src="https://jaywcjlove.github.io/sb/download/macos.svg" height="51">
    </a>
  </p>
</div>

<div align="center">

minimum OS requirement: `macOS 14.0`

</div>

PasteQuick is a privacy-focused and simple clipboard management tool designed to help you efficiently manage various temporary data such as text, links, images, and code. It records everything you copy or cut and saves it in a history list, allowing you to quickly find and use clipboard records, greatly improving your productivity.

![Paste Quick Screenshot 1](./assets/screenshots-1.png)

![Paste Quick Screenshot 4](./assets/screenshots-4.png)

- **Privacy Protection**: All clipboard history is stored locally on your device, with support for excluding specific applications from being recorded, ensuring data security and privacy.
- **Multimedia Preview**: PasteQuick supports image thumbnail previews, allowing you to easily and quickly view copied images.
- **Customization Options**: The tool offers customizable list display options, allowing you to hide or show content based on your needs, fitting different usage scenarios.

![Paste Quick Screenshot 2](./assets/screenshots-2.png)

![Paste Quick Screenshot 3](./assets/screenshots-3.png)

PasteQuick is continuously being optimized and developed to bring more convenience to your daily work. We welcome your valuable feedback and suggestions!

## AI Direct Access to Clipboard

PasteQuick is powered by the [Model Context Protocol (MCP)](https://modelcontextprotocol.io), allowing AI assistants to directly access your clipboard.

![Paste Quick Screenshot 5](./assets/screenshots-5.png)

AI can retrieve, read, summarize, and analyze clipboard content, making it easy to build custom AI-powered workflows. Your clipboard data, now empowered by AI.

### Configure with Grok

```bash
# Add the PasteQuick MCP server
$ grok mcp add pastequick \
  --transport stdio \
  --scope user \
  -- "/System/Applications/PasteQuick.app/Contents/MacOS/PasteQuick" --mcp

# Remove the PasteQuick MCP server
$ grok mcp remove pastequick

# List configured MCP servers
$ grok mcp list

# Diagnose the connection status of the PasteQuick MCP server
$ grok mcp doctor pastequick
```

You can also configure it directly in `~/.grok/config.toml`:

```ini
[mcp_servers.pastequick]
command = "/Applications/PasteQuick.app/Contents/MacOS/PasteQuick"
args = ["--mcp"]
enabled = true
```

You can also add the following to an MCP client configuration, such as Claude Desktop or Cursor:

```json
{
  "mcpServers": {
    "musicer": {
      "command": "/Applications/Musicer.app/Contents/MacOS/Musicer",
      "args": ["--mcp"]
    }
  }
}
```

<!--idoc:config:
site: Paste Quick
title: A privacy-focused and simple clipboard management tool that efficiently handles various types of temporary data, including text, links, images, and code.
keywords: PasteQuick, clipboard manager, privacy tool, data management, text management, image management, link management, code snippet manager, macOS app
-->