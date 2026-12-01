# Writing the keyword, the messages and the caption

A keyword campaign is only as good as three short pieces of text: the word people type, the
message they get, and the line in the post that tells them about it. Draft all three with the
person, in their voice and their audience's language, and offer options rather than one answer.

## The keyword

**What makes a good one**

- **Short and easy to type on a phone:** one word, 3 to 8 letters. `GUIDE`, `RECIPE`, `PLAN`,
  `CODE`, `LINK`, `MENU`, `DEMO`.
- **Names the thing they get**, so the caption explains itself: "Comment RECIPE" for a recipe,
  `WORKOUT` for a workout plan, `TOUR` for a property tour. People remember a word that matches
  the reward.
- **Distinctive:** not a word people write anyway. `YES`, `LOVE`, `WANT`, `INFO`, `NICE`, `ME`,
  `PLEASE` and emoji-only keywords fire on ordinary comments and send the link to people who did not
  ask for it.
- **Unique per post and channel:** two active campaigns answering the same word on the same post
  clash, and Chatamatic refuses the second. Different posts can each use `GUIDE`.
- **Spelled once in capitals** in the caption, so it stands out: "Comment GUIDE".

How it matches: as a whole word or phrase anywhere in the comment or message, ignoring letter case,
punctuation and emoji. `GUIDE` matches "guide please 🙏", "The GUIDE!" and "g.u.i.d.e", but not
"guidelines". Several words are allowed (`FREE GUIDE`), but each extra word is another chance to
mistype it. Accents count: `GUIA` does not match "guía".

**Aliases (`keyword_aliases`, up to 10)** catch what people actually type:

- plural and singular: `GUIDE` + `GUIDES`
- the other language of a bilingual audience: `RECIPE` + `RECETA`, `RECEITA`
- with and without accents: `GUIA` + `GUÍA`
- the obvious synonym: `PRICE` + `COST`, `HOW MUCH`
- a common misspelling, only when it is common: `RECIPE` + `RECIPIE`

Do not add aliases that are ordinary words (`LINK` as an alias of `GUIDE` fires on "link in bio?").

**Offer two or three options** with a one-line reason each, for example: "`GUIDE` (short, matches
the freebie), `CHECKLIST` (more specific, longer to type), `LIST` (shortest, but people write it in
other comments)".

## The private message (`delivery_message`)

The one message each person gets. Instagram, Facebook (Messenger) and WhatsApp.

1. **Open with the thing they asked for**, not a greeting paragraph. They commented to get it.
2. **One link**, on its own line or after an arrow. Two links halve the clicks on each.
3. **Say what it is and what to do next** in one line: "Grab it before Sunday", "Reply here if you
   have questions", "Book a slot that suits you".
4. **Short:** 1 to 3 sentences. It is read on a phone, in a notification preview.
5. **Sound like the business**, not like a robot: the same tone and emoji habits as their posts.
6. **Never promise what the link does not deliver**, and never ask for passwords or payment details.

Good:

```
Here's your free 7-day meal plan 🥗 https://example.com/plan

Start with day 1 tonight and tell me how it goes!
```

```
{first_name}, your 20% code is SPRING20 🎉 It works on everything until Sunday:
https://example.com/shop
```

Weak, and why:

- "Hello! Thank you so much for your comment on our post! We really appreciate your support. As
  promised, here is the link to our guide..." (the link is buried; nobody reads to the end)
- "Click here" without the link, or a link with no word about what it is.

### Shortcuts

Messages and public replies can include shortcuts, filled in per person when it is sent:

| Shortcut | Becomes | Filled on |
|----------|---------|-----------|
| `{keyword}` | the campaign's keyword | everywhere |
| `{first_name}` | the first word of the person's name | Facebook comments, WhatsApp, LinkedIn |
| `{username}` | the person's @handle | Instagram comments, Threads |

Where the platform does not give the value (Instagram and Messenger DMs share neither name nor
handle), the shortcut is left out and the sentence tidied: "Hi {first_name}, here it is" becomes
"Hi, here it is". So write sentences that still read well without it, and do not build the message
around a shortcut the channel cannot fill.

## The public reply (`comment_reply_enabled` + `comment_reply_text`)

On Instagram and Facebook, an optional reply under the person's comment. It shows the post is
active (more comments) and tells them to look in their inbox, where a message from an account they
do not follow may land in requests.

- **Short and warm:** "Sent! Check your DMs 📩", "Just sent it {username} 🙌", "In your inbox! If
  you can't see it, check message requests."
- **Never the link, the code or the freebie** on Instagram or Facebook: it is public, and the whole
  point is the private message.

On **Threads** (when not collecting leads) the public reply *is* the delivery, so it carries the
link: "Here you go {username}: https://example.com/template". On **LinkedIn** and on Threads lead
campaigns it is a thank-you: "Thanks! I'll message you today."

Limits: Threads 500, LinkedIn 1250, Instagram 2200, Facebook 8000 characters.

## The caption line

The campaign only works if people know the word. Give the person a line for the post's caption,
near the top (captions are cut after two lines), and suggest saying it in the video or on the image
too:

- `Comment GUIDE and I'll DM you the free checklist 📋`
- `Want the recipe? Comment RECIPE and it's yours 🍝`
- `Comment CODE for 20% off, this week only`
- Story or DM campaign: `DM me PLAN for the full 7-day plan`
- WhatsApp: `Send MENU to +372 5555 5555 for today's menu`

## Before you create it

Show the person a short summary to approve:

```
Channel:      Instagram, comments on your next reel
Keyword:      GUIDE (also GUIDES, GUÍA)
They get:     Here's your free 7-day meal plan 🥗 https://example.com/plan …
Public reply: Sent! Check your DMs 📩
Caption line: Comment GUIDE and I'll DM you the free meal plan 🥗
Runs:         from when the reel goes out, until Sunday 23:59
```
