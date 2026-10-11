# VideoDatabase

![VideoDatabase](assets/logo.png)

VideoDatabase is a research library of analyzed Instagram and TikTok videos. This plugin connects Claude, ChatGPT, or Codex to your VideoDatabase account so you can find proven short-form videos by subject, creator, format, or hook, read each video's transcript, hooks, outline, and repeatable Video DNA, and turn real references into hooks, video ideas, scripts, editing briefs, and strategy in your own creator voice.

## What's included

- **VideoDatabase MCP server** (remote): `https://videodatabase.io/mcp`, over Streamable HTTP. You sign in to VideoDatabase with OAuth the first time a tool runs. No API key or password is stored in the plugin.
- **Skills**:
  - `video-database`: how to search well, present results with their links, and when to use each tool.
  - `get-started`: a short first-run walkthrough.

The plugin runs no local code, hooks, or scripts. Every action is a call to the VideoDatabase MCP server above.

## Tools

| Tool | What it does | Changes data? |
| --- | --- | --- |
| `search_videos` | Search analyzed videos by subject, hook, format, concept, or topic | No |
| `list_creator_videos` | List one creator's analyzed videos | No |
| `resolve_video` | Turn a URL, ID, or description into a VideoDatabase video | No |
| `get_video` | Transcript, hooks, outline, and classification for a video | No |
| `get_video_dna` | Repeatable hook, content type, and format DNA | No |
| `generate_editing_brief` | Reusable Editing Brief for a video | No (generates text) |
| `submit_video_for_analysis` | Queue a missing Instagram or TikTok URL for analysis | Adds the video to the catalog |
| `check_video_analysis` | Check a queued analysis | No |
| `generate_hooks`, `generate_video_ideas`, `write_script` | Creator content inspired by a reference video | No (generates text) |
| `ask_strategy_bot` | Strategy answers grounded in VideoDatabase | No (generates text) |
| `list_swipefiles`, `list_saved_videos`, `list_follows` | Read your library | No |
| `create_swipefile`, `save_video_to_swipefile`, `save_search_to_swipefile`, `follow_entity` | Add to your library | Adds items; never deletes |

Some tools need a VideoDatabase Pro or Strategist plan. A tool that isn't on your plan says so and the rest keep working.

## Data and privacy

When a tool runs, the MCP server receives only that tool's inputs (for example a search query or a video URL) and your account identity. It never reads your chat history, memory, or files. VideoDatabase logs the tool name, timing, result status, and client name for reliability and abuse prevention. Generation tools send your inputs and the relevant video analysis to VideoDatabase's AI model provider. Details: [Privacy Policy](https://videodatabase.io/privacy#ai-integrations).

## Example prompts

- "Find five proven videos about dentists and tell me why each one works."
- "Break down the Video DNA of this TikTok: <link>"
- "Write three hooks for my channel inspired by the best personal finance video you can find."
- "Save the best skincare myth video to a new swipefile called Skincare Hooks."

## Support

- Setup guide: <https://videodatabase.io/mcp/install>
- Support: <https://videodatabase.io/mcp/install#support> or hello@videodatabase.io
- Terms: <https://videodatabase.io/terms>
