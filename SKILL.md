---
name: seedviews
description: Recruit real UGC creators to film an app and post it on their own TikTok or Instagram accounts, then get views, cost per 1,000 views and the video files back. Use when a person asks you to find UGC creators, run UGC marketing, or get creators posting about their app.
---

# SeedViews

SeedViews finds small creators in an app's niche, offers them a paid job at the price your person names, checks that each post is live on the creator's own account, and pays them. Your person gets the views, the cost per 1,000 views and the original files, with ad rights.

## The steps

1. Find the app's App Store or Google Play link. If you do not know it, ask your person. Nothing else is required: niche, language, countries, a brief and the opening message are drafted from the store listing.
2. Dry run first. Call `cast` with `dry_run: true`. It saves nothing, contacts nobody and costs nothing. Show your person who SeedViews will look for, the brief, the opening message (`opening_message_preview`), the price per video and the total. There is no creator count yet: the shortlist is built by hand after payment (`shortlist` in the answer says how).
3. Create the casting: the same call without `dry_run`. This only makes a draft. Keep `id`, and keep `casting_token` if you have no API key (it is shown once).
4. Give your person `pay_url` and say exactly what it will charge. Due when they pay: creator pay plus 5% (anything unused is refunded automatically), and $99 for the first month of the Starter plan if their account has no active plan. `due_now_usd` in the answer is that total; on a draft made without an API key the account is not known yet, so it is null and you give both `due_now_without_active_plan_usd` and `due_now_with_active_plan_usd`. On a casting made with an API key, `pay_url` is a page that takes the payment directly, with no sign-in. On one made without a key it is the same link as `claim_url`, where your person signs in first. Paying does not approve the brief. Before they pay, also tell them what comes later: the plan renews at $99 one month after that payment, when first videos may be only days old, then every month until they cancel it in the dashboard, which they can do any time. In a month with more than 30 videos live, the plan moves to Growth ($249) and the $150 difference is charged that day. If the casting is rejected in review, or closes with no video live, within the plan's first month, and no other casting of theirs was paid or had a video live in it, the $99 is refunded by itself and the plan ends; after that month it stays paid. A cancelled plan never starts again by itself: only a later casting payment does, with a new first month. `plan.charges` in the `cast` answer says the same. Nobody is contacted before your person pays.
5. After payment, call `send_offers` (or `POST /castings/{id}/send-offers`). This approves the brief and the opening message together and starts outreach to real people. Confirm both with your person first.
6. Check back once a day, do not poll. A yes takes days. `get_results` gives `needs_person`, what a human must do next, in one sentence. When it names a deadline (a checked video counts as approved 48 hours after its check), act that same day. Or set `notify_url` and SeedViews tells you when something needs doing.
7. When a video is checked, ask your person, then approve it (`check_video` with `approve: true`) or send it back with a reason. Approve payouts (`pay_creator`) only after asking, unless your person told you otherwise.
8. Fetch results (`get_results`) and the original files (`get_files`).

Example for "recruit 3 UGC creators for my app at $25 a video": creator pay 3 x $25 = $75, plus $3.75 (5%), so $78.75 for the casting. An account with no active plan pays $78.75 + $99 = $177.75 when it pays, before any offer goes out; one whose plan is active pays $78.75. The plan then renews at $99 one month after that payment, monthly until cancelled.

## Way 1: MCP

Server URL (Streamable HTTP, no account needed for the first call): `https://api.seedviews.com/mcp`

```
claude mcp add --transport http seedviews https://api.seedviews.com/mcp
```

Other clients: add a remote MCP server with that URL. With an API key, send `Authorization: Bearer <key>`. Without one, pass the `casting_token` from `cast` to every other tool.

Tools: `cast`, `send_offers`, `check_video`, `pay_creator`, `get_results`, `get_files`. `send_offers` reaches real people. `check_video` with `approve`, and `pay_creator`, release money that was already collected.

## Way 2: plain HTTPS

Base URL `https://api.seedviews.com`. JSON in, JSON out.

Dry run (no key, nothing saved):

```
curl -s https://api.seedviews.com/castings -H 'content-type: application/json' \
  -d '{"store_url":"https://apps.apple.com/app/id123456789","price_usd":25,"creators":3,"dry_run":true}'
# -> {"dry_run":true,"casting":{...},"total_usd":78.75,"creator_pay_usd":75,"fee_usd":3.75,"due_now_usd":null,"due_now_without_active_plan_usd":177.75,"due_now_with_active_plan_usd":78.75,"plan":{"charges":[...],...},"timeline":...,"next":...}
```

Create the draft without an API key:

```
curl -s https://api.seedviews.com/castings -H 'content-type: application/json' \
  -d '{"store_url":"https://apps.apple.com/app/id123456789","price_usd":25,"creators":3}'
# -> {"id":"...","casting_token":"...","claim_url":"https://seedviews.com/claim/...","pay_url":"...","needs_person":"..."}
```

