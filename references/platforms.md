# Event Platform Reference

## Luma (lu.ma)

**Best for:** Curated creator events, brand launches, intimate community gatherings.

**Search:** `https://lu.ma/search?q=[query]` or browse by city.

**Registration flow:**
1. Click "Register" or "Join Waitlist"
2. Enter: Name, Email (sometimes phone)
3. Waitlist events send confirmation IF a spot opens
4. Some events require approval from the host

**Quirks:**
- Waitlist ≠ confirmed. Always flag this to the user.
- Some events show "Request to Join" — host manually approves.
- Free Luma events with <50 RSVPs are often the best finds.
- Check if host has done previous events (credibility signal).

**Failure modes:**
- Search can return 0 results even when events exist (search is basic). Try multiple query variations.
- Pages sometimes load slowly or require JavaScript — use `browser` if `web_fetch` returns empty content.

## Eventbrite

**Best for:** Volume search, well-organized events with clear details.

**Search:** `https://www.eventbrite.com/d/[city]/[query]/?price=free`

**Registration flow:**
1. Click "Register" or "Get Tickets" (confusing — free events still say "tickets")
2. Select quantity (usually 1-2)
3. Enter: Name, Email, sometimes Phone
4. May require Eventbrite account creation

**Quirks:**
- "Get Tickets" for free events is misleading but normal.
- Filter by "Free" in left sidebar.
- Sort by "Date" not "Relevance" to find new listings.
- Some organizers require you to answer custom questions.
- Check refund policy wording — if it mentions refunds, it's probably not actually free.

**Failure modes:**
- Free filter sometimes doesn't work via URL params. Verify price on the actual event page.
- Location search can be over-broad — events 50+ miles away may show up. Check addresses.

## Partiful

**Best for:** Social events, especially 20s-30s crowd. Growing platform.

**Registration flow:**
1. Usually shared via direct link
2. RSVP with name and optional +1
3. Very casual — more like a party invite than formal registration

**Quirks:**
- Rarely shows up in web search — usually shared through social/DMs.
- No public search. Events found through social media links.
- Good signal: if someone on X shares a Partiful link, it's usually legit.

**Failure modes:**
- Links may require login to view details. Note this for the user.

## Posh

**Best for:** Nightlife, concerts, club events. Strong in NYC, LA, Miami.

**Search:** Browse `https://posh.vip/` by city.

**Registration flow:**
1. Find event via city browse or direct link
2. Select ticket tier (free events usually have a "Free RSVP" option)
3. Enter: Name, Email, Phone
4. Confirmation via email/text

**Quirks:**
- Heavily nightlife-focused. Good for Art Basel, NBA All-Star afterparties.
- "Free before 11pm" type deals are common — read the fine print.
- Some events are invite-only with a request flow.

## Fever (feverup.com)

**Best for:** Curated "experiences" — immersive events, pop-ups, unique activities.

**Quirks:**
- Most events are paid, but they occasionally list free brand activations.
- Good for discovering upscale pop-ups and immersive experiences.
- Has a strong editorial team that curates events — if it's on Fever, it's usually legit.
- Not great for hidden gems — their whole model is mainstream curation.

## Direct Brand Sites

**Best for:** Corporate activations, brand pop-ups, sponsored experiences.

**No standard flow.** Each brand does it differently:
- Nike/Puma/adidas: Usually dedicated landing pages, sometimes SNKRS app
- Tech brands: Often use Splash, Bevy, or custom forms
- Food/drink: Sometimes just "show up" with social media post as entry

**Quirks:**
- Brand pop-ups often don't require registration — walk-in only.
- If registration exists, it's usually just email capture (they want your data).
- Check the brand's social media for announcements — often not on their main website.
- "RSVP doesn't guarantee entry" is common for hype brands. First come first served.

**Failure modes:**
- Landing pages may not be live until days before the event.
- Some use platforms like Splash or Bevy that require JavaScript — use `browser`.

## Meetup

**Best for:** Recurring community events, networking, hobby groups.

**Less useful for major event weekends** but sometimes local groups organize
watch parties or satellite events.

**Quirks:**
- Requires Meetup account.
- RSVPs can have waitlists based on group size limits.
- Quality varies wildly. Check organizer history and reviews.

## General Tips

- **Screenshot confirmations.** Some platforms don't send confirmation emails reliably.
- **Check cancellation policies.** Free events get cancelled more often than paid ones.
- **Multiple registrations are fine.** Over-register, then choose day-of based on vibe.
- **Waiver links:** Some events email a separate waiver/liability form after registration.
  Flag these to the user — registration isn't complete without it.
- **If a platform is down or unreachable:** Move on. Note it in the report. Don't block the whole workflow.
