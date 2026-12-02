# Invoice Payment Reminders — Portfolio Entry

## The problem
Small businesses lose money on invoices that are simply forgotten. The owner knows who owes what, but chasing payment takes time nobody has, and the first reminder often goes out weeks late. The work is the same every time: check what is overdue, send the right reminder, record that it went out, and stop when the client pays.

## What the build does
Every morning, the automation checks a Google Sheet of invoices and sends the right reminder for each unpaid one, then records it. Nothing is sent twice in one day, and no invoice gets more than three reminders.

- Day 3 after the due date: a friendly reminder.
- Day 7: a firmer follow-up.
- Day 14: a final reminder.
- The moment the owner marks an invoice Paid, Paused, or Disputed in the sheet, reminders stop for it.

## The human check
The owner approves the three reminder wordings once, before the build goes live. After that, routine reminders send on their own. The exceptions never send: any invoice over $1,000, a disputed invoice, or a first reminder to a brand new client is held instead. The row is marked Paused in the sheet, and the owner decides what to do. The check is built into the flow, not bolted on.

## Apps connected
Google Sheets (the invoice list), Gmail (the reminders). Built in Make.com. No custom code, so the client can run it and change the wording themselves.

## How it works
Schedule (daily, 9:00 AM) → Google Sheets: find Unpaid rows → filter: fewer than 3 reminders sent, the reminder date has arrived, not already sent today, amount $1,000 or under → record the reminder in the sheet first (so a failed send can never cause a duplicate) → router: friendly, firm, or final → Gmail sends. Invoices over $1,000 take a separate path that marks them Paused and sends nothing.

Recording before sending matters. If Gmail sends but the sheet update fails afterwards, the row still looks due the next day and the client gets the same email twice. Recording first means the worst case is a missed email you can see and resend.

## Tested, with fake data
Built and tested December 1, 2026, on a test sheet with four made-up invoices. No email ever went to a real client. Every reminder went to the builder's own address.

- Clean run: the friendly reminder went out for the day-3 invoice, the firm reminder for the day-7 invoice, and nothing for the paid invoice. The sheet recorded 1, 2, and 1 reminders sent, with the date.
- Second run the same day: nothing sent. The "not already sent today" check held all three rows.
- High-amount run: the $5,000 invoice was marked Paused in the sheet and got no email.

Two defects were found in testing and fixed: the reminder count was first written as the text "0+1" instead of the number 1, and the last-sent date was stored with extra quote marks. Both are fixed and re-verified.

## What a client gets
The scenario, the sheet template with the Status dropdown, the three reminder wordings, and a short handover note. The schedule and the $1,000 hold threshold are set to their numbers. The build runs on their own Make account with their own Gmail and Sheet, after they approve the wording.

## Status
Built and verified December 1, 2026. Scenario is off until a client approves it for live use. The demo version sends to the builder's own address only.
