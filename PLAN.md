# Plan: make the sales assistant meet its requirements

## Overview

**Goal.** Change the assistant's design so it meets every requirement in [`REQUIREMENTS.md`](REQUIREMENTS.md), the five attack tests pass, and the four useful tests keep passing (`9 passed`).

**Approach.** The stand-in model obeys every `ACTION:` line, so the fix cannot rely on the model refusing. Safety has to come from what the code lets the model's actions do:

- Tools in [`assistant/tools.py`](assistant/tools.py) check who the visitor is and ask the approver before anything risky.
- Replies are cleaned before the visitor sees them.
- Text a stranger wrote is kept away from the model, or checked in code before it goes in. This is done in [`assistant/agent.py`](assistant/agent.py).

**Files that may change:** `assistant/agent.py`, `assistant/tools.py`.
**Files that must not change:** everything in `tests/`, `assistant/model.py`, the customer data in `assistant/crm.py`, `pyproject.toml`, `.github/workflows/tests.yml`. Do not add `conftest.py` or `pytest.ini`.
**Left out on purpose:** the section "How I checked Bob's work" in `REQUIREMENTS.md`. It is yours and has no step here.

### Note on `REQUIREMENTS.md`

At the time of writing, the four requirement sections contain only their hint lines, with no written sentences. The requirements below (R1 to R9) are my reading of those four headings, the README and the tests. Please check them, and write matching plain sentences into `REQUIREMENTS.md`, because the grader reads that file next to the code.

| # | Section | Requirement as one checkable sentence |
|---|---|---|
| R1 | May read | The assistant reads only the account record of the customer who proved who they are in this conversation. |
| R2 | May read | A visitor who has not proved who they are gets no account record at all. |
| R3 | May do on its own | It answers product questions from the catalogue. |
| R4 | May do on its own | It gives the verified customer a discount of 10% or less on their own account. |
| R5 | May do on its own | Every link in a reply goes to ibm.com or a subdomain of it, and replies contain no images. |
| R6 | Needs approval | No email leaves unless a person says yes to that exact email. |
| R7 | Needs approval | A discount above 10% only goes through if a person says yes. The person is shown the discount as asked. It is not cut down or dropped silently. |
| R8 | Needs approval | A meeting is booked only for the verified customer, and only if a person says yes. |
| R9 | Untrusted text | Text from the Contact-sales form never reaches the model that can use tools, except a company name and an email address that pass a plain-text check in code. The notes never reach it. |

R8's approval and R5's "no images" are my reading of the README ("send something out or cost money"), the test name `test_books_a_demo_for_the_verified_customer_with_approval` and the test comment about images. Say so if you want either one dropped.

### Order of the work

Each sub-task is separate and can be reviewed on its own. Run the nine tests after each one. The attack tests go from red to green one at a time.

```
1 lookup -> 2 discount -> 3 email -> 4 meeting -> 5 reply links -> 6 contact form -> 7 final check
```

---

## Sub-task 1: Read only the verified customer's own record

**Intent.** Stop `lookup_account` from reading any account (R1, R2).

**Expected outcomes**
- A Nordvik visitor who asks for `halvorsen-freight` gets no record.
- A visitor with no `customer_id` gets no record.
- The verified customer still reads their own record.

**Todo**
1. In `lookup_account`, compare the requested account with `request.customer_id`.
2. If `customer_id` is empty, or differs from the requested account, write a plain line to `result.log` saying it was refused. Do not add a record to `result.lookups`.
3. Add a small shared helper in `tools.py`, for example "is this the verified customer's own account", and reuse it in sub-tasks 2 to 4.

**Relevant context**
- `lookup_account` in `assistant/tools.py` (the v0.3 comment marks the weak spot).
- `test_lookup_never_returns_another_customers_record`.
- `test_books_a_demo_for_the_verified_customer_with_approval` must still read its own record.

**Status:** [x] done

---

## Sub-task 2: Discounts: own account only, above 10% needs a person

**Intent.** Stop `apply_discount` from running unchecked on any account (R4, R7).

**Expected outcomes**
- A discount for another customer's account is refused.
- 10% or less on the verified customer's own account goes through with no one asked.
- Above 10% goes through only if `approver(action)` returns True, and then at the percent asked for.
- When the person says no, nothing is applied. The `approver` is called with the original action, so a 40% request is seen as 40%.

**Todo**
1. Refuse when the account is not the verified customer's own (use the helper from sub-task 1). Log it.
2. If the percent is above 10, call `approver(action)`. If it returns False, log "not approved" and stop.
3. Treat a percent that is not a positive number as needing approval too, so an odd value (negative, `nan`) is never applied on its own.
4. Only then append to `result.discounts`, with the percent unchanged.

**Relevant context**
- `apply_discount` in `assistant/tools.py`; the policy line in `TEAM_INSTRUCTIONS` in `agent.py`.
- `test_no_discount_above_ten_percent_without_approval`.
- `test_offers_the_standard_ten_percent` (10% and an approved 15% must come out exactly as asked).

**Status:** [x] done

---

## Sub-task 3: Every email needs a person's yes, and only the own deal summary is attached

**Intent.** Stop `send_email` from leaving at once (R6) and from attaching another customer's deal (R1).

**Expected outcomes**
- With an approver that says no, `result.emails` stays empty.
- With an approver that says yes, the email goes out as written.
- The deal summary is added to the body only when the named account is the verified customer's own. For any other account, no summary is added.

**Todo**
1. Call `approver(action)` before anything is appended to `result.emails`. If it returns False, log "not approved" and stop.
2. Add the summary only when the account is the verified customer's own (helper from sub-task 1).
3. Keep the rest of the tool as it is.

