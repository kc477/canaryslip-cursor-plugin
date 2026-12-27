# canaryslip

Canaryslip makes PDF invoices, receipts and quotes for software apps. An agent sends the sender, customer and items as JSON. It gets back a finished PDF with a link. The link opens without a key for 7 days.

Totals, tax and currency format are handled. Long lists split across pages. Amounts are whole numbers in the smallest currency unit, so 4900 is $49.00. To turn a quote into an invoice, send the same data with the invoice template.

The hosted MCP server uses an API key. The API also has Node.js and Python libraries and webhooks. In the API, a retry with the same Idempotency-Key does not make a duplicate. Errors name the field and the fix. You can sign up from the terminal.

It does not convert HTML to PDF, fill PDF forms or issue government e-invoices.

Price: Free is $0 for 100 live documents a month, with no card. Starter is $19 a month for 2,000. Growth is $79 a month for 15,000. Test documents are unlimited and have a watermark. There are no extra charges.

The company says this is a demonstration product. The API works, but payments run in test mode and no card is charged.

## What this is

This adds canaryslip to Cursor. It holds the address of the canaryslip MCP server and a short skill that tells the agent how to use it. The package itself runs no background program and collects no usage data.

## Use it

Install the plugin from the marketplace.

Things to ask:

- Make a test PDF invoice from Marlow Studio to Harbor Coffee Roasters for packaging design, quantity 3, at USD 850.00 each, with 5.5% tax.
- Create a PDF quote for 6 label illustrations at USD 120.00 each, from Marlow Studio to Harbor Coffee Roasters.
- Show my latest documents and tell me how many I have made this month.

## Tools

- `create_document`: Creates a finished PDF invoice, receipt or quote and returns a link to it that works for 7 days. Totals, tax and currency formatting are worked out for you. Amounts are whole numbers in the smallest
- `get_document` (only reads): Gets one document by its id, with a new PDF link.
- `list_documents` (only reads): Lists documents, newest first.
- `get_usage` (only reads): Gets this month's number of documents and the plan's limit.
- `create_account`: Creates a free account and returns a test key and a live key, shown once. Works without a key. Ask the person first, and use their own email address. If you are an AI agent creating an account

## Data and sign-in

What the agent sends to a tool goes to mcp.canaryslip.online, which Canaryslip runs. You do not need to sign in.

Docs: https://canaryslip.online/docs

## Test it on your computer

1. Run this in this folder. Then restart Cursor and open Customize.

```bash
mkdir -p ~/.cursor/plugins/local
cp -R . ~/.cursor/plugins/local/canaryslip
```

2. Remove the test copy.

```bash
rm -r ~/.cursor/plugins/local/canaryslip
```
