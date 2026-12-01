# Campaign recipes

Each recipe gives the post line, the keyword, the messages and the `create_campaign` fields. Adapt the
wording to the business's voice and audience language; keep the structure.

## Free guide or checklist (Instagram post or reel)

Post line: `Comment GUIDE and I'll DM you the free checklist 📋`

```json
{
  "name": "Free checklist",
  "channel_type": "instagram",
  "trigger_type": "comment",
  "keyword_primary": "GUIDE",
  "keyword_aliases": ["GUIDES", "CHECKLIST"],
  "delivery_message": "Here's your free checklist 👇 https://example.com/checklist\n\nAny questions, just reply here.",
  "comment_reply_enabled": true,
  "comment_reply_text": "Sent! Check your DMs 📩"
}
```

Then attach the post in the dashboard and activate.

## Discount code

Post line: `Comment CODE for 20% off this week`

- `keyword_primary`: `CODE`
- `delivery_message`: `Your code: SPRING20 — 20% off everything until Sunday. Shop here: https://example.com`
- `ends_at`: the end of the offer, so the campaign stops itself.
- Public reply: `Sent you the code 🎉`. Never the code itself in public.

## Waitlist or launch

Post line: `Comment WAITLIST to get in first`

- `keyword_primary`: `WAITLIST`, aliases `WAIT`, `LIST`
- `delivery_message`: the sign-up link and what happens next ("We'll email you the day it opens").
- `starts_at` / `ends_at` around the launch window if the post is scheduled.

## Webinar or event registration

- `keyword_primary`: `LIVE` or the event name in one word
- `delivery_message`: date, time with time zone, registration link.

## Price or product link on demand

For "Comment PRICE" posts where people ask what something costs:

- `keyword_primary`: `PRICE`, aliases `HOW MUCH`, `COST`
- `delivery_message`: the price and the product link, one sentence.

## Story replies and "DM me" (Instagram or Messenger)

Post or story line: `DM me RECIPE for the full recipe`

```json
{
  "name": "Recipe by DM",
  "channel_type": "instagram",
  "trigger_type": "dm",
  "keyword_primary": "RECIPE",
  "delivery_message": "Here it is 🍝 https://example.com/recipe"
}
```

No post to attach: it answers any DM to the account that contains the word.

## WhatsApp

For a WhatsApp Business number shared on a flyer, a website or an ad ("Send MENU to +372 …"):

- `channel_type`: `whatsapp`, `trigger_type`: `message`
- `keyword_primary`: `MENU`
- `delivery_message`: the link or text. No post, no public reply.

## Threads: answer publicly

Threads cannot send private messages, so the public reply is the delivery:

```json
{
  "name": "Threads template",
  "channel_type": "threads",
  "trigger_type": "reply",
  "keyword_primary": "TEMPLATE",
  "collects_leads": false,
  "comment_reply_enabled": true,
  "comment_reply_text": "Here you go: https://example.com/template"
}
```

Attach the Threads post in the dashboard.

## Threads or LinkedIn: collect leads

When the business wants to reach out themselves (consulting, B2B, high-touch offers):

- Threads: `trigger_type` `reply`, `collects_leads: true`, optional public reply as a thank-you
  (`Thanks! I'll message you today`).
- LinkedIn: `channel_type` `linkedin`, `trigger_type` `comment`. LinkedIn always collects leads;
  `delivery_message` is ignored.

Afterwards, `list_leads` with status `new` is the list to contact; `update_lead_status` marks each one
done.

## Choosing between them

| Goal | Best fit |
|------|----------|
| Grow an email list or deliver a freebie | Instagram or Facebook comment campaign |
| Answer the same question asked in DMs again and again | Instagram/Messenger `dm`, or WhatsApp `message` |
| Reach a professional audience | LinkedIn lead collection |
| Engagement on Threads without DMs | Threads public reply |
