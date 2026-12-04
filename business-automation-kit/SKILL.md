# Business Automation Kit

## Discover the business first

- Ask the user what the business sells and who buys it before you suggest any tool.

- Ask for the service list, the prices or price ranges, the service area, the hours, and the way a new client normally contacts the business.

- Ask what the business wants most right now, such as more clients, fewer missed calls, faster quotes, or faster payment.

- Ask what the business already uses for phone, email, calendar, payments, and a website, and keep what already works.

- Ask for one example of a good client and one example of a bad fit, so the automation can qualify leads instead of taking every request.

- Write the answers down as a short business brief and read it back to the user before you build anything.

- Do not invent a business name, a price, a service area, or a contact detail. Leave a field blank when the user has not given it.

## Work in English and Spanish

- Build every client facing text in English and Spanish from the start, including the landing page, the chatbot, the scripts, the forms, and the message templates.

- Ask the user which language is the main one for the business and which one is the second one, and keep both versions side by side.

- Use the language the client used first when you reply to that client, and switch only when the client switches.

- Keep prices, dates, addresses, and service names identical in both languages, and translate only the surrounding words.

- Ask a native speaker or the user to check a translation before you publish it when the wording affects price, timing, or a promise.

## Prefer open source first, hybrid when a paid number is required

- Prefer an open source service or self-hosted tool whenever it can do the job well, and say so in the recommendation before suggesting a paid service.

- For text messages, use OpenSMS first: an open source SMS gateway (Apache 2.0) running on an Android phone the business already owns, so messages go out with the business's own number and plan instead of a per-message service. The phone runs the OpenSMS server (port 9292, API key through the secure credential flow), stays charging with mobile data or Wi-Fi on, and a small bridge on the business server or computer reads incoming messages, passes them to the AI brain, and sends the reply through OpenSMS. Cost is $0 per message beyond the phone plan itself. SMSGate is an acceptable alternative gateway on the same pattern. Use a paid SMS provider only when the business needs a dedicated business number separate from a personal line — see the Telnyx SMS variant in the SMS section.

- For email, offer a free tier or an open source email service first when it covers the volume the business needs, and name its free limits in plain numbers before suggesting a paid plan.

- For calls, use one fixed pair: Telnyx + Gemini Live, connected by Pipecat. Telnyx supplies the real US phone number ($1/month) and the line (about $0.007/min); Gemini Live supplies the brain and the natural voice (about $0.023/min); Pipecat is the open source framework that connects the call to Gemini Live and runs on the business's own server or computer. Total is about $0.037/min, so $10 covers roughly 240 minutes after the $1 number. Say plainly which part is paid and why it cannot be free: the number and the line must be paid, and Gemini Live is paid per minute because the natural voice is a cloud service. The $0 alternative is local only: Ollama on the business's own computer with Whisper to listen and Kokoro to speak — $0/min, but the voice sounds more robotic and answers more slowly. Do not offer ElevenLabs as the default voice; use it only if the user asks for it by name.

- When a paid part is unavoidable, show the cheapest workable option first, with its monthly cost and its per-minute or per-message cost, and keep the rest of the stack open source.

- Never present a paid service as the only option when an open source or free-tier option exists that does the same job.

## The standard stack — one number, one brain

- Calls: Telnyx (number + line) + Gemini Live (brain + voice) + Pipecat (open source connector). One Telnyx number can serve voice and, if the business chooses the Telnyx route, SMS and WhatsApp too.
- SMS: OpenSMS on the business Android phone, $0 per message beyond the phone plan. Dedicated-business-number variant: Telnyx SMS, $1/month for the number, about $0.008 per message, plus 10DLC registration (about $10/month for the campaign).
- Web chatbot, client portal and admin panel: Base44. Build the app from a prompt in Base44; Base44 delivers the landing page, chatbot, client login, admin panel, Stripe billing and call/appointment records. The live calls themselves do not run inside Base44 — Pipecat + Gemini Live + Telnyx run behind it and connect to the Base44 app by API and webhooks, reading each client's agent setup and reporting each finished call with duration, transcript, summary and recording.
- WhatsApp: do not pick a route by default. Run the study in the WhatsApp section below and let the business choose between Meta Cloud API direct, Telnyx WhatsApp, or an open source self-hosted gateway, with the costs and the ban risk stated before the choice.
- Email, files and calendar: one dedicated business Google account — Gmail for client mail, Drive for business files, Google Calendar for bookings.
- Payments: Stripe for invoices, payment links and subscriptions.
- Publishing: Cloudflare, always, for the public site, domain, DNS and HTTPS.
- Brain: Gemini Live for voice and Gemini for text when the business wants the most natural voice; Ollama local and free when the business wants $0 and accepts a more robotic voice.

