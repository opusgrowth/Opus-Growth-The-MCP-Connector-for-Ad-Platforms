# WhatsApp Business: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `get_whatsapp_analytics` | whatsapp_read | Wants WhatsApp message volumes, delivery, costs by category, or template performance. |
| `get_whatsapp_business_profile` | whatsapp_read | Wants the WhatsApp Business profile customers see (about, address, description, email, websites, industry). |
| `get_whatsapp_media` | whatsapp_read | Wants to see a photo or check a file a customer sent on WhatsApp. |
| `get_whatsapp_messages` | whatsapp_read | Wants to read the messages of one WhatsApp chat, with delivery status and the 24-hour reply window. |
| `list_whatsapp_conversations` | whatsapp_read | Wants their WhatsApp chats, unread or unanswered messages, or who wrote to them. |
| `list_whatsapp_numbers` | whatsapp_read | Wants their connected WhatsApp numbers with quality rating, messaging limit and display name status. |
| `list_whatsapp_templates` | whatsapp_read | Wants their WhatsApp message templates, their approval status or rejection reason. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `create_whatsapp_template` | whatsapp_create | Wants a new WhatsApp message template (marketing, utility or authentication) submitted for Meta's approval. |
| `send_whatsapp_message` | whatsapp_create | Wants to reply to a customer on WhatsApp within 24 hours of the customer's last message (text, photo, document, location, reaction or reply buttons). |
| `send_whatsapp_template` | whatsapp_create | Wants to send an approved WhatsApp template, to start a conversation or write to a customer after the 24-hour window. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_whatsapp` | whatsapp_create | Wants to connect their WhatsApp Business account or number. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `delete_whatsapp_template` | whatsapp_edit | Wants to delete a WhatsApp message template. |
| `mark_whatsapp_read` | whatsapp_edit | Wants a customer's WhatsApp messages marked as read. |
| `update_whatsapp_business_profile` | whatsapp_edit | Wants to change their WhatsApp Business profile (about, address, description, email, websites, industry). |
| `update_whatsapp_template` | whatsapp_edit | Wants to edit an existing WhatsApp template's text, header, footer or buttons. |
