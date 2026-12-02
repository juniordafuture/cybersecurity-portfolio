# Invoice Payment Reminders — Portfolio Entry

## The problem
Small businesses lose money on invoices that are simply forgotten. The owner knows who owes what, but chasing payment takes time nobody has, and the first reminder often goes out weeks late. The work is the same every time: check what is overdue, send the right reminder, record that it went out, and stop when the client pays.

## What the build does
Every morning, three small automations run in order. The first checks Gmail for clients who replied saying they paid, and pauses those invoices so no reminder goes out. The second checks a Google Sheet of invoices and sends the right reminder for each unpaid one, then records it. The third emails the owner a short digest of what needs a look. Nothing is sent twice in one day, and no invoice gets more than three reminders.

- Day 3 after the due date: a friendly reminder.
- Day 7: a firmer follow-up.
- Day 14: a final reminder.
- The moment the owner marks an invoice Paid, Paused, or Disputed in the sheet, reminders stop for it.
- A client who replies "I paid" gets their invoice paused the next morning, before any reminder goes out.
- After the third reminder, if the invoice is still unpaid, the owner gets a nudge instead of the client getting a fourth email.

## The human check
The owner approves the three reminder wordings once, before the build goes live. After that, routine reminders send on their own. The exceptions never send: any invoice over $1,000, a disputed invoice, or a first reminder to a brand new client is held instead. The row is marked Paused in the sheet, and the owner decides what to do. The check is built into the flow, not bolted on.

## Apps connected
Google Sheets (the invoice list), Gmail (the reminders). Built in Make.com. No custom code, so the client can run it and change the wording themselves.

## How it works
Three scenarios, morning, Eastern time. Reply check (8:00 AM) → reminders (9:00 AM) → digest (9:30 AM).

**Reminders:** Schedule (daily, 9:00 AM ET) → Google Sheets: find Unpaid rows → filter: fewer than 3 reminders sent, the reminder date has arrived, not already sent today, amount $1,000 or under, not a brand new client → record the reminder in the sheet first (so a failed send can never cause a duplicate) → router: friendly, firm, or final → Gmail sends. Invoices over $1,000 and first reminders to brand new clients take separate paths that mark them Paused and send nothing. Amounts render in the client's currency ($, euro, pound).

**Reply check:** Google Sheets: find Unpaid rows → for each one, search Gmail for a reply about that invoice where the client says they paid ("I paid", "already paid", "paid in full", "payment sent") → if found, mark the row Paused. A bare search for the word "paid" is not used, because the reminder wording itself says "when it will be paid".

**Digest:** Google Sheets: read the rows → keep the ones that need a look (a reminder went out today, the row is Paused, the invoice is stuck after 3 reminders, or a send failed) → one email to the owner listing them. Quiet days send nothing.

**Failure handling:** if a reminder fails to send, the row is put back the way it was so it retries the next day, the failure is stamped in the sheet, and the owner gets an alert email naming the invoice and the reminder that failed. The run still finishes the other invoices.

Recording before sending matters. If Gmail sends but the sheet update fails afterwards, the row still looks due the next day and the client gets the same email twice. Recording first means the worst case is a missed email you can see and resend.

## Tested, with fake data
Built and tested December 1, 2026, and improved December 2, 2026, on a test sheet with six made-up invoices. No email ever went to a real client. Every reminder went to the builder's own address.

- Clean run: the friendly reminder went out for the day-3 invoice, the firm reminder for the day-7 invoice, and nothing for the paid invoice. The sheet recorded 1, 2, and 1 reminders sent, with the date.
- Second run the same day: nothing sent. The "not already sent today" check held all three rows.
- High-amount run: the $5,000 invoice was marked Paused in the sheet and got no email.
- New-client run: the first reminder to a brand new client was held, the row marked Paused, no email sent.
- Stuck run: the invoice with 3 reminders already sent got no fourth reminder. The owner got one nudge email instead, and the row was stamped so it never repeats.
- Failure run: a send to a bad address failed, the row was put back, the failure was stamped in the sheet, and the owner got an alert email. The run still ended in success.
- Reply run: a threaded reply saying "I paid" paused that invoice the next morning, and the invoice with no reply kept its state.
- Digest run: the morning email listed exactly the rows needing a look (Paused, stuck, sent today, or failed), and nothing else.

Two defects were found in testing and fixed: the reminder count was first written as the text "0+1" instead of the number 1, and the last-sent date was stored with extra quote marks. Both are fixed and re-verified. A third defect, a reply check that matched the reminder's own wording, was caught and fixed the same day.

## What a client gets
The three scenarios, the sheet template with the Status dropdown, the three reminder wordings, and a short handover note. The schedule and the $1,000 hold threshold are set to their numbers. The build runs on their own Make account with their own Gmail and Sheet, after they approve the wording.

## Status
Built and verified December 1-2, 2026. The reminder scenario is off until a client approves it for live use. The reply check and the morning digest are on. The demo version sends to the builder's own address only. A try-it-yourself demo form is planned and is waiting on a new API token with webhook access.