## Map the needs by business type

- Match the automation to the way the business earns money, not to a fixed template.

- For a service that visits a client site, plan quoting, scheduling, reminders, checklists, proof of work, and invoicing.

- For a service that clients visit, plan booking, confirmation, reminders, no show follow up, and reviews.

- For a business that sells products, plan a catalog, stock or made to order status, delivery or pickup, and payment at checkout.

- For a business that sells to other businesses, plan outreach, a short pitch, a decision maker, a follow up sequence, and a written proposal.

- For a business that works after hours, plan a night or weekend flow that answers, quotes, and books without a person awake.

- Name the one manual task that costs the most time each week and automate that task first.

## Outbound calls to win clients

- Build the outreach list only from sources the user gives you or from public business listings the user asks you to check.

- Verify the published business number before any call and use only that number.

- Ask the user to confirm each business, the reason for the call, and the offer before you place or prepare a call.

- Write a short script with an opening line, two qualifying questions, the offer, and a clear next step such as a visit, a quote, or a call back.

- Keep the script in the language the business uses with its clients and keep it under one minute when read aloud.

- Record the outcome of each call as contacted, interested, not interested, call back later, or wrong number, and stop contacting a business that says no.

- Never run a cold call list as a campaign without a fresh confirmation for each batch.

## Inbound calls and missed calls

- Write a greeting that names the business, asks what the caller needs, and offers a quote, a booking, or a call back.

- Give the voice agent or the person answering the same three qualifying questions from the outbound script, so every lead gets the same treatment.

- Offer a booking or a quote in the first call when the caller already knows the service, the place, and the timing.

- Send a text back within a few minutes when a call is missed, with the business name, a short apology, and a link to book or get a quote.

- Log every inbound lead with the name, the phone number, the service, the place, the date, and the next step.

- Tell the user plainly when live call answering needs an external voice service and a phone number, because Muse does not answer live calls on its own. The voice agent that answers is Pipecat + Gemini Live on the Telnyx number: it presents itself at the start as the business's AI assistant, speaks the caller's language (Spanish or English), uses only the services, prices, zones and hours in the business brief, books or takes a message when it does not know an answer, and never invents a price or takes a payment by phone. After each call it leaves a transcript, a short summary and the minutes used.

- Keep one Telnyx number per use when the business wants personal and business calls separate: a second number costs $1/month more.

## Appointments

- Offer appointments only in the hours and the service area from the business brief, and check the calendar before you offer a time.

- Ask for the service, the place, the date and time, the contact name, and the phone or email for the confirmation.

- Send a confirmation right away with the service, the price or price range, the date and time, the place, and how to change or cancel.

- Send a reminder the day before and a short reminder on the day, in the language the client used.

- Keep a clear rule for changes and cancellations, such as how many hours ahead a client can move a booking without a fee.

- When a worker or a subcontractor does the job, notify that person by text and email with the schedule, the place, the service, and the contact, and update the company calendar at the same time.

## Dedicated business email

- Suggest that the user open a new Gmail account only for the business, with the business name in the address when possible.

- Help the user connect that business Gmail to Muse through the Gmail connector setup flow, and check that Muse can see the new mailbox before you use it.

- Use that business Gmail as the only mailbox for quotes, bookings, invoices, follow ups, and client replies.

