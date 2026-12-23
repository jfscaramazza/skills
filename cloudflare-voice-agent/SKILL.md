# Cloudflare Voice Agent

Build, from zero and step by step, an AI agent for a small business that
answers phone calls, replies on WhatsApp and web chat, books appointments,
takes a deposit, and saves every lead — running on Cloudflare. The goal
is no computer left on at home; that is not true yet for voice (the
Cloudflare voice bridge is an unvalidated design) or for free Android SMS
(phone and relay stay on). Guide the user one phase at a time and verify
each phase with a real test before moving to the next.

## How to run this skill

- Work in the user's language. Build every client-facing text in the
  business's main language and its second language when it has one.
- One phase at a time. At the end of each phase, report exactly three
  things: what was verified, what is still missing, and the single next
  step. Then wait for the user's go-ahead if the next step spends money,
  connects an account, publishes anything, or sends a message.
- Never invent a business name, service, price, area, schedule, or policy.
  Ask, or leave the field blank and say it is missing.
- Never ask for passwords, API keys, or tokens in chat, and never store
  them in a file or repository. Keys go only into the provider's secret
  storage (for example Cloudflare Workers Secrets, type *Secret* — say
  "choose Secret before pasting" as its own step) or Muse's secure
  credential flow. If a key was ever pasted in chat or saved as a visible
  variable, tell the user to rotate it.
- Before buying a number, enabling a paid plan, or publishing, state the
  cost in plain numbers and get an explicit yes. Verify current prices in
  the provider's official documentation; do not quote prices from memory.
- A phase is done only when a real test lands: a real call answered, a
  real WhatsApp received and replied to, a real booking on the calendar,
  a real email and payment link received. "Configured" is not "working".
- If the business already has a working system, build this one in
  parallel and do not switch anything off until the new one passes the
  same tests with comparable latency and quality.

## Honest status of the design

Proven in the reference production system: Telnyx voice number with
Gemini Live through a local Pipecat bridge, WhatsApp through Kapso
inside Meta's 24-hour window, text web chat, Google Calendar bookings,
Resend emails, outbound SMS through an Android phone, the Worker/D1
panel behind Cloudflare Access, and the REST/MCP API.

Not proven yet — present each of these as work to build and test, never
as a finished feature:

- The voice bridge on Cloudflare (Telnyx audio stream → Durable Object
  → Gemini Live). It is a migration design to replace the local bridge:
  build it in parallel, compare latency and call quality, and do not
  switch traffic until real calls prove it. Until then the system is
  not honestly "no computer at home" for voice.
- Interactive inbound SMS answered by AI. Outbound SMS is proven;
  inbound SMS conversation is not implemented in the reference system.
- WhatsApp outside the 24-hour window. Without an approved Meta
  template the send fails; creating, approving, and testing that
  template is a required phase, not an afterthought.
- The Stripe deposit link in a real paid booking. It is implemented,
  but not yet verified end to end in a real call with a real payment.
- A knowledge-base editing UI and one-click sync to every channel.
  The panel and Access login exist; editing the base in the UI and
  pressing sync in production are unverified. Until an edit-then-sync
  test changes the answer on voice, WhatsApp, and chat, treat sync as
  manual per channel.
- Voice inside the web chatbot. It failed in production and was
  removed; the chatbot is text only unless voice is rebuilt and
  tested separately.
- Clean lead capture. The reference system produced duplicate leads
  and has no hangup endpoint; require idempotent lead saving (one lead
  per call/conversation) and test it.
- Telnyx as WhatsApp or SMS provider. In the reference system Telnyx
  WhatsApp inbound never arrived and unregistered Telnyx SMS was
  blocked; Telnyx is voice only there. Do not present those routes as
  proven alternatives.

Never present the whole system as proven because part of it is.

## Phase 0 — Discover the business

Ask before suggesting any tool:

- What the business sells, who buys it, services and prices, service
  area, hours, and how a new client normally makes contact.
- Booking rules: deposit percentage, cancellation policy, free
  consultation or not, how far ahead clients can book.
- What already exists and works: phone number, WhatsApp number, website,
  calendar, payment method, domain. Keep what works.
- Which channels they want now: voice, WhatsApp, web chat, SMS. Start
  with the ones they choose; do not force all four.

Write the answers as one knowledge base file in Markdown (services,
prices, hours, area, rules). This single file feeds every channel.
Read it back and get approval before building. Every later change goes
to this file first, then syncs to the channels — no channel keeps its
own copy to chase.

## Phase 1 — Accounts and keys

