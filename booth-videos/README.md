# Booth videos

Silent looping videos for a booth screen or TV. Click a preview or a **Download** link to save the MP4. No GitHub
account is needed. All of them are H.264 MP4 with no audio, made to play on repeat.

| Preview | Video | What it shows | Length | Size |
|---|---|---|---|---|
| [![Starter Kit deck](previews/Exasol-Starter-Kit-Deck-Loop-1080p.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Deck-Loop-1080p.mp4) | **Starter Kit deck**<br>1920×1080<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Deck-Loop-1080p.mp4) | The value story: one install gets you the database, federation, MCP for AI and live dashboards, with the architecture and a dashboard | 0:46 | 4.3 MB |
| [![Starter Kit demo](previews/Exasol-Starter-Kit-Demo-Loop-1080p.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Demo-Loop-1080p.mp4) | **Starter Kit demo**<br>1920×1080<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Demo-Loop-1080p.mp4) | The kit in action, chapter by chapter: database, federation to Databricks and Snowflake, add-ons, an AI question answered over MCP with the SQL shown, dashboards | 1:13 | 13 MB |
| [![Agentic Database](previews/Exasol-Agentic-Database-Loop-1080p.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Agentic-Database-Loop-1080p.mp4) | **Agentic Database**<br>1920×1080<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Agentic-Database-Loop-1080p.mp4) | Exasol as the agentic database: the gap it closes, MCP for AI agents, federated sources and deployment, as flow diagrams | 0:41 | 3.1 MB |
| [![Exasol introduction](previews/Exasol-Introduction-Loop-v1.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Introduction-Loop-v1.mp4) | **Exasol introduction**<br>1920×1080<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Introduction-Loop-v1.mp4) | Exasol, the sovereign agentic database, built for high-concurrency AI and analytics workloads | 1:12 | 91 MB |
| [![Lakehouse Turbo](previews/Lakehouse-Turbo-Story-Loop-v1.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Lakehouse-Turbo-Story-Loop-v1.mp4) | **Lakehouse Turbo story**<br>1920×1080<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Lakehouse-Turbo-Story-Loop-v1.mp4) | More from your Databricks investment: a dedicated query engine for busy lakehouses | 1:30 | 91 MB |
| [![Kafka to SQL](previews/Exasol-Kafka-to-SQL-Story-Loop-4K.jpg)](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Kafka-to-SQL-Story-Loop-4K.mp4) | **Kafka to SQL**<br>3840×2160 (4K)<br>[Download](https://github.com/yuvi-ex/Demo-videos/releases/download/v1/Exasol-Kafka-to-SQL-Story-Loop-4K.mp4) | Real-time fraud: every payment checked against its own history in seconds (PostgreSQL → Kafka → Exasol) | 1:38 | 32 MB |

## Playing on a loop

- **Booth TV:** copy the file to a USB stick (or the TV's media player) and set the player to **repeat / loop one file**.
- **Laptop:** open the file in QuickTime Player and choose **View → Loop**, or in VLC turn on **Repeat one**. Turn off
  sleep and the screen saver for the day (on a Mac, run `caffeinate -di` in Terminal and leave it open).

## Download them all from the command line

```sh
gh release download v1 --repo yuvi-ex/Demo-videos   # Exasol introduction, Lakehouse Turbo, Kafka to SQL
gh release download v2 --repo yuvi-ex/Demo-videos   # Starter Kit deck, Starter Kit demo, Agentic Database
```

The files are attached to the repo's [releases](https://github.com/yuvi-ex/Demo-videos/releases), not committed to
git, so the repo stays small to clone.