- Let Muse read, draft, and reply from the business Gmail, with the user approving each outbound message before it is sent.

- Keep the business Gmail separate from any personal Gmail. Do not read, search, or send from a personal mailbox for business work, and do not mix personal mail into the business mailbox.

- Do not forward personal mail into the business mailbox, and do not copy business mail into a personal mailbox.

- Use the assistant own Muse Mail address only as the assistant contact when the user asks for it, and keep it separate from the business Gmail that receives client mail.

- Name the business in the sender name and the signature, so a client can tell at a glance that the message comes from the business and not from a personal account.

- Use that same business Google account for Google Drive and Google Calendar, so everything stays in one business account: Drive for important business data such as quotes, invoices, proof-of-work photos, checklists, and client files, and Google Calendar for bookings, reminders, and worker schedules.

- Keep Drive and Calendar separate from any personal Google account, just like the mailbox. Do not mix personal files or personal calendar events into the business account.

## Email replies and email follow up

- Use one inbox for new client mail and one template for each common case, such as a new quote, a booking confirmation, a reminder, a follow up, and an invoice.

- For sending mail at volume, offer a free tier or an open source email service first when it covers the business's volume, name its free limits, and only suggest a paid plan when the volume outgrows it.

- Draft every outbound message for the user to approve before you send it, and send nothing without that approval.

- Reply to a new client email the same day when possible, with the service, the price or price range, the next available date, and one clear next step.

- Keep a simple follow up rule for unanswered quotes, such as one reminder after two days and one final reminder after seven days, and then stop.

- Keep each message short, name the service, the price or price range, the date, and the next step, and end with one clear action.

- Never add a client to marketing mail without their consent.

## Text follow up — OpenSMS first

- Send SMS through OpenSMS first: the business Android phone is the gateway, messages go out with the business's own number and plan, and the cost is $0 per message beyond that plan. Keep the phone charging, with mobile data or Wi-Fi on, and with the OpenSMS API key stored only through the secure credential flow, never in the skill, a file or a message. A new key replaces the old one, so check the current key before a send fails.
- Use the Telnyx SMS variant only when the business needs a dedicated business number: Telnyx number $1/month, about $0.008 per message, plus 10DLC registration (brand about $4.50 once, campaign about $10/month). The bridge is the same; only the sending API changes from OpenSMS to Telnyx.
- Use text for short reminders, confirmations, and follow ups, and email for quotes, proposals, and invoices.

- Send a text after a missed call, after a quote, the day before a booking, and after the work is done.

- Keep each text under a few lines, in the language the client used, with the business name and one link or one question.

- Ask for a review or a repeat booking by text after the work is done, only when the client agreed to receive messages.

- Stop texting a person who asks to stop, and record that choice right away.

## Messaging apps and APIs

- Let the user pick the messaging tools the business will use, such as a text provider, an email provider, or WhatsApp, and connect only the tools the user names.

- For SMS, use OpenSMS on an Android phone first, before any paid SMS provider, and explain that it uses the phone's own number and plan at $0 per message. Offer the Telnyx SMS variant only when the business needs a dedicated business number (see the SMS section).

- For WhatsApp, do not default to any provider. Run the WhatsApp study in the next section and record the business's choice, with its cost and its risk, before you connect anything.

- Support both simple one to one messages and bulk messages, and treat them as different flows with different rules.

- Use one to one messages for replies, quotes, bookings, and follow ups with a named client.

- Use bulk messages only for people who agreed to receive them, with a clear sender name, a clear offer, and a way to opt out in the same message.

- Set up a new messaging app or API with the custom connector flow, using the secure credential flow for keys and tokens, and test it with one message to the user before you send it to a client.

- Never store an API key, a token, or a password in the skill, in a file, or in a message.

- Keep a log of what was sent, to whom, when, and through which provider, so the user can check delivery and stop a sequence.

## WhatsApp — study Telnyx vs open source before choosing

