---
name: youtube
description: YouTube with Opus Growth - the connected YouTube channels, channel performance for the last N days (views, watch time, average view duration and percentage, subscribers gained and lost, likes, comments, shares), the most-watched videos and the traffic sources viewers use to find the videos. It reads only and changes nothing on the channel. Use for any question about the user's own YouTube channel or video performance.
---

# YouTube

This connection only reads channel and video performance. It does not upload, edit or delete
videos and changes nothing on the channel.

## Connect and find the channel

- Not connected yet: `connect_youtube` returns a one-time authorization link. It uses its own
  encrypted token and does not touch the Google Ads, Search Console, Business Profile or Analytics
  connections.
- `youtube_channels` lists the channels of the connected YouTube account with title, subscriber
  count, total views and video count.
- The other youtube_* tools take `channel` = a value from `youtube_channels`. Leave it empty when
  there is only one channel.
- When a tool returns `resource_not_authorized`, or the user asks to work on another channel,
  `select_google_resource` (service `youtube`, resource = the channel id from `youtube_channels`)
  switches to that channel or adds it to the authorized ones, depending on the account.
  confirm=false previews; apply with confirm=true only after the user approves.

## Channel performance

- `get_report` with platform `youtube` gives the period report: `account` = the channel (empty =
  the connected/default one), `days` = lookback window.
- `youtube_overview` returns, for the last N days: views, watch time (minutes), average view
  duration (seconds), average view percentage, subscribers gained and lost, likes, comments and
  shares.
- YouTube Analytics data arrives 48-72 hours late, and a report ends on the last processed day
  (https://developers.google.com/youtube/analytics/data_model). The newest days are missing,
  not zero; say so instead of reading them as a drop.
- View counts changed definition (see "Past changes (dated)"): Shorts views count every play,
  and TV co-viewing counts in views and watch time. A jump across those dates is a counting
  change, not growth; compare periods on the same side of them.
- YouTube's Data API has a daily quota (10,000 units, with a separate small bucket for search).
  When a tool reports a YouTube quota error, try again later instead of repeating the call.

## Videos

`youtube_top_videos` returns the most-watched videos for the last N days with title, views, watch
time (minutes) and average view duration (seconds). The first page holds 10 videos by default;
`limit` only sets this response page (0 = as many as safely fit). Every matching video is kept:
when more remain, pass `page_token=next_page_token` to read the rest without another YouTube
request.

## How viewers find the videos

`youtube_traffic_sources` returns views and watch time by traffic source type for the last N days:
YouTube search, suggested videos, external sites, playlists, subscriptions, Shorts and others.

YouTube ad campaigns are managed in Google Ads (Demand Gen, video), not here (`google-ads` skill).

## Past changes (dated)

From https://developers.google.com/youtube/analytics/revision_history:
- 31 March 2025: a Shorts view counts every start or replay; the old definition is reported as
  engaged views (engagedViews).
- 27 August 2026: a view counts as soon as playback starts.
- 16 November 2026: co-viewing on TV screens counts in views and watch time; trends break here.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
