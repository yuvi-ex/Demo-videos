# Exasol demo videos

Silent looping videos for a booth screen. The files are attached to GitHub releases, not committed to git:
GitHub refuses files over 100 MB in a normal push, and keeping the videos in releases means the repo stays
small to clone.

## Starter Kit and Agentic Database loops (v2 release)

Three short loops for the Exasol Personal Starter Kit and the Agentic Database story. Each one is a single file
that plays on repeat: 1920×1080, 30 fps, H.264 MP4 with no audio.

| Loop | What it shows | Length | Size | Download |
|---|---|---|---|---|
| **Starter Kit deck** | The value story: one install gets you the database, federation, MCP for AI and live dashboards, with the architecture and a dashboard | 0:46 | 4.3 MB | [Exasol-Starter-Kit-Deck-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Deck-Loop-1080p.mp4) |
| **Starter Kit demo** | The kit in action, chapter by chapter: database, federation to Databricks and Snowflake, add-ons, an AI question answered over MCP with the SQL shown, dashboards | 1:13 | 13 MB | [Exasol-Starter-Kit-Demo-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Starter-Kit-Demo-Loop-1080p.mp4) |
| **Agentic Database** | Exasol as the agentic database: the gap it closes, MCP for AI agents, federated sources and deployment, as flow diagrams | 0:41 | 3.1 MB | [Exasol-Agentic-Database-Loop-1080p.mp4](https://github.com/yuvi-ex/Demo-videos/releases/download/v2/Exasol-Agentic-Database-Loop-1080p.mp4) |

Download all three from the command line:

```sh
gh release download v2 --repo yuvi-ex/Demo-videos
```

## Use case demos

Interactive demos you can open in the browser.

| Demo | What it shows | Open |
|---|---|---|
| **Hospital group: one patient across four systems (federation)** | Exasol queries a legacy Postgres, a MongoDB EHR, S3 imaging and an Iceberg lakehouse in place, to give one view of each patient and earlier ICU warnings | [Open the demo](https://claude.ai/artifact/M9tFcBSZTjed54e2ERFZpe?sk=548bdaG6SNxA1jr0qcKI_g#demo) |
| **Loan origination: from uploaded documents to a scored decision** | A loan officer uploads an application, the documents are read and checked automatically, Exasol scores it with an in-database ML model, flags fraud rings and walks the reviewer through the decision | [Open the demo](https://claude.ai/artifact/GZh4SaikJfu6WCzuatkLoM?sk=l4qv9ux7S-WErbJuW7t66g#application) |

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
