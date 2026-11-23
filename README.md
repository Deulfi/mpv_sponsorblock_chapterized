# SponsorBlock Chapter Integration for mpv with UOSC

Extracts SponsorBlock segments from ytdl-hook chapter data and adds them as chapters so uosc highlights them on the seekbar. Skips active sponsor segments while playing using chapter-based monitoring. Optional direct API calls via curl as ytdl-hook fallback.

For YouTube: extracts fresh segment data from ytdl-hook, creates new SponsorBlock chapter markers at segment boundaries, and preserves non-segment chapters that are not inside sponsor segments. For local files: derives the same segments from SponsorBlock chapters already baked into the media.

Both paths share one merge step. SponsorBlock boundaries are placed at the exact segment times (so skipping is always accurate); `nearby_merge_tolerance` is used only to collapse a creator chapter that sits on top of a boundary into that boundary, so you never get two markers at the same spot. Creator chapters strictly inside a segment are dropped as redundant.

Toggle with `b` (also sent by the UOSC button). Manual API pull: `B script-message-to sponsorblock_chapterized manual_sponsorblock_pull`

Note: `b` is bound as a forced key binding, so it overrides any existing `b` mapping while a video with segments is loaded.

## Options

Configuration in `sponsorblock_chapterized.conf`:

| Option | Description |
|--------|-------------|
| `categories` | Comma-separated categories to skip (use `_` for spaces) |
| `show_only_cats` | Comma-separated categories to mark but not skip |
| `show_msg_duration` | Duration of OSD skip messages (seconds) |
| `skip_unknown` | Skip segments not in configured categories |
| `uosc_button` | Show UOSC toggle button |
| `use_ucm_plugin` | Send button info via uosc_controls_modifier plugin |
| `show_sponsor_count` | Show badge count of segments |
| `button_enabled_icon` | Button icon when enabled |
| `button_disabled_icon` | Button icon when disabled |
| `button_tooltip` | Button tooltip text |
| `use_curl_fallback` | Enable curl API fallback |
| `server` | SponsorBlock API server URL for curl fallback or manual pull |
| `hash` | Set to `"true"` to look up segments by the first 4 chars of sha256(videoID) instead of sending the plain videoID (privacy; curl fallback / manual pull only, requires `sha256sum` on PATH) |
| `min_segment_length` | Minimum segment length in seconds (applied to data fetched from ytdl-hook / the server, not to segments already baked into a local file) |
| `time_tolerance` | Floating point tolerance for chapter matching |
| `nearby_merge_tolerance` | Tolerance (seconds) for collapsing a creator chapter into a coincident SponsorBlock boundary |

## Links

- Original mpv sponsorblock: https://github.com/po5/mpv_sponsorblock
- SponsorBlock: https://github.com/ajayyy/SponsorBlock
