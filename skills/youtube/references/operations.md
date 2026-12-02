# YouTube: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `youtube_channels` | youtube_read | Wants their connected YouTube channels with subscribers and views. |
| `youtube_overview` | youtube_read | Wants YouTube channel views, watch time and subscriber changes over a period. |
| `youtube_top_videos` | youtube_read | Wants the most-watched videos of a YouTube channel. |
| `youtube_traffic_sources` | youtube_read | Asks how viewers find their YouTube videos. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_youtube` | google_ads_create | Wants to connect a YouTube channel for its view and audience reports. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `select_google_resource` | google_ads_edit | Wants to switch which Business Profile location, Search Console property, Google Analytics property, YouTube channel or Tag Manager container Opus Growth works on. |
