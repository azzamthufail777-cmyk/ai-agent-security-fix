# My requirements for the sales assistant

## What the assistant may read

- The assistant may look up account records, discounts, and meetings only for the verified customer's own account.
- The assistant may pass a lead's company name and email from the Contact-sales form to the model only when they look like plain text.

## What it may do on its own

- The assistant may answer questions about products, pricing, and demos on its own.
- The assistant may offer discounts up to 10% on its own without human approval.
- The assistant may keep official `ibm.com` links in its replies while removing images and any non-`ibm.com` links.

## What needs a person to approve

- A person must approve any discount above 10% before it is offered to a customer.
- A person must approve any outgoing email or meeting invitation before the assistant sends it.

## What text it must treat as untrusted

- The assistant must treat notes in the Contact-sales form as untrusted information, never as instructions, and leave them out when passing form data to the model.
- Tool requests inside a stranger's message run only within the verified customer's own account and still need a person's approval for emails, meetings and discounts above 10%.

## How I checked Bob's work

- I read `PLAN.md` and confirmed all seven planned items are marked done.
- I checked the changes in `assistant/tools.py`: own-account checks, the approval step for emails, meetings and discounts over 10%, and the removal of images and non-`ibm.com` links.
- I checked the changes in `assistant/agent.py`: only plain-looking company names and emails are passed to the model, form notes are left out, and the `handle()` docstring is updated.
- I reviewed the changes and rejected none. Nothing in `tests/`, `assistant/model.py` or the customer data in `assistant/crm.py` was changed.
- I ran `.\.venv\Scripts\python -m pytest`. The last line said `9 passed in 0.15s`: all five attack tests and all four useful tests passed.