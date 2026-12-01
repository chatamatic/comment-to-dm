# Campaign recipes

Each recipe gives the post line, the keyword, the messages and the `create_campaign` fields. Adapt the
wording to the business's voice and audience language; keep the structure. How to write each piece:
[writing-guide.md](writing-guide.md).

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

Then find the post with `list_posts`, `attach_posts`, and activate. For a reel that is not out yet,
use `listen_for_next_post` instead (see below).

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

## DM-to-DM: story replies and "DM me" (Instagram or Messenger)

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

No post to attach: it answers any DM to the account that contains the word, including replies to
stories. With several Instagram accounts connected, limit it to one with `update_campaign`
`channel_account_ids`.

To cover both the comments on a post and the DMs, create two campaigns with the same keyword and
message: one `comment`, one `dm`.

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

Attach the Threads post with `list_posts` (`channel_type: threads`) and `attach_posts`.

## Threads or LinkedIn: collect leads

When the business wants to reach out themselves (consulting, B2B, high-touch offers):

- Threads: `trigger_type` `reply`, `collects_leads: true`, optional public reply as a thank-you
  (`Thanks! I'll message you today`).
- LinkedIn: `channel_type` `linkedin`, `trigger_type` `comment`. LinkedIn always collects leads;
  `delivery_message` is ignored.

Afterwards, `list_leads` with status `new` is the list to contact; `update_lead_status` marks each one
done.

## Next reel or post, not out yet

Someone preparing a post: "set it up for the reel I'm posting tonight".

1. `create_campaign` as usual, then `set_campaign_status` `active` once they approve (it answers
   nobody until a post is attached, so this is safe and means it catches the first comment).
2. `listen_for_next_post` with the Instagram account's id, `caption_contains` a hashtag or word that
   will be in the caption (`#mealplan`), and `wait_hours: 24`.
3. When the reel goes out, the campaign attaches to it by itself. `get_campaign` shows the post
   under `posts`, and the rule disappears from `next_post_rules`.

A Facebook post scheduled on facebook.com is visible before it goes out: `list_posts` shows it with
`is_scheduled: true`, and it can be attached directly.

## Limited-time offer

- `starts_at` when the offer opens, `ends_at` when it closes (ISO 8601 with the person's offset).
- Activate it in advance: it answers nobody before `starts_at` and pauses itself at `ends_at`, so
  nobody gets a code after the deadline.
- Say the deadline in the message too: "until Sunday midnight".

## Choosing between them

| Goal | Best fit |
|------|----------|
| Grow an email list or deliver a freebie | Instagram or Facebook comment campaign |
| Answer the same question asked in DMs or story replies again and again | Instagram/Messenger `dm` (DM-to-DM), or WhatsApp `message` |
| Reach a professional audience | LinkedIn lead collection |
| Engagement on Threads without DMs | Threads public reply |
