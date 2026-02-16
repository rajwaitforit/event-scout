---
name: event-scout
description: >
  Discover hidden, under-the-radar events surrounding major cultural moments
  (NBA All-Star Weekend, Super Bowl, SXSW, Art Basel, Comic-Con, F1 races,
  music festivals, fashion weeks, etc.). Specializes in finding free or low-cost
  pop-ups, brand activations, community events, and invite-only experiences that
  orbit around a major event — the stuff that doesn't show up on mainstream lists.
  Use when a user mentions a major event coming to their city, asks about
  activations or pop-ups around a big event, wants to find the "hidden" or
  "lowkey" events during a major weekend, or says things like "what's happening
  around [major event]", "find me free stuff during [event]", or "what brands
  are doing pop-ups for [event]."
---

# Event Scout

Find the events nobody's talking about yet — the ones orbiting major cultural moments.

## When This Skill Applies

This skill is for **major event weekends** — moments when a city becomes a temporary hub
and dozens of brands, creators, and communities spin up satellite events:

- Sports: NBA All-Star, Super Bowl, World Cup, F1 Grand Prix, March Madness
- Music: Coachella, Rolling Loud, SXSW, Governors Ball, Art Basel parties
- Culture: Comic-Con, VidCon, Fashion Week, CES, E3/Summer Game Fest
- Local: City-specific festivals, pride weeks, cultural heritage events

NOT for: "Find me something to do this weekend" on a normal weekend.

## Core Philosophy

**Search like a local, not a tourist.** The mainstream "Top 10 Events" lists are useless —
everyone already knows about those. The value is in uncovering what real people on the
ground are discovering and sharing through social channels, niche communities, and
word-of-mouth.

**Lead with hidden gems.** Always present undiscovered events first. Save well-known
events for the end as "you probably already know about these."

## Workflow

### Phase 1: Understand the Request

Extract from the user (ask at most ONE clarifying question, default the rest):

| Field | Required | Default |
|-------|----------|---------|
| Major event | Yes | — |
| City / area | Yes | — |
| Date range | Yes | Infer from major event dates |
| Budget | No | Free only |
| Radius | No | 20 miles from event epicenter |
| Vibe / interests | No | Anything cool |

### Phase 2: Discovery

Search in this order — each channel finds different things:

**1. X/Twitter (hidden gems, real-time buzz)**
Use the x-research skill if available. Search queries:

- `"[major event] [city] free"`
- `"[major event] pop-up [city]"`
- `"[brand] activation [city] [month]"` for brands in the event's space
- `"[major event] [city]"` and scan replies — locals drop other events in replies
- Check what brands in the relevant industry are posting (shoe brands for NBA, tech brands for CES, etc.)

**2. Luma (curated community events)**
Search lu.ma for the major event name + city. Sort by newest. These are where
the fire lowkey events live — creator meetups, brand launches, invite-list experiences.
Events with <200 attendees are usually more intimate and higher quality.

**3. Eventbrite (volume search)**
Search with location + date + free filter. Sort by newest posted, NOT most popular.
Fresh listings = undiscovered gems.

**4. Web search (brand activations & press)**
- `"[brand] pop-up [city] [month] [year]"`
- Local blogs and "things to do" sites — scroll PAST the sponsored mainstream stuff
- Brand press releases and social media announcements

**5. Community sources (bonus layer)**
- Reddit `r/[city]` megathreads for the event weekend
- Local Instagram aggregator accounts
- Facebook events (still relevant for community stuff)

### Phase 3: Verify Each Event

Never recommend an event without visiting the actual event page. Listings lie.

Checklist:
1. **Price** — Visit actual page. Look for fine print ("free entry, $20 drink minimum")
2. **Organizer** — Known brand or verified creator? Random account = flag it
3. **Social proof** — Anyone on X talking about it? Zero mentions = flag as unverified
4. **Location** — Real address? Reasonable area? Warehouse address with no brand = sketch
5. **Dates** — Verify year matches. Old events get re-indexed constantly

### Phase 4: Score & Rank

Rate each event on:
- **Hidden gem factor** — Not widely known > mainstream
- **Confidence** — Verified details > sketchy or unconfirmed
- **Ease of attendance** — Walk-in > free registration > waitlist > application
- **Distance** from user
- **Social buzz** — Real people excited about it
- **Time conflicts** with other events user is attending

Present in tiers:
- 🔥 **Must-hit** — Verified, free, easy, hidden gem
- ✅ **Strong option** — Good event, might need registration or waitlist
- 👀 **On the radar** — Mainstream or less certain, but worth knowing

### Phase 5: Registration

**Auto-register (no ask needed):** Free waitlists, free no-commitment RSVPs
**Ask first:** Anything requiring waivers, time commitments, or unusual personal info
**Never auto-register:** Paid events, even cheap ones

See `references/platforms.md` for platform-specific registration flows.

### Phase 6: Report

Format for each event:

```
[tier emoji] [EVENT NAME]
📍 [Address] — [Distance] from you
📅 [Date] [Time]
💰 [Free walk-in / Free registered / Waitlisted / $X]
📋 Status: [Confirmed ✅ / Waitlisted ⏳ / Walk-in 🚶 / Not registered]
⚠️ Notes: [Waiver needed / Bring ID / Sold out / etc.]
💡 Why: [1-line reason this one's worth it]
```

Group by day if multi-day event weekend. Lead with 🔥 picks.

## Important Rules

- **Max 1 clarifying question.** Default aggressively on missing info.
- **Hidden gems first.** Always lead with what they haven't heard of.
- **Verify before recommending.** Visit actual event pages, don't trust listings.
- **Respect "free only."** If user says free, don't sneak in paid events.
- **Flag uncertainty.** If details are unverified, say so. Don't present guesses as facts.
- **No mainstream event lists.** If it's the first Google result, it's not a discovery.
