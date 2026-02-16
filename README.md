# 🔥 Event Scout

**An OpenClaw skill for discovering hidden events around major cultural moments.**

Most AI assistants give you the same "Top 10 Events" list everyone already knows about. Event Scout digs deeper — finding the pop-ups, brand activations, community events, and invite-only experiences that orbit around major events but never make it to mainstream lists.

## What It Does

When a major event is coming to town (NBA All-Star Weekend, Super Bowl, SXSW, Art Basel, Comic-Con, F1, etc.), Event Scout:

1. **Searches like a local** — X/Twitter, Luma, Eventbrite, brand pages, Reddit, and community sources
2. **Finds the hidden gems** — Events with <200 attendees, fresh Luma pages, brand pop-ups only announced on social media
3. **Verifies everything** — Visits actual event pages to confirm pricing, dates, and legitimacy
4. **Ranks by discovery value** — 🔥 Hidden gems first, mainstream picks last
5. **Registers you** — Auto-RSVPs for free waitlists, asks before anything with commitments

## Supported Event Types

| Category | Examples |
|----------|----------|
| 🏀 Sports | NBA All-Star, Super Bowl, F1 Grand Prix, World Cup, March Madness |
| 🎵 Music | Coachella, SXSW, Rolling Loud, Governors Ball, Art Basel parties |
| 🎮 Culture | Comic-Con, VidCon, CES, E3/Summer Game Fest, TwitchCon |
| 🎨 Art/Fashion | Art Basel, Fashion Week, Design Week |

## Installation

```bash
# Install to your OpenClaw workspace
openclaw skill install event-scout
```

Or manually copy the `event-scout/` folder into your OpenClaw skills directory.

## Usage

Just talk naturally:

- *"What's happening around All-Star Weekend in LA?"*
- *"Find me free events during SXSW in Austin"*
- *"Any brand pop-ups for Art Basel Miami?"*
- *"What lowkey stuff is going on for the Super Bowl this year?"*

The skill activates automatically when it detects a major event context.

## Output Format

Events are ranked in tiers:

- 🔥 **Must-hit** — Verified, free, easy to attend, hidden gem
- ✅ **Strong option** — Good event, might need registration or waitlist
- 👀 **On the radar** — Mainstream or less certain, but worth knowing

Each event includes: location, date/time, cost, registration status, and a one-line "why this one" recommendation.

## Skill Structure

```
event-scout/
├── SKILL.md                     # Core skill logic and workflow
└── references/
    ├── platforms.md             # Platform-specific guides (Luma, Eventbrite, etc.)
    └── search-strategy.md       # Search query formulas by event type
```

## Philosophy

> **If it's the first Google result, it's not a discovery.**

Event Scout prioritizes what the algorithms haven't surfaced yet. The Puma x Fast & Furious pop-up that only got mentioned in 3 tweets. The Luma event with 47 RSVPs that turns out to be the best night of the weekend. That's what this skill finds.

## Contributing

Found a new search strategy that works? Know a platform we should add? PRs welcome.

## License

MIT
