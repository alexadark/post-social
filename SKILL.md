---
name: post-social
description: Post videos/images to TikTok, Instagram, YouTube via Blotato MCP. Individual or compiled clips. Works with video-animals output or any public URLs.
---

<objective>
Distribute video content to multiple social platforms in one command via Blotato MCP.
</objective>

<prerequisites>
- Blotato MCP connected — verify with `blotato_list_accounts`
- Target platform accounts connected in Blotato
</prerequisites>

<trigger>

```
/post-social <video-selection> [to <platforms>] [merge <numbers> to <platform>] [--text "caption"] [--draft]
```

**Examples:**
- `/post-social 1 3 5 to tiktok` — post videos 1, 3, 5 individually on TikTok
- `/post-social 1 3 5 to tiktok, merge 1 3 5 to youtube` — individual on TikTok + compiled on YouTube
- `/post-social merge 2 4 6 to youtube --draft` — compile and post as private on YouTube
- `/post-social output/2026-03-14 --platforms tiktok --text "What is THAT 😱"`
- `post these on tiktok` (uses URLs from recent conversation context)

| Argument       | Default   | Description                                          |
| -------------- | --------- | ---------------------------------------------------- |
| video numbers  | —         | Space-separated video numbers from prompts.md        |
| to \<platform> | required  | tiktok, instagram, youtube                           |
| merge          | false     | Merge selected clips into one video (Blotato Combine)|
| --text         | auto      | Caption (auto-generates with hashtags if omitted)    |
| --transition   | crossfade | For merge: none, fade, crossfade, slide, zoom        |
| --draft        | false     | YouTube: post as private                             |
| --schedule     | immediate | "next-slot" or ISO 8601 timestamp                    |

**Video number resolution:**
- Numbers refer to video order in `prompts.md` or `frame-scan.json`
- The skill finds the corresponding MP4 in the most recent output directory
- If local files have no valid tmpfiles URL, they are uploaded just-in-time

</trigger>

<workflow>

### Phase 1 — Resolve Input

1. **Video numbers** (e.g. `1 3 5`): find the most recent `output/` directory in the video-animals skill (`/Users/webstantly/DEV/claude-code-private/skills/generators/video-animals/output/`). Map numbers to MP4 files using `frame-scan.json` video order. Prefer trimmed versions (`trimmed-*.mp4`) when available.
2. **Directory**: read `curation.json` (ranked) or `urls.json` for public URLs
3. **Direct URLs**: use as-is
4. **Local MP4s without URLs**: upload to tmpfiles.org just-in-time:
   ```bash
   url=$(curl -s -F "file=@<path>" https://tmpfiles.org/api/v1/upload | jq -r '.data.url' | sed 's|tmpfiles.org/|tmpfiles.org/dl/|')
   ```
   Upload all selected videos in parallel for speed. Update `urls.json` with fresh URLs.
5. **No input**: use URLs from recent conversation context

### Phase 2 — Compile (if --compile)

Use `blotato_create_visual` with Combine Clips template `c306ae43-1dcc-4f45-ac2b-88e75430ffd8`.
Pass video URLs as `videoClips`, set `aspectRatio: "9:16"`, configure transition and music.
Poll `blotato_get_visual_status` every 15s until "done". Use returned `mediaUrl`.

### Phase 3 — Post

Call `blotato_list_accounts`, then `blotato_create_post` per platform.

**Platform defaults:**
- **TikTok**: `isAiGenerated: true`, `privacyLevel: "PUBLIC_TO_EVERYONE"`, all duet/stitch/comments enabled
- **Instagram**: `mediaType: "reel"`
- **YouTube**: `containsSyntheticMedia: true`, `privacyStatus: "private"` if --draft, `shouldNotifySubscribers: false` if draft

Post individually for TikTok/Instagram (one clip = one post).
Post compiled video for YouTube (or individual if no --compile).

**Auto-scheduling for multiple clips** (TikTok/Instagram):
When posting more than 1 clip to the same platform, space them out automatically:
- Max 3 posts per day per platform
- Space posts 3 hours apart within the same day
- Start from next peak hour (12:00, 15:00, 18:00, or 21:00 local time)
- Calculate ISO 8601 timestamps and use `scheduledTime` for each post
- Display the full posting schedule to the user before posting
- Example: 5 clips on TikTok → today 18:00, 21:00 + tomorrow 12:00, 15:00, 18:00

### Phase 4 — Report

Display results table: platform, status, video name, public URL.
Poll `blotato_get_post_status` for any in-progress posts.

</workflow>

<error_handling>

| Error                         | Action                                        |
| ----------------------------- | --------------------------------------------- |
| Platform account missing      | Skip, warn, continue with others              |
| Video URL not accessible      | Upload to tmpfiles.org, retry                 |
| Post fails for one platform   | Log error, continue with others               |
| No Blotato accounts           | Stop. Direct to my.blotato.com                |

</error_handling>
