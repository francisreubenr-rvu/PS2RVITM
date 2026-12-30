<p align="center">
  <img src="docs/images/banner.webp" alt="GrowIt, AI marketing studio. Say it once, get the campaign. A small business owner talks. GrowIt writes the emails, posts and posters, and changes nothing without a yes." width="100%">
</p>

# GrowIt

A café owner knows exactly what she wants to say: a weekend offer, in her own voice, in the languages her customers speak. But she's behind the counter, with no designer and no time to write a brief.

With GrowIt she just talks. An assistant called Agnez asks what's missing, checks the facts back with her and drafts a whole campaign. When she changes her mind, she says so, and only the pieces that need to change do.

We built it for the Agnes AI India Hackathon, problem HR26-AI-02. [Read the challenge](docs/challenge.md)

## What it does

| | |
|---|---|
| **Listens** | A live voice conversation, or typing when there's no microphone |
| **Gets the facts right** | Every price, date and day must come from the owner's own words, and she approves them first |
| **Makes the campaign** | Email, Instagram posts and stories, WhatsApp messages, blog, poster and Google post |
| **Speaks locally** | English, Hindi and Kannada, with a check that the meaning survived |
| **Changes by voice** | Shows what will change, then waits for a yes |
| **Watches the budget** | Works out what fits in the time and money available |

## How it works

```mermaid
flowchart LR
  A["Owner talks"] --> B["Agnez asks for<br/>what's missing"]
  B --> C["Owner approves<br/>the facts"]
  C --> D["Plan"]
  D --> E["Emails, posts<br/>and posters"]
  E --> F["Owner asks<br/>for a change"]
  F --> G["GrowIt shows<br/>what will change"]
  G -->|yes| E
```

Agnez can move around the app and use its buttons, but only the ones on screen. Anything that sends, spends or deletes needs a fresh yes. [How that's enforced](docs/how-it-works.md)

## Run it

You need Python 3.11 or newer and [Node.js](https://nodejs.org).

1. Get the code:

   ```bash
   git clone https://github.com/francisreubenr-rvu/PS2RVITM.git
   cd PS2RVITM
   python3 -m venv .venv
   .venv/bin/python -m pip install -r apps/api/requirements.txt
   npm --prefix Frontend install
   cp .env.example .env
   ```

2. Add your keys to `.env`:

   | For | Key |
   |---|---|
   | Voice, from ElevenLabs | `AGNEZ_ELEVENLABS_API_KEY`, `AGNEZ_AGENT_ID` |
   | Planning and writing, from OpenRouter | `OPENROUTER_API_KEY` |
   | Images and video, from Agnes | `AGNES_API_KEY` |

3. Start the server:

   ```bash
   .venv/bin/python -m uvicorn app.main:app --app-dir apps/api --host 127.0.0.1 --port 8031
   ```

4. In a second terminal, start the app:

   ```bash
   cd Frontend
   VITE_API_URL=http://127.0.0.1:8031 npm run dev -- --host 127.0.0.1 --port 3050
   ```

Then open <http://127.0.0.1:3050>.

To run the server's tests, which never touch your real data:

```bash
DATABASE_PATH="$(mktemp -d)/test.db" ASSETS_DIR="$(mktemp -d)" SCHEDULER=off \
  .venv/bin/python -m pytest -q -c apps/api/pytest.ini apps/api/tests
```

## What isn't finished

- It isn't hosted anywhere yet. The [deployment plan](docs/deployment-plan.md) lists what that needs.
- Posting to Instagram and YouTube needs their approval first.
- Kannada copy still needs a native speaker to read it.
- The desktop and phone versions are set up but untested.

## Files

```text
Frontend/     the app: React and Vite
apps/api/     the server: FastAPI and SQLite, with its tests
clients/      desktop and phone versions
packages/     the shared shape of an offer's facts
dataset/      made-up café data for testing
docs/         design, security, plans and build notes
reference/    the hackathon's source material
scripts/      setup for the voice assistant
```

Start with the [docs index](docs/README.md).

## Team

[Kabir](https://github.com/signingoff-dubey), [Rohith A D](https://github.com/Rohithadzero) and [Francis Reuben R](https://github.com/francisreubenr-rvu).

It joins two builds from the same weekend: the app from [Rohith's repository](https://github.com/Rohithadzero/PS2-RVITM) and the server from this one. [What came from where](docs/merge.md)