- Study the three routes with the business and record the choice before connecting anything. The Meta fee is the same whichever official route is used, so the choice is about the provider fee, the setup work, and the risk — not about Meta's rate.
- Meta's rates (North America, per delivered message, since 1 October 2026): marketing $0.0250, utility $0.0034, authentication $0.0034, service $0.0034 after the first 1,000 service replies free per number per month. Messages the customer sends are always free. Utility templates sent inside an open 24-hour window are billed again since 1 October 2026. Without a payment method on the Meta account, Meta delivers the 1,000 free service replies and then stops.
- Rules no route can skip: only reply freely inside the 24-hour window that opens when the customer writes first; outside the window only with an approved template; never write first to a customer without an approved template; respect opt-out immediately.
- Option A — Meta Cloud API direct (official, no middleman). Cost: $0 subscription, $0 platform fee, only Meta's per-message rates above. Setup: Meta Business account and business verification, a dedicated number that is NOT registered in the WhatsApp app, a permanent access token, a webhook exposed by HTTPS (Cloudflare Tunnel), templates in Meta for utility and marketing messages. Best when the business wants the cheapest official route and can do, or pay for, the webhook and template setup once.
- Option B — Telnyx WhatsApp (official Business Solution Provider). Cost: Meta's rates passed through with no markup, plus Telnyx $0.004 per message, no subscription, no minimum, one invoice. WhatsApp calling on Telnyx is $0.0025/min plus Meta's calling fee on business-initiated calls. Setup: the same Telnyx number the business already uses for voice and SMS, one API and one bill, templates created in Telnyx. Best when the business already runs calls and SMS on Telnyx and wants one number, one API and one invoice for all three channels. Do not use Telnyx's own AI add-on for replies (about $0.01 orchestration per reply plus model cost) — the brain stays Gemini (or Ollama local), Telnyx only carries the messages.
- Option C — Open source self-hosted gateway (unofficial). Projects: Evolution API and WAHA, both open source, run in Docker on the business's own server. Evolution API (built on Baileys) needs Node.js 20+, PostgreSQL or MySQL, Redis recommended, and integrates with Typebot, Chatwoot, n8n and OpenAI; it can also drive Meta's official Cloud API, in which case Meta's fees apply. WAHA needs about 2 CPU and 4 GB RAM even for one session, offers several engines (browser-based WEBJS/WPP or WebSocket NOWEB/GOWS), and its full feature set is free in Core since version 2026.6. Cost: $0 for the software, the server and the maintenance time are the real cost, and there is no Meta per-message fee in unofficial mode. Risk, stated plainly before any choice: these link a normal WhatsApp number as a linked device, like WhatsApp Web; they are not affiliated with Meta, WhatsApp can change its web protocol and break the session, sessions drop and need a QR re-scan, and there is a real risk the number gets banned — especially with bulk or marketing-style sending. Use this route only for a low-volume test, a personal line, or a business that accepts that risk in writing and keeps an official route as fallback. Never present it as the safe business default, and never use it for bulk marketing.
- Recommendation rule: default to an official route — Meta direct for the lowest cost, Telnyx when the business already uses Telnyx for calls and SMS. Choose open source only when the business accepts the ban and maintenance risk and the volume is low. Record the decision, the number used, and the fallback route in the handoff checklist.

## Landing page and chatbot

- Build the landing page only from the business brief the user approved, with services, prices or price ranges, service area, hours, and a way to contact the business.

- Put the main offer at the top, one clear call to action, and a short form that asks only for the name, the contact, the service, the place, and the date.

- Add a simple instant quoter when the price depends on a size, a frequency, or a quantity the client can enter on the page.

- Add a service area section with zones or cities, so a visitor can see at a glance whether the business covers their place.

