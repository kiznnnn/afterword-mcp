<p align="left"><a href="https://getafterword.me"><img src="https://getafterword.me/icon-512.png" alt="Afterword for Mac" width="56" height="56" /></a></p>

# Afterword MCP Server (`afterword-mcp`)

Connect your **100% local, offline Mac meeting notes** to **Claude Code**, **Claude Desktop**, **Cursor**, and any Model Context Protocol (MCP) client — with **zero cloud APIs, zero open network ports, and 0 KB uploaded**.

`afterword-mcp` ships directly inside [Afterword for Mac](https://getafterword.me/) (`/Applications/Afterword.app/Contents/MacOS/afterword-mcp`). It runs over `stdio` and gives your AI assistant read-only access to the plain Markdown (`.md`) meeting and lecture notes saved on your Mac or Obsidian vault.

---

## Why Afterword + MCP?

- **Zero Meeting Bots:** Afterword captures Zoom, Google Meet, Microsoft Teams, Slack Huddles, FaceTime, and in-person lectures quietly from your macOS menu bar.
- **100% Local & Offline (0 KB Cloud):** Transcription and AI summaries run locally on Apple Silicon (Apple Intelligence, Ollama, or LM Studio). `afterword-mcp` opens no ports and makes zero network connections.
- **Plain Markdown & Obsidian Ready:** Every call saves as a standard `.md` file with YAML frontmatter, Summary, Decisions, `- [ ]` action items, and timestamped speaker transcripts.
- **One-Time Pricing:** 7 days free (no card), then `$39` once for up to 3 Macs (or `$7/mo`).

---

## Install Afterword on Mac

**Direct Download:** [getafterword.me/download](https://getafterword.me/download) (macOS 26+, Apple Silicon)

**Homebrew:**
```bash
brew install --cask kiznnnn/afterword/afterword
```

---

## Quick Setup

### Claude Code (1-liner)
```bash
claude mcp add afterword -- "/Applications/Afterword.app/Contents/MacOS/afterword-mcp"
```
Full guide: [getafterword.me/mcp/claude-code](https://getafterword.me/mcp/claude-code)

### Claude Desktop
Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "afterword": {
      "command": "/Applications/Afterword.app/Contents/MacOS/afterword-mcp"
    }
  }
}
```
Full guide: [getafterword.me/mcp/claude-desktop](https://getafterword.me/mcp/claude-desktop)

### Cursor
Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "afterword": {
      "command": "/Applications/Afterword.app/Contents/MacOS/afterword-mcp"
    }
  }
}
```
Full guide: [getafterword.me/mcp/cursor](https://getafterword.me/mcp/cursor)

### Custom Notes Folder / Obsidian Vault Override
By default, `afterword-mcp` reads the notes folder configured in Afterword's Settings (including your Obsidian vault). To override it explicitly, set `AFTERWORD_FOLDER`:
```json
{
  "mcpServers": {
    "afterword": {
      "command": "/Applications/Afterword.app/Contents/MacOS/afterword-mcp",
      "env": {
        "AFTERWORD_FOLDER": "/Users/you/Obsidian/Meetings"
      }
    }
  }
}
```
Full Obsidian guide: [getafterword.me/mcp/obsidian](https://getafterword.me/mcp/obsidian)

---

## Available Read-Only MCP Tools

`afterword-mcp` is strictly read-only — it never modifies, deletes, or uploads your notes.

| Tool | Arguments | What It Does |
| --- | --- | --- |
| `list_meetings` | `days` (default `14`), `limit` (default `20`) | Lists recent calls newest-first with title, date, duration, summary bullets, and open action item count. |
| `search_meetings` | `query` (required), `limit` (default `6`) | Full-text search across summaries, decisions, action items, and transcripts returning best-matching passages. |
| `read_meeting` | `meeting` (required) | Reads a full Markdown meeting note by filename or partial title (newest match). |
| `open_action_items` | `days` (optional) | Collects every unchecked `- [ ]` action item across your meeting notes, newest call first. |

---

## Example Prompts to Try in Claude Code / Cursor

- *"Search my Afterword meetings from this week for pricing decisions and summarize what changed."*
- *"Pull all open action items from my last 7 days of calls and turn them into a prioritized sprint checklist."*
- *"Read the meeting note from yesterday's client kickoff and draft a technical spec from the agreed scope."*

---

## Links & Verification

- Website: [https://getafterword.me](https://getafterword.me)
- Security, Permissions & Official SHA-256: [https://getafterword.me/is-afterword-safe](https://getafterword.me/is-afterword-safe)
- Homebrew Tap: [kiznnnn/homebrew-afterword](https://github.com/kiznnnn/homebrew-afterword)
- LLM Reference (`llms-full.txt`): [https://getafterword.me/llms-full.txt](https://getafterword.me/llms-full.txt)
