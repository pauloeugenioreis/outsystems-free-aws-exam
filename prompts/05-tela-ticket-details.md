# 05: Tela Ticket Details

```text
In the IT Help Desk app, create ONE screen now: "TicketDetails" (title "Ticket Details"), with input parameter TicketId (Ticket Identifier). Do not publish in this turn.

- Shows the ticket's fields: TicketNumber, Subject, Description, Category, Status (OutSystems UI Tag), SubmittedDate, ResolvedDate, created by (user name) and assigned to (user name).
- Shows the ticket's comments in chronological order (oldest first), each with author name, CreatedDate and CommentText.
- A form to add a comment: CommentText (required); on save, create the Comment with AuthorId = current user, CreatedDate = now, refresh the comments list and clear the input.
- A dropdown listing the app's users to assign the ticket (sets AssignedToId), and a dropdown to change the Status. Save the change when a value is selected (or via a Save button). When the status becomes Resolved, set ResolvedDate to the current date/time.
- Update the TicketQueue screen's OpenTicket action (the TicketNumber/Subject links) so each row navigates to TicketDetails with that ticket's Id.
- Roles: accessible to Employee, ITAgent and ITManager only (no anonymous / public access).

Guidelines: apply OutSystems UI and its blocks/patterns (Card, Tag, Form, Dropdown, etc.), no bare HTML layouts; ODC terminology. At the end give a short sanity check of what changed.
```

Resultado: o Mentor também criou as ações de servidor `TicketSave` e `CommentAdd`.