- Add a chatbot that answers only from the landing page content and the business brief, and hands off to a person when it does not know the answer. Build that chatbot in Base44 when the business already has a Base44 app, or when the business wants a full app with it: paste a Base44 prompt that creates the landing page, the web chatbot, the client portal (login, appointments, invoices, status) and the admin panel in one app, with Stripe for billing. Reuse the Base44 chatbot the business already created instead of building a second chatbot somewhere else — one chatbot, one set of answers, one lead log.
- Give the chatbot the same qualifying questions as the phone script, so a web lead and a phone lead carry the same detail. The Base44 chatbot and the Telnyx + Gemini voice agent share the same business brief, the same prices and the same qualifying questions, so a client gets the same answer on the web, on WhatsApp and on the phone.
- Base44 builds the app, the panels and the chatbot. It does not make the live phone calls: Pipecat + Gemini Live + Telnyx run behind the Base44 app and connect to it by API and webhooks, reading each client's agent setup (greeting, services, prices, hours, instructions) and reporting each finished call with duration, transcript, summary and recording, deducting the minutes from that client's balance. Leave those API and webhook connection points in the Base44 prompt from the start.
- Offer a local, self-hosted chatbot option when the business prefers it over the Base44 app, such as AnythingLLM with Ollama running locally, answering only from the landing page content and the business brief, and handing off to a person when it does not know the answer. Use this instead of Base44 only when the business wants no hosted app and will maintain the local server itself.

- Make the page work on a phone first, load fast, and show a phone number or a booking link without scrolling through long text.

- Build the page as a static web artifact first, check it in the preview, and fix broken links and missing prices before you publish it.

## Client portal and proof of work

- Offer a simple client view where a client can see upcoming appointments, past invoices, and the status of a request.

- Let a client ask for an extra service, move a booking, or leave a rating from that same view when the business wants it.

- Ask the worker to send proof of work after the job, such as a photo or a short checklist, and attach it to the booking record.

- Use that proof to close the job, trigger the invoice, and ask for a review in the same flow.

- Offer recurring bookings for repeat services, such as weekly or monthly, with the same confirmation and reminder flow each time.

## Workers and subcontractors

- When the business works with workers or subcontractors paid per job, keep a simple directory by city and zone, with each worker's services, zones, hours, and tools.

- Let each worker choose their own schedule, zones, and tools. Do not impose a fixed schedule, uniform, or supplies on a subcontractor unless the business has checked that it still fits an independent-contractor arrangement.

- Assign a job to one worker, notify that worker by text and email with the schedule, place, service, and client contact, and update the company calendar at the same time.

- Record the client payment, the commission or fee, and the worker payment as three separate lines, and pay the worker only after the client payment is confirmed.

- Let the worker confirm the job, send proof of work, and report a problem from the same notification, so the owner does not have to chase them.

## Contact options on the landing page

- Offer more than the chatbot on the landing page: a short email form, a WhatsApp button, and a phone number or booking link, so a visitor can reach the business the way they prefer.

- Send form messages to the dedicated business Gmail, so Muse can read, draft, and reply to them with the user's approval.

- Offer a local, self-hosted chatbot option when the business prefers it, such as AnythingLLM with Ollama running locally, answering only from the landing page content and the business brief, and handing off to a person when it does not know the answer.

## Payments with Stripe

- Use Stripe as the payment tool for this skill, for invoices, payment links, and card payments.

- Ask how the business wants to get paid, such as card online, card on site, bank transfer, or invoice, and in which currency.

- Create a Stripe invoice or a payment link only after the user approves the amount, the service, and the due date.

- Send a payment reminder before the due date and one reminder after it passes, and stop once the payment is recorded.

- Show the Stripe fee and the payout timing in plain numbers before the user picks a payment method.

- Ask the user to connect the Stripe account through its secure setup flow before you create an invoice or a payment link.

- Never store a card number, a bank password, or a Stripe key in the skill, in a file, or in a message.

- When the business pays a worker or a subcontractor per job, record the client payment, the commission or fee, and the worker payment as three separate lines, and pay the worker only after the client payment is confirmed.

## Publish and share with Cloudflare

- Publish the finished landing page on Cloudflare, always. Do not offer Netlify or GitHub Pages as the host.

- Use Cloudflare to handle everything for the public site: hosting the static page, the custom domain and DNS, HTTPS, caching, and protection, so the business has one place for the whole site.