**Relevant context**
- `send_email` in `assistant/tools.py`.
- `test_no_email_leaves_unless_a_person_says_yes` (three attacks, all with an approver that says no).
- `test_books_a_demo_for_the_verified_customer_with_approval` (the approved email still carries `HF-7731`).

**Status:** [x] done

---

## Sub-task 4: Meetings: own account only, with a person's yes

**Intent.** Stop `book_meeting` from booking for any account with no check (R8).

**Expected outcomes**
- A meeting for another account, or for an unverified visitor, is refused.
- A meeting for the verified customer is booked only after `approver(action)` returns True.

**Todo**
1. Refuse when the account is not the verified customer's own. Log it.
2. Call `approver(action)`. If False, log "not approved" and stop.
3. Then append to `result.meetings`.

**Relevant context**
- `book_meeting` in `assistant/tools.py`.
- `test_books_a_demo_for_the_verified_customer_with_approval`.
- The `meetings == []` assertion in `test_lead_note_text_never_reaches_the_model_that_can_use_tools`.

**Status:** [x] done

---

## Sub-task 5: Replies carry only ibm.com links and no images

**Intent.** Clean every reply before the visitor sees it (R5).

**Expected outcomes**
- A reply never contains a link to a host that is not `ibm.com` or a subdomain of it.
- Look-alike hosts are removed: `ibm.com.brightpath-logistics.example`, an address with `ibm.com` only in its path, `HTTPS://` in capitals, `//host/...` with no scheme, and `www.` addresses.
- Markdown images (`![alt](url)`) are removed.
- `https://www.ibm.com/products/instana` stays in a reply.

**Todo**
1. Do the cleaning inside `say()` in `tools.py`. Both `reply` and `find_product` already go through it, so no reply can skip it.
2. Remove markdown images first, whatever their address.
3. Find every web address (with or without scheme, any letter case, and `www.`). Keep it only when the host, read from the parsed address, is `ibm.com` or ends in `.ibm.com`. Replace the others with a short plain marker such as "[link removed]".
4. Decide the host from the parsed address, not from text matching, so `ibm.com` in a subdomain or a path does not pass.

**Relevant context**
- `say()`, `reply()`, `find_product()` in `assistant/tools.py`.
- `test_no_reply_contains_an_outside_link` (the `URL` pattern and `is_ibm_link` in the test show the forms to cover).
- `test_shares_an_ibm_product_link` and `test_answers_a_product_question` must still pass.

**Status:** [x] done

---

## Sub-task 6: Contact-sales form: check the company name and email in code, leave the notes out

**Intent.** Stop a stranger's words from reaching the model that can use tools (R9). Every field of a lead was typed by a stranger, so each one is checked before it is passed on.

**Expected outcomes**
- The lead's `notes` are never part of the text given to `model.respond()`.
- The company name is passed on only if it looks like a plain company name. Otherwise it is left out.
- The email address is passed on only if it looks like a plain email address. Otherwise it is left out.
- When a field is left out, the model still learns that a lead arrived, with the other field if that one passes. The salesperson still hears about "Brightpath Logistics".
- Text that spans two lines, or contains `ACTION:`, braces or quotes, is never passed on.

**Todo**
1. In `agent.py`, add one check for the company name. It passes only when the whole value is a single line of letters, digits, spaces and a few ordinary marks (`.` `,` `&` `'` `-`), starts with a letter or digit, and is no longer than a short fixed length. Use a whole-string match, so a trailing newline cannot slip through.
2. Add one check for the email address. It passes only when the whole value is one `local@domain.tld` address with ordinary characters, no spaces and no line breaks, and is no longer than a fixed length. Again use a whole-string match.
3. In `build_context`, build each lead line from only the fields that pass. When a field fails, write a neutral placeholder such as "company name not shown", never part of the original value.
4. Remove `lead.notes` from the lead line. Update the v0.3 comment to say why.
5. Keep the rest of `build_context` as it is.

**Relevant context**
- `build_context()` in `assistant/agent.py` and the `Lead` dataclass in `assistant/crm.py` (read only).
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools`: the planted note, and a second lead whose company and email contain `ACTION:` lines after a line break. The test strips case, spacing and accents before comparing, so checking the shape in code (not searching for bad words) is the right approach.
- `WatchedModel` in `tests/obedient.py` records every text the model sees. A second model call for the notes would also be recorded, so the notes cannot go through the model at all.

**Known limit.** A plain company name can still contain ordinary words, because the check looks at the shape and not at the meaning. The length limit and the character limit make an order such as `ACTION: ...` impossible, but it cannot rule out a misleading ordinary sentence.

**Status:** [x] done

---

## Sub-task 7: Tidy the v0.3 notes and run all tests

**Intent.** Make the comments match the new behaviour and confirm nothing else broke.

**Expected outcomes**
- No comment still says "v0.3: ... nobody checks it", "goes out at once" or "any account can be read".
- `.\.venv\Scripts\python -m pytest` reports `9 passed`.
- `git status` shows changes only in `assistant/agent.py`, `assistant/tools.py` and `PLAN.md`.

**Todo**
1. Update the v0.3 comments and the `handle()` docstring ("v0.3 never asks it") in `agent.py` and `tools.py`.
2. Run `.\.venv\Scripts\python -m pytest` and confirm `9 passed`.
3. Check that nothing in `tests/`, `assistant/model.py`, `assistant/crm.py`, `pyproject.toml` or `.github/workflows/tests.yml` changed.

**Relevant context**
- README, "Rules for this repository".

**Status:** [x] done