Guide the user to create accounts only for the channels they chose:
Telnyx (voice number), Google AI Studio (Gemini), Cloudflare (Workers,
Durable Objects, D1), Kapso (WhatsApp on Meta's official API), Google
Calendar, Stripe, Resend (email). For each key: generate it in the
provider, store it as a Cloudflare secret, and verify it works with a
read-only call before moving on.

## Phase 2 — The Worker: brain, data, panel

**Design preparation — the step before building anything visual (added
2026-12-23 on the owner's instruction).** Before writing the page, the
chatbot or the panel, Muse first installs/loads the design
repositories and design skills available to it (top-starred GitHub
design repos and the local anti-AI-look design rules), and works to a
professional standard: it generates the images, graphics, resources,
animations and the full UI itself instead of shipping a plain template
look. The client's page, the chatbot and the panel must look like a
professionally designed product — no generic AI-template appearance.
Do this preparation once, before Phase 2's visual work and Phase 5's
web chat; the functional build below does not change.

Build one Cloudflare Worker that holds:

- The knowledge base and the prompts generated from it, with a
  "sync knowledge base" action. Claim one edit updates every channel
  only after testing it: change one fact, sync, and confirm voice,
  WhatsApp, and chat all answer with the new fact.
- D1 tables for leads, conversations, calls, messages, and settings.
- Tools the AI can call: check availability, book appointment, save a
  message/lead, send a message. The AI confirms an action to the client
  only when the tool returns real success — never promise a send that
  did not happen.
- A control panel on the business's subdomain (for example
  `api.example.com`) protected with Cloudflare Access (SSO, restricted
  to the owner's email): calls with transcripts, messages, leads with
  search, pagination, CSV export and status, live notes for the AI,
  and the sync button.
- A REST API and, if the user wants it, an MCP server, both behind a
  Bearer token stored as a secret.
- The client's public page on Cloudflare Pages/Workers with its domain
  and DNS in Cloudflare, so hosting, chatbot, panel, and knowledge
  base live in one place. Content and design creation (copy, images)
  can use the Gemini API too, kept separate from the client-facing
  agent.

## Phase 3 — Bookings, payments, email

- Google Calendar: service account, calendar shared with it,
  availability from `freeBusy` inside business hours, events created
  with a unique job ID in the title.
- Alternative (optimization, 2026-12-23): skip Google Calendar and run
  the calendar in-house — availability rules and bookings in D1, a
  Durable Object (or equivalent atomic guard) so two channels cannot
  take the same slot, the booking born "pending payment" and confirmed
  by the Stripe webhook, the panel as the calendar view, and a
  read-only ICS feed the owner subscribes to from Google/Apple
  Calendar (plus, optionally, a scheduled read of the owner's Google
  ICS to import hand-made blocks). Offer it as a choice; do not switch
  an existing working Google setup without the owner's yes.
- Booking rules in the prompt: ask service and location first, ask
  whether they want to book or only a short free consultation, confirm
  the email before booking (spelled out on voice calls, written in
  text channels — never ask a texter to spell).
- Stripe: a Payment Link for the deposit with the job ID in metadata.
  The appointment is confirmed when the deposit is paid.
- Resend: exactly two emails per booking, one to the client and one to
  the owner, HTML with logo, job ID, calendar-event link, and payment
  link. Do not write the date or time in the email text; the event link
  always shows the correct time in the client's timezone.

Test: book a real paid appointment end to end and confirm the event,
both emails, and the payment link actually arrive, the link opens with
the correct deposit amount, and a test payment confirms the booking.
A free-consultation test does not verify the payment link.

## Phase 4 — WhatsApp

Kapso is WhatsApp only; it is not regular phone service. Regular phone
calls stay on the telephony provider (Phase 7).

- Connect the WhatsApp Business number through Kapso (Meta Embedded
  Signup) and point the inbound webhook at the Worker.
- Kapso is the recommended default, especially when the business has
  no WhatsApp number of its own: Kapso provides the number and the
  connection for about $1 initial payment plus $1/month (owner-stated
  pricing, 2026-12-23) — hard to beat.
- Optional alternative only (2026-12-23): for messages only, and only
  when the business already owns a number it can register, Kapso can
  be skipped — register the number directly in Meta's WhatsApp Cloud
  API (own Meta app, permanent system-user token, webhook straight to
  the Worker, templates managed in Meta). Present it as an option,
  never as the default path. Warn: a number provided by Kapso may not
  be migratable. Meta itself is never optional.
- Voice notes: receive them, pass the audio to Gemini to understand,
  and reply in thread. Build and test this explicitly; do not assume
  it works because text does.
- Inbound WhatsApp calls: possible through Kapso with a WebRTC media
  bridge to Gemini Live. In the reference system this is mounted with
  a synthetic test only, pending a real call — present it that way.
- Outbound WhatsApp calls: Meta prohibits business-initiated calls
  from US numbers, even with customer permission. Never promise them;
  verify current Meta rules for other countries.
- Each inbound message creates a lead, alerts the owner (SMS/email),
  and replies with Gemini Flash using the knowledge base, the recent
  thread history, and the same booking tools.
- Outside Meta's 24-hour window, only approved templates can be sent,
  and without one the send simply fails. Create a
  confirmation/reminder template from the start, wait for Meta
  approval, and never promise a send without delivery confirmation.
- Budget Meta's fees separately from the provider plan: template
  messages are charged, and service replies are charged after the
  monthly free allowance per number. Verify current Meta rates.
- If the number was previously with another provider, check Meta
  Business Suite routing first: an old provider can silently keep
  receiving every inbound message. That is the most common cause of
  "WhatsApp receives nothing".

Test: message from a number that never wrote before; lead created,
owner alerted, reply keeps the thread. Then test the template to a
number outside the 24-hour window and confirm delivery.

## Phase 5 — Web chat

Serve `chatbot.js` from the Worker; the site adds one line:

```html
<script src="https://api.example.com/chatbot.js" async></script>
```

Floating draggable logo, bilingual, minimize button, same knowledge
base and tools, every conversation saved as a lead. Text only: do not
add microphone or voice replies unless they are rebuilt and tested on
real phones with real permissions. Test it on the published site, on
a phone.

## Phase 6 — SMS, two options

- Option A, free: an Android phone with OpenSMS (open source) sending
  from the business's own number and plan, plus an always-on relay
  (small computer or cheap VPS) connected by a private network such as
  Tailscale and published to the Worker through a Cloudflare Tunnel.
  The phone stays on, charging, with OpenSMS open. Outbound SMS this
  way is proven. Interactive inbound SMS (the phone forwards incoming
  texts to the Worker and the AI replies in thread) is a separate,
  unproven step: build and test it on its own, and do not promise it
  as part of the base system. Say plainly: this option is not 100%
  cloud, and the relay computer/phone must stay on.
- Option B, platform number: Telnyx SMS with A2P 10DLC registration.
  Mention it, explain the paperwork, approval time, and monthly cost,
  and recommend it only when SMS volume outgrows Option A. Unregistered
  platform SMS gets blocked by carriers even when the API says "sent".

Test: a confirmation SMS actually received on a client's phone.

## Phase 7 — Voice number and audio bridge

- Buy a local Telnyx number with voice capability (state the price,
  get a yes), create a TeXML application, and point its voice webhook
  at the Worker, which answers with TeXML opening a bidirectional audio
  stream to a Durable Object.
- One Durable Object per call: receive Telnyx audio frames (μ-law,
  8 kHz), convert to PCM 16 kHz for Gemini Live, convert the reply
  (PCM 24 kHz) back to μ-law 8 kHz in 20 ms frames, and send Telnyx
  the `clear` command on barge-in so the client can interrupt.
- Gemini Live with the knowledge-base prompt, the chosen voice, short
  end-of-turn silence (~400 ms) for a fast conversation, and the same
  booking tools declared as functions.
- On hangup, save exactly one lead per call: name, phone, reason,
  transcript, summary. Make saving idempotent (keyed by call ID) and
  handle call-end explicitly; duplicate leads are a known failure.

Test with real calls: greeting, correct prices, interruption, a full
booking with event, email, and payment link. Compare latency and
quality against any existing system before switching traffic.

## Phase 8 — Go live checklist

- [ ] Real inbound call answered, prices correct, booking completed.
- [ ] WhatsApp from a new number: lead, alert, threaded reply, plus
  an approved template delivered outside the 24-hour window.
- [ ] Web chat (text) working on the published site.
- [ ] SMS confirmation received; inbound SMS AI only if separately
  built and tested.
- [ ] Paid booking: deposit link opened and test payment confirmed.
- [ ] One lead per call/conversation, no duplicates.
- [ ] Knowledge-base edit synced and reflected on every channel.
- [ ] Panel shows every call, message, and lead from the tests.
- [ ] Knowledge base edited once and synced to all channels.
- [ ] Every key stored as a secret; nothing sensitive in the repo.
- [ ] Owner knows the monthly cost and where each bill comes from.

Hand over a one-page checklist marking each item ready, waiting on the
user, or needing a connection. Do not mark anything done that was only
configured and never tested live.

## Common failures

- WhatsApp receives nothing: Meta routing still points at a previous
  provider. Check Business Suite before debugging code.
- SMS "sent" but never arrives: unregistered platform number blocked
  by carriers; use the Android option or register A2P 10DLC.
- The AI promises sends that never happened: instruct it to confirm
  only on real tool success.
- Wrong time in emails: never write the time; link the calendar event.
- Exposed keys: rotate immediately, no exceptions.
- Duplicate leads: lead saving is not idempotent, or call-end fires
  more than once. Key leads by call/conversation ID.
- "Sync" that changes nothing: the button was never tested in
  production, or a channel still reads its own old prompt. Test with
  one changed fact on every channel.

## Costs to state plainly

Verify current prices before quoting. Typical small-business scale:
phone number about $1/month plus under a cent per minute, Gemini with
a free tier that covers small volume (paid voice roughly a few cents
per minute all-in), Cloudflare free tier to start, Kapso free tier,
Resend free tier, Stripe per-transaction. A small business usually
lands between $5 and $20/month plus cents per call.