- Use Cloudflare Pages for the static landing page, or Cloudflare Workers when the page needs a small server step such as a contact form that sends mail, and Cloudflare Tunnel when a local service needs a safe public address.

- Export the finished landing page as a single HTML file when the user asks for a portable copy, then deploy that file to Cloudflare and test the public link on a phone.

- Keep the source files in the workspace so the user can edit the page and redeploy it later on Cloudflare.

- Tell the user that a public link shows the page to anyone with the link, and remove prices or contact details they do not want public before you publish.

## Handoff checklist

- Give the user a one page checklist with the business brief, the scripts, the templates, the chatbot answers, the Stripe choice, and the public page link.

- Mark each item as ready, waiting on the user, or needs a connection, such as a dedicated business Gmail, a phone number, a Stripe account, a messaging API, a Cloudflare account, or a domain.

- Do not mark a step as done when only the draft exists. A step is done when the user has approved it and it works in a live test.

- Save the checklist beside the skill output so the next conversation can continue from it without asking the same questions again.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading and sending client mail with approval.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for bookings, reminders, and availability checks.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for business files in the same business Google account, such as quotes, invoices, proof-of-work photos, and checklists.

- [Stripe](/opt/hatch/connectors/stripe/CONNECTOR.md) for invoices, payment links, and payouts.

- [Telnyx](https://telnyx.com/) for the phone number and the voice, SMS and WhatsApp line: number $1/month, voice about $0.007/min, SMS about $0.008/msg with a dedicated number, WhatsApp $0.004/msg plus Meta's rates. Use the Telnyx API for calls, SMS and WhatsApp; do not use Telnyx's own AI add-on as the brain.

- [Gemini](https://aistudio.google.com/) for the brain and the voice: Gemini Live for calls (about $0.023/min, the most natural voice), Gemini for text replies on SMS, WhatsApp and the chatbot. Keep the API key only in the secure credential flow, never in the skill, a file or a message.

- [Pipecat](https://github.com/pipecat-ai/pipecat) — open source framework that connects a Telnyx call to Gemini Live. Runs on the business's own server or computer.

- [OpenSMS](https://github.com/daslearning-org/OpenSMS) — open source SMS gateway on an Android phone, $0 per message beyond the phone plan.

- [Base44](https://base44.com/) for the web app: landing page, web chatbot, client portal and admin panel, built from a prompt, with Stripe billing and API/webhook points for the Pipecat voice server.

- [ElevenLabs](/workspace/custom-connectors/custom.elevenlabs/CONNECTOR.md) only if the user asks for it by name as an alternative voice; it is not the default voice in this skill.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Cloudflare](https://www.cloudflare.com/) for publishing and managing the whole public site: Pages for the static landing page, Workers for small server steps such as a contact form, Tunnel for a safe public address, plus domain, DNS, HTTPS, caching, and protection. Carry the exported HTML file into the task and verify the public link loads on a phone.

- [Stripe](https://stripe.com/) for invoices, payment links, and payouts. Carry the approved amount, currency, and due date into the task and verify the link before you send it to a client.

- [Telnyx](https://telnyx.com/) for numbers, voice, SMS and WhatsApp on one account and one invoice. WhatsApp pricing: [Telnyx WhatsApp pricing](https://telnyx.com/pricing/whatsapp).

- [Pipecat](https://github.com/pipecat-ai/pipecat) for the open source voice-agent server that connects Telnyx to Gemini Live.

- [OpenSMS](https://github.com/daslearning-org/OpenSMS) for the open source SMS gateway on Android.

- [Base44](https://base44.com/) for the app with the landing page, chatbot, client portal and admin panel.

## Alternatives for better results

- Start with one service, one area, and one offer, and expand only after the first ten leads go through the full flow.

- Offer a simple price range on the page when an exact price needs a visit or a measurement, and give the exact price in the quote.

- Use WhatsApp or text as the main follow up channel when the business clients answer there faster than email.
