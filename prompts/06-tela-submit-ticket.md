# 06: Tela Submit Ticket e menu

```text
In the IT Help Desk app, create ONE screen now: "SubmitTicket" (title "Submit Ticket"). Do not publish in this turn.

- A form with Subject (text), Description (text area) and Category (dropdown of TicketCategory), all required (set IsMandatory on the inputs; don't put a literal * in labels).
- On Save (call a server action, e.g. TicketCreate): set SubmittedDate = now, CreatedById = current user, Status = New, TicketNumber = GenerateTicketNumber(); create the Ticket; then navigate to TicketDetails for the new ticket.
- Update the app's Menu so it shows two entries: "Ticket Queue" (TicketQueue) and "Submit Ticket" (SubmitTicket), and make sure the menu is visible on TicketQueue, TicketDetails and SubmitTicket.
- Roles: accessible to Employee, ITAgent and ITManager only (no anonymous / public access).

Guidelines: apply OutSystems UI and its blocks/patterns (Card, Form, Dropdown), no bare HTML layouts; ODC terminology. At the end give a short sanity check of what changed.
```

Depois do último publish, feche a sessão com `mentor_close_session`.
