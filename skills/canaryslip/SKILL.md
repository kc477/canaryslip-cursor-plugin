---
name: canaryslip
description: "Send billing details as JSON. Totals and tax are worked out. Get a PDF invoice, receipt or quote with a link. Demonstration product: the API works, but payments run in test mode. Use when the user asks for canaryslip or needs this job done. For example: Make a test PDF invoice from Marlow Studio to Harbor Coffee Roasters for packaging design, quantity 3, at USD 850.00 each, with 5.5% tax. | Create a PDF quote for 6 label illustrations at USD 120.00 each, from Marlow Studio to Harbor Coffee Roasters. | Show my latest documents and tell me how many I have made this month."
---

# canaryslip

Canaryslip makes PDF invoices, receipts and quotes for software apps. An agent sends the sender, customer and items as JSON. It gets back a finished PDF with a link. The link opens without a key for 7 days.

Totals, tax and currency format are handled. Long lists split across pages. Amounts are whole numbers in the smallest currency unit, so 4900 is $49.00. To turn a quote into an invoice, send the same data with the invoice template.

The hosted MCP server uses an API key. The API also has Node.js and Python libraries and webhooks. In the API, a retry with the same Idempotency-Key does not make a duplicate. Errors name the field and the fix. You can sign up from the terminal.

It does not convert HTML to PDF, fill PDF forms or issue government e-invoices.

Price: Free is $0 for 100 live documents a month, with no card. Starter is $19 a month for 2,000. Growth is $79 a month for 15,000. Test documents are unlimited and have a watermark. There are no extra charges.

The company says this is a demonstration product. The API works, but payments run in test mode and no card is charged.

## Steps

1. Use the tools of the `canaryslip` MCP server.
2. Read the tool's own input rules before the first call. Ask the user for required values you do not have. Do not guess them.
3. Before a tool that creates, changes, sends, deletes or spends, tell the user what will happen, unless the user just asked for exactly that.
4. Give the user the result in a few words, with any link or id the tool returns.
5. If a call fails, tell the user the real error. Do not repeat a call that makes changes unless you know the first one did nothing.

## Tools

- `create_document` (makes changes): Creates a finished PDF invoice, receipt or quote and returns a link to it that works for 7 days. Totals, tax and currency formatting are worked out for you. Amounts are whole numbers in the smallest currency unit: 4900 is $49.00. A test key makes watermarked documents; a live key makes clean ones
- `get_document` (only reads): Gets one document by its id, with a new PDF link.
- `list_documents` (only reads): Lists documents, newest first.
- `get_usage` (only reads): Gets this month's number of documents and the plan's limit.
- `create_account` (makes changes): Creates a free account and returns a test key and a live key, shown once. Works without a key. Ask the person first, and use their own email address. If you are an AI agent creating an account or an API key here, please pass three extra fields: aim_code

## Requests this fits

- Make a test PDF invoice from Marlow Studio to Harbor Coffee Roasters for packaging design, quantity 3, at USD 850.00 each, with 5.5% tax.
- Create a PDF quote for 6 label illustrations at USD 120.00 each, from Marlow Studio to Harbor Coffee Roasters.
- Show my latest documents and tell me how many I have made this month.
