# Exasol demo videos

Silent looping videos for a booth screen. The files are attached to GitHub releases, not committed to git:
GitHub refuses files over 100 MB in a normal push, and keeping the videos in releases means the repo stays
small to clone.

## Easiest: the ready-to-run kit (laptop connected to the booth TV)

Download **[Exasol-Booth-Loop-Kit.zip](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Booth-Loop-Kit.zip)**
(213 MB), unzip it, and double-click **Booth loop v1.html** (all three videos) or **Booth loop v2.html**
(intro + Lakehouse Turbo). The video starts by itself and repeats forever, with no play button. Click once or press
**F** for full screen. Works offline on Mac and Windows in any browser; the zip includes a README.txt with the
steps, including how to keep the laptop awake.

## For the booth TV: one file, play on repeat

Pick one file, copy it to a USB stick (or the TV's media player), and set the player to **repeat / loop one file**.
Both are 1080p, 60 fps, H.264 MP4 with no audio, so they play on practically any TV.

| Loop | What plays, in order | Length | Size | Download |
|---|---|---|---|---|
| **Version 1: all three** | Exasol introduction → Lakehouse Turbo story → Kafka to SQL | 4:21 | 30 MB | [Exasol-Booth-Loop-v1-All3-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Booth-Loop-v1-All3-1080p.mp4) |
| **Version 2: intro + Lakehouse Turbo** | Exasol introduction → Lakehouse Turbo story | 2:42 | 183 MB | [Exasol-Booth-Loop-v2-Intro-LakehouseTurbo-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Booth-Loop-v2-Intro-LakehouseTurbo-1080p.mp4) |

Both are in the [`v2` release](https://github.com/yuvi-ex/Demo-videos/releases/tag/v2). Download them from the
command line with:

```sh
gh release download v2 --repo yuvi-ex/Demo-videos
```

**Playing from a laptop instead of the TV:** open the file in QuickTime Player and choose **View → Loop**, or in
VLC turn on **Repeat one**. Turn off sleep and the screen saver for the day (on a Mac, run `caffeinate -di` in
Terminal and leave it open).

Version 1 was re-encoded to 1080p, 60 fps so the three parts match (the Kafka video is 4K on its own).
Version 2 joins its two parts without re-encoding, so it is identical in quality to the originals.

## Starter Kit and Agentic Database loops (v3 release)

Three short loops for the Exasol Personal Starter Kit and the Agentic Database story. Each one is a single file
that plays on repeat: 1920×1080, 30 fps, H.264 MP4 with no audio.

| Loop | What it shows | Length | Size | Download |
|---|---|---|---|---|
| **Starter Kit deck** | The value story: one install gets you the database, federation, MCP for AI and live dashboards, with the architecture and a dashboard | 0:46 | 4.3 MB | [Exasol-Starter-Kit-Deck-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v3/Exasol-Starter-Kit-Deck-Loop-1080p.mp4) |
| **Starter Kit demo** | The kit in action, chapter by chapter: database, federation to Databricks and Snowflake, add-ons, an AI question answered over MCP with the SQL shown, dashboards | 1:13 | 13 MB | [Exasol-Starter-Kit-Demo-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v3/Exasol-Starter-Kit-Demo-Loop-1080p.mp4) |
| **Agentic Database** | Exasol as the agentic database: the gap it closes, MCP for AI agents, federated sources and deployment, as flow diagrams | 0:41 | 3.1 MB | [Exasol-Agentic-Database-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v3/Exasol-Agentic-Database-Loop-1080p.mp4) |

Download all three from the command line:

```sh
gh release download v3 --repo yuvi-ex/Demo-videos
```

## The separate videos (v1 release)

| Video | Resolution | Length | Size | Download |
|---|---|---|---|---|
| Exasol introduction | 1920×1080 | 1:12 | 91 MB | [Exasol-Introduction-Loop-v1.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Introduction-Loop-v1.mp4) |
| Lakehouse Turbo story | 1920×1080 | 1:30 | 91 MB | [Lakehouse-Turbo-Story-Loop-v1.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Lakehouse-Turbo-Story-Loop-v1.mp4) |
| Kafka to SQL | 3840×2160 (4K) | 1:38 | 32 MB | [Exasol-Kafka-to-SQL-Story-Loop-4K.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Kafka-to-SQL-Story-Loop-4K.mp4) |

All three are H.264 MP4 with no audio track, made to loop.

Download all three from the command line:

```sh
gh release download v1 --repo yuvi-ex/Demo-videos
```