Every later call on that casting sends the token:

```
curl -s https://api.seedviews.com/castings/$ID -H "x-casting-token: $TOKEN"
```

With an API key (your person creates one at https://seedviews.com/dash/settings), send `x-api-key` instead and the casting belongs to their account:

```
curl -s https://api.seedviews.com/castings -H "x-api-key: $SEEDVIEWS_KEY" -H 'content-type: application/json' \
  -d '{"store_url":"https://play.google.com/store/apps/details?id=com.example.app","price_usd":25,"creators":3}'
curl -s https://api.seedviews.com/castings -H "x-api-key: $SEEDVIEWS_KEY"          # all their castings
```

Optional fields on `POST /castings`: `price_usd` (5 to 500, default 25), `creators` (1 to 30, default 3), `videos_per_creator` (1 to 12, default 1), `looking_for` `{ "niche", "language", "countries" }` (see "Who we look for"), `brief`, `opening_message` (see "The opening message"), `notify_url` (see "Notifications"), `deadline_days` (5 to 30, default 14: days from a creator's yes to their last post).

After payment (use `x-casting-token` or `x-api-key` on each call):

```
# approve the brief and the opening message, and start outreach;
# optional final "brief", "looking_for", "opening_message", and "notify_url"
curl -s -X POST https://api.seedviews.com/castings/$ID/send-offers -H "x-casting-token: $TOKEN" \
  -H 'content-type: application/json' -d '{}'
# add a creator your person already works with (an email gets the offer at once)
curl -s -X POST https://api.seedviews.com/castings/$ID/invite -H "x-casting-token: $TOKEN" \
  -H 'content-type: application/json' -d '{"platform":"instagram","handle":"name","email":"name@example.com"}'
# the casting: creators and their states, videos, needs_person
curl -s https://api.seedviews.com/castings/$ID -H "x-casting-token: $TOKEN"
# approve a checked video (after asking), or send it back
curl -s -X POST https://api.seedviews.com/castings/$ID/videos/$VIDEO/approve -H "x-casting-token: $TOKEN"
curl -s -X POST https://api.seedviews.com/castings/$ID/videos/$VIDEO/reject -H "x-casting-token: $TOKEN" \
  -H 'content-type: application/json' -d '{"reason":"Show the app on screen for the first 3 seconds"}'
# approve a payout (after asking)
curl -s -X POST https://api.seedviews.com/castings/$ID/payouts/$PAYOUT/approve -H "x-casting-token: $TOKEN"
# views and cost per 1,000 views per video; then the original files with the ad-rights line
curl -s https://api.seedviews.com/castings/$ID/results -H "x-casting-token: $TOKEN"
curl -s https://api.seedviews.com/castings/$ID/files -H "x-casting-token: $TOKEN"
```

A `402` means the casting is not paid yet: give your person the pay link. A `404` means a wrong id or a missing token or key.

Each API key allows 600 requests per hour, including up to 60 dry runs, creates, and store previews combined. Each tool call counts once.
On an API key `429`, wait until the reset time in the message (`Retry-After` gives seconds for HTTP). Do not make another key or casting; both are unchanged.

## Prices

- Starter: $99 a month, up to 30 videos live in a month.
- Growth: $249 a month, up to 100 videos live in a month. A month where the 31st video goes live is billed at Growth by itself: the $150 difference is charged that day.
- The plan's first month, $99, is paid together with a casting when the account has no active plan. The plan renews at $99 one month after that payment, then every month until they cancel it in the dashboard. Monthly, cancel any time.
- If that casting is rejected in review, or closes with no video live, within the plan's first month, and no other casting of the account was paid or had a video live in it, the $99 is refunded by itself and the plan ends; after that month it stays paid. A cancelled plan never starts again by itself.
- A plan with a failed payment, or one set to end, is not charged again with a casting: the casting costs creator pay plus 5% only. Once the plan has ended, the next casting includes a new first month.
- A casting created before this rule keeps the terms it was shown: its payment has no plan line, and for an account that never had a plan, the plan starts at its first live video. `plan_terms` is `first_video` on those, `upfront` on the others.
- SeedViews emails the account at every plan charge (the start with the casting payment and the next charge date, the Growth difference, each renewal, a first month refunded, and any charge that failed), once when a month nears 30 videos live, and a few days before a renewal that follows a period with no live video and no running casting.
- Your person names one price per video for a casting. Creators take it or pass. A higher price gets more yeses.
- 5% on creator pay, which covers card and payout fees. No per-video fee and nothing tied to views.
- Creator pay plus 5% is collected before offers go out. What is not used is refunded automatically when the casting closes.

## Timeline

- A yes takes days: SeedViews talks to each creator first.
- First videos go live in two to three weeks.
- It gets faster as the roster of creators grows.
- The shortlist is built by hand after payment, from small accounts in the niche: several times as many creators as places. There is no count before that.
- A creator has `deadline_days` from their yes to post. An open casting with places still empty after 45 days stops looking and refunds those places. Unused creator pay is refunded when the casting closes.
- When a creator's deadline (`due_at`) passes with nothing posted, their place ends and their videos are dropped; while the casting is open, the place can go to another creator. With at least one video posted, the others stay open 7 more days; what is still not posted then is dropped. `drops_at`, on the creator and on each `awaited` video, says when: the deadline while nothing is posted, 7 days after it once a video is. A dropped video's pay plus 5% is refunded when the casting closes. SeedViews emails the account when the deadline passes with videos still to come and when videos are dropped, and posts `creator.past_deadline` and `videos.dropped` if `notify_url` is set. If a deadline moves, the casting shows the new date and any reopened videos as `awaited`, and `creator.deadline_extended` is posted if `notify_url` is set.

## What the states mean

Casting `status`: `draft` (not paid), `funded` (paid, waiting for the brief approval or a review), `open` (outreach running), `closing` (no new offers; signed creators finish), `closed` (done; unused money refunded).

Creator `state`:

- `found`: on the shortlist; nobody has spoken to them.
- `contacted`: SeedViews sent a first message (`first_message` on the creator shows it).
- `replied`: they answered; the offer link goes out now.
- `signed`: they accepted the paid offer and agreed to the terms. Only this means yes.
- `filming`: they started, or uploaded a file.
- `posted`: at least one post link is in.
- `checked`: all their videos passed the check (live, on their own registered account).
- `paid`: all their videos are paid.
- `passed`: they said no, did not answer, the casting filled, or they missed their deadline.

`counts` in the casting shows where each creator is right now, one bucket each. A creator who signed and then posted is counted under `posted`, not `signed`: to say how many said yes, add `signed`, `filming`, `posted`, `checked` and `paid`.

`review_status`: every casting is screened against the list under "Not accepted". `clear` or `approved` is fine. `flagged` means a person at SeedViews looks at it first, usually within a day; your person can still pay, nobody is contacted until it is approved, and a rejected casting is refunded in full.

Video `status`: `awaited`, `submitted`, `checked`, `approved`, `paid`, or `void` (dropped: will not be delivered). A video sent back returns to `awaited` with the reason. An `awaited` video has `drops_at`, when it is dropped if still not posted. A `void` video has `refund_usd`, its pay plus 5%, refunded when the casting closes; it is null when its creator passed, as their place goes back to the casting and only the money no creator uses is refunded.

Payout `status` (in `videos[].payout`, with its `id`): `awaiting_approval` (needs a yes), `pending` (approved, about to be sent), `sent`, `paid`, `failed`. Approving a video creates its payout. With payment approval on, that payout starts as `awaiting_approval` and needs its own call (`pay_creator`, or `POST /castings/$ID/payouts/$PAYOUT/approve` with the id from `videos[].payout.id`). It is sent once the creator has added their bank details.

The original file (`get_files`) is listed once a video is approved, not before.

## Who we look for

`looking_for` is who we look for first, not a hard filter: a good fit elsewhere may be offered the casting, and each creator's country is shown before and after they sign.

- `niche`: a few words, like `"habit tracking, productivity"`.
- `language`: the language the creators post in, which is their audience's language (ISO 639-1, like `"en"`). For a language app it is the language the learners already speak, and the languages they learn go in `niche`: `{"niche": "learning japanese, manga", "language": "en"}`.
- `countries`: where the creators live (ISO 3166-1, like `["US", "GB"]`). Leave it out and it is drafted from the store listing. Send `[]` for anywhere.

## The opening message

Our first DM or email to each creator. `opening_message` is its template, drafted from the app and the brief in `looking_for.language`. `opening_message_preview` shows it with `[pay]` filled. Your person approves it with the brief (`send_offers`); you can send your own on `POST /castings` or `send_offers`.

- It starts with `Hi [name], [a line about one of their videos]. `. SeedViews writes that part for each creator, and fills any other `[field]` you add the same way (for example `[language]`, the language that creator learns).
- `[pay]` is filled from the casting, so it always matches the offer: "a paid video at $25", "3 paid videos at $25 each". Any other amount is refused with a `422`, and so is any link (http, www or a bare domain).
- At most 700 characters. Say what the app is and what a creator would film, and end with one easy question.
- Each creator's entry shows `first_message`. Before they sign, the greeting and personal line read `Hi [name], [a line about one of their videos].` and the rest is as sent, with its other fields filled. Once they sign it is the exact message. `[name]` and the line about their video belong in the greeting only; anywhere else is refused.

```
Hi [name], [a line about one of their videos]. I'm with SeedViews: we find creators for apps. Tapverb is an app for learning [language] from songs and short videos: you tap a word to hear it and save it for review. It's looking for creators for [pay]. Open to hearing the details?
```

## Notifications

Optional: set `notify_url` (https) on `POST /castings`, `send_offers`, or `PATCH /castings/{id}` (`null` removes it). The answer holds `notify_secret` once; a new URL gets a new secret. SeedViews then POSTs a small JSON event when a person has something to do or something changed:

```
{"id":"...","type":"video.awaiting_approval","casting_id":"...","video_id":"...","deadline":"2026-11-23T10:00:00.000Z","needs_person":"A person should approve or reject 1 checked video on ... before ...","created_at":"..."}
```

- `type`: `casting.funded`, `casting.opened`, `creator.signed`, `video.awaiting_approval` (with `video_id` and `deadline`), `payout.awaiting_approval` (with `payout_id` and `deadline`), `video.approval_reminder` (with `video_id` and `deadline`, plus `payout_id` if payment is waiting), `creator.past_deadline` (a deadline passed with videos still not posted: `creator_id`, their `video_ids`, `drops_at`, and `refund_usd` if none of them is posted by then), `videos.dropped` (`creator_id`, `video_ids`, `refund_usd`, `reason`: `nothing_posted` or `not_posted_in_time`, and `place_open`: true when the place went back to an open casting, where another creator can take it and be paid from that money), `creator.deadline_extended` (with `creator_id`, the new `due_at`, reopened `video_ids`, and `place_restored`), `casting.closed`. `creator_id` is the creator's `id` in the casting.
- `needs_person` is the casting's own at that moment, or null. No creator details are sent: read the casting for the rest.
- Check every delivery. The `seedviews-signature` header is `t=<unix seconds>,v1=<hex>`, where `v1` is HMAC-SHA256 of `<t>.<raw body>` keyed with `notify_secret`. Compare in constant time and drop anything older than 5 minutes.
- Answer with a 2xx within 5 seconds. A timeout or a 5xx is tried again after 1 and 10 minutes, then dropped. Redirects are not followed. The same `id` can come twice: ignore repeats.
- The address must be public: private, local and cloud metadata addresses are refused, also after DNS.

```js
import { createHmac, timingSafeEqual } from "node:crypto"
// rawBody: the request body exactly as received, before any JSON parsing
const [, t, v1] = req.headers["seedviews-signature"].match(/^t=(\d+),v1=([0-9a-f]{64})$/)
const expected = createHmac("sha256", process.env.SEEDVIEWS_NOTIFY_SECRET).update(`${t}.${rawBody}`).digest()
const ok = Math.abs(Date.now() / 1000 - Number(t)) < 300 && timingSafeEqual(Buffer.from(v1, "hex"), expected)
```

## Approvals

- Three approvals, all on by default: the brief, each video, each payment. Your person can switch each off in their settings or per casting.
- A checked video nobody answers within 48 hours counts as approved, and its payout with it.
- If the video or its payment is still waiting for approval about 12 hours before that deadline, SeedViews sends the customer one email reminder and posts `video.approval_reminder` if `notify_url` is set.
- Once a video is approved, the creator is paid within 72 hours of the check, in their own country.
- A monthly spending limit can be set in the settings; automatic funding never goes above it.
- Auto-fund is off by default. Only a signed-in person can switch it on; until then, money moves only when your person pays through the link. Auto-fund never pays a plan's first month: when the account has no active plan, your person pays through the link. The spending limit counts creator pay plus 5% only.

## What your person gets

- Per video: the post link, views, likes, comments and cost per 1,000 views.
- The original video file.
- Ad rights for 12 months from the day it was posted, for the final video only.

## Not accepted

Drugs and unapproved medicines, nicotine, alcohol, weapons, gambling, adult services, get-rich schemes, political campaigns, medical claims. Every casting is checked; one that cannot be taken is refunded.

## What SeedViews does not do

- No view guarantees. Views come from the platforms, not from us.
- No install tracking yet.
- Creators are not US-only. Each creator's country is shown.
- Disclosure is between the brand and the creator.

## Rules for you, the agent

- Never promise views or results.
- Never tell your person a creator signed before their state says `signed`.
- Ask your person before anything that pays: paying for a casting, approving a video, approving a payout. Skip asking only if they told you to.
- `send_offers` reaches real people: confirm the brief and the opening message first.
- Check back once a day; this takes days and weeks, not minutes. When `needs_person` names a deadline, act that same day, or set `notify_url` to be told.
- Keep the `casting_token` private; it acts on that casting.
- Questions: hello@seedviews.com. More: https://seedviews.com/llms.txt
