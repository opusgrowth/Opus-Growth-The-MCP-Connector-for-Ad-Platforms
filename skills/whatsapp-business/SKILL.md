---
name: whatsapp-business
description: WhatsApp Business with Opus Growth - connected numbers with quality and messaging limits, customer chats and the 24-hour reply window, reading messages and opening photos, replying with text, media, location, reactions or buttons, sending approved templates, creating, editing and deleting message templates, the business profile, and messaging, cost and template analytics. Use for any WhatsApp question or message.
---

# WhatsApp Business

Follow the `opus-growth` skill for approvals. Every WhatsApp operation that sends or changes
something has `confirm`: it previews first (confirm=false) and sends or applies only after the user
approves it (confirm=true). A sent message cannot be taken back, so show the exact text, recipient
and sending number before confirming, and never send to a list of people in one go without the
user approving each message or the template and the list.

WhatsApp Business is its own connection, separate from Meta Ads. The AI works only with the
numbers the user selected; another number returns `account_not_authorized`.

## Find the number

`list_whatsapp_numbers` lists the selected numbers with their WhatsApp account, verified display
name and its review status, quality rating (GREEN, YELLOW, RED), messaging limit and throughput,
and whether the number is the WhatsApp Business app number (it keeps working on the phone).
Every other operation takes `phone_number_id`; leave it empty when one number is selected. Not
connected yet: `connect_whatsapp` returns a one-time link to Meta's WhatsApp signup window.

## Read chats

- `list_whatsapp_conversations` lists chats newest first with unread counts, the last message and
  `service_window` (open or closed, and until when). `unread_only=true` for "what needs an answer".
- `get_whatsapp_messages` reads one chat (`wa_id` from the list): direction (in = from the customer,
  out = from the business), source (customer, api = sent through Opus Growth, app = sent from the
  WhatsApp Business app), text, delivery status and failure reason. `older_before` pages back.
- Chats are recorded from the moment the number was connected. A WhatsApp Business app number also
  brings the recent history the user agreed to share; chats are kept for 90 days. Say so when the
  user asks about older messages instead of saying there were none.
- `get_whatsapp_media` opens a photo the customer sent so you can see it; a PDF comes back as a private 24-hour download link to the original, and `full_resolution=true` on a photo gives its original size, DPI and a download link for print checks. Other files are described.
  Meta keeps incoming media for 7 days.
- `mark_whatsapp_read` marks a chat as read; the customer then sees blue ticks, so do it only when
  the user wants that.

## Reply and send

- The 24-hour rule: a free-form message (`send_whatsapp_message`) is delivered only within 24 hours
  of the customer's last message. Outside that window, or to start a conversation, only an approved
  template can be sent (`send_whatsapp_template`). Check `service_window` before drafting a reply.
- `send_whatsapp_message` kinds: text (up to 4096 characters), image, video, audio, document or
  sticker (a public https link, the file itself, or a media id from the chat), location, reaction
  (an emoji on a message), and buttons (up to three quick replies). `reply_to` quotes a message.
- `send_whatsapp_template` needs an APPROVED template in the same language; `body_params` fill
  {{1}}, {{2}} in order. The preview shows the filled text. Marketing templates go only to people
  who agreed to receive them.
- Fees: Meta bills message fees directly to the business. Since 1 October 2026 replies are charged
  too beyond each number's monthly free tier, and without a payment method in WhatsApp Manager Meta
  does not deliver them. When Meta refuses a message, the error's `hint` says which rule stopped it
  (closed window, payment problem, recipient not on WhatsApp, throughput); pass the hint on.
- Write replies in the language the customer wrote in, short and in the business's own voice. Do not
  promise anything the user has not confirmed (prices, delivery dates, refunds).

## Templates

- `list_whatsapp_templates` shows name, language, category, status (APPROVED, PENDING, REJECTED,
  PAUSED, DISABLED), the rejection reason and components.
- `create_whatsapp_template`: name in lowercase letters, digits and underscores; category MARKETING
  (offers, announcements), UTILITY (order, booking, account updates) or AUTHENTICATION (one-time
  codes); body up to 1024 characters with {{1}}, {{2}} and a sample value for each in
  `body_examples`. Meta reviews it, usually within minutes and at most 24 hours, and may approve a
  UTILITY template as MARKETING.
- `update_whatsapp_template` replaces all components (give the whole new template). An approved
  template can be edited once in 24 hours and 10 times in 30 days, and its category cannot change.
- `delete_whatsapp_template` is permanent; the name of a deleted approved template is blocked for
  30 days.

## Business profile and analytics

- `get_whatsapp_business_profile` and `update_whatsapp_business_profile` (about up to 139
  characters, address, description, email, up to two websites, industry). The display name is
  changed in WhatsApp Manager.
- `get_whatsapp_analytics`: kind=messages (sent and delivered), kind=pricing (billable messages
  and cost by category, up to a year back) or kind=templates (sent, delivered, read and clicked per
  template, up to 90 days back). Dates are YYYY-MM-DD.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
