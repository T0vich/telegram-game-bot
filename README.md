<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&text=Telegram%20Game%20Platform&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=A%20platform%20core%20built%20to%20carry%20game%20modules&descAlignY=60&descSize=17&animation=fadeIn" alt="header"/>

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,docker&theme=dark" alt="stack"/>

<br/>

<img src="https://img.shields.io/badge/aiogram_3-0D1117?style=for-the-badge&logo=telegram&logoColor=22D3EE" alt="aiogram"/>
<img src="https://img.shields.io/badge/SQLAlchemy_2.0-0D1117?style=for-the-badge&logo=python&logoColor=8B5CF6" alt="sqlalchemy"/>
<img src="https://img.shields.io/badge/Dramatiq-0D1117?style=for-the-badge&logo=python&logoColor=EC4899" alt="dramatiq"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&height=3&section=header" alt="divider"/>

## ⟡ &nbsp;Overview

A multi-chat Telegram game bot — but the interesting part is that it is deliberately
**a platform, not a game**. The core was designed so that game modules (question of the
day, duels, titles, achievements, fortune, seasons) can be added later **without rewriting
the architecture**, which is the usual fate of bots that start as a single fun feature.

The bot serves many chats at once, each with its own state, permissions and settings.

## ⟡ &nbsp;What the core provides

- **`◈` Multi-chat isolation** — every chat gets its own game state, configuration and leaderboard.
- **`◈` A module contract** — game modules plug into a defined lifecycle instead of patching the dispatcher.
- **`◈` Permission system** — roles and per-chat admin rights, so chat owners configure their own instance.
- **`◈` Event scheduling** — recurring and one-off in-game events driven by a background worker, not by the request path.
- **`◈` Migrations from day one** — schema evolves through Alembic, so live chats survive feature additions.

## ⟡ &nbsp;Architecture

Runs as a small set of cooperating services under Docker Compose:

| Service | Role |
|:--|:--|
| `bot` | aiogram 3 dispatcher — handlers, FSM, inline keyboards |
| `api` | FastAPI + uvicorn — HTTP surface alongside the bot |
| `worker` | Dramatiq + APScheduler — scheduled events and background jobs, isolated from the bot loop |
| `postgres` | PostgreSQL 16 — primary store, accessed async via SQLAlchemy 2.0 + asyncpg |
| `redis` | FSM storage, Dramatiq broker, cache |
| `migrate` | one-shot `alembic upgrade head`, then exits |

Keeping the worker separate from the bot process is the key decision: scheduled seasons and
event ticks can never block message handling.

## ⟡ &nbsp;Stack

`Python 3.12` · `aiogram 3.x` · `FastAPI` · `uvicorn` · `PostgreSQL 16` ·
`SQLAlchemy 2.0 (async, asyncpg)` · `Alembic` · `Redis 7` · `Dramatiq` · `APScheduler` · `Docker Compose`

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&height=3&section=header" alt="divider"/>

<div align="center">

> **`🔒` Source code is private.**
> This repository is a showcase card — it describes the project, not its implementation.
> Happy to give a full code walkthrough on request.

<a href="mailto:tovichxbox@gmail.com">
  <img src="https://img.shields.io/badge/Contact-0D1117?style=for-the-badge&logo=gmail&logoColor=EC4899" alt="contact"/>
</a>
<a href="https://github.com/T0vich">
  <img src="https://img.shields.io/badge/More_work-0D1117?style=for-the-badge&logo=github&logoColor=8B5CF6" alt="more work"/>
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&section=footer&reversal=true" alt="footer"/>
