# post-social

Claude Code skill that distributes video content to TikTok, Instagram, and YouTube in one command via Blotato MCP.

Post individual clips, compile multiple clips into montages, schedule posts across platforms - all from a single `/post-social` command.

## How it works

1. **Input Resolution** - Finds videos from recent video-animals output, direct URLs, or local MP4 files
2. **Compilation** (optional) - Merges selected clips into one video using Blotato's Combine Clips template
3. **Multi-Platform Posting** - Posts to TikTok, Instagram, and/or YouTube with platform-specific defaults
4. **Auto-Scheduling** - Spaces out multiple posts across peak hours (max 3/day per platform)

## Prerequisites

- [Blotato](https://my.blotato.com) account with MCP connected to Claude Code
- Target platform accounts (TikTok, Instagram, YouTube) connected in Blotato

## Usage

```
/post-social <video-selection> [to <platforms>] [merge <numbers> to <platform>] [--text "caption"] [--draft]
```

### Examples

```bash
/post-social 1 3 5 to tiktok                              # Post videos 1, 3, 5 individually on TikTok
/post-social 1 3 5 to tiktok, merge 1 3 5 to youtube      # Individual on TikTok + compiled on YouTube
/post-social merge 2 4 6 to youtube --draft                # Compile and post as private on YouTube
/post-social output/2026-03-14 --platforms tiktok           # Post all from a directory
```

### Options

| Option       | Default     | Description                                           |
| ------------ | ----------- | ----------------------------------------------------- |
| video numbers| -           | Space-separated video numbers from prompts.md         |
| to \<platform>| required   | tiktok, instagram, youtube                            |
| merge        | false       | Merge selected clips into one video                   |
| --text       | auto        | Caption (auto-generates with hashtags if omitted)     |
| --transition | crossfade   | For merge: none, fade, crossfade, slide, zoom         |
| --draft      | false       | YouTube: post as private                              |
| --schedule   | immediate   | "next-slot" or ISO 8601 timestamp                     |

## Platform defaults

| Platform  | Settings                                                              |
| --------- | --------------------------------------------------------------------- |
| TikTok    | `isAiGenerated: true`, public, all interactions enabled               |
| Instagram | Posted as Reel                                                        |
| YouTube   | `containsSyntheticMedia: true`, private if --draft, no subscriber notify if draft |

## Auto-scheduling

When posting multiple clips to the same platform:
- Max 3 posts per day per platform
- 3 hours apart within the same day
- Starts from next peak hour (12:00, 15:00, 18:00, or 21:00)
- Shows the full schedule before posting

## Works great with

Pair with [video-animals](https://github.com/alexadark/video-animals) - generate viral AI animal videos, then distribute them with post-social.
