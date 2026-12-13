# 04: Tela Ticket Queue

```text
In the IT Help Desk app, create ONE screen now: "TicketQueue" (title "Ticket Queue"). Do not publish in this turn.

- Lists tickets whose Status is not Resolved and not Closed, ordered by SubmittedDate descending (newest first).
- Columns: TicketNumber, Subject, Category (label), Status (shown with the OutSystems UI Tag block), SubmittedDate.
- A search input that filters by Subject, and a Status dropdown filter (with an "All" option).
- Each row (or the TicketNumber/Subject link) will later open the Ticket Details screen; if that screen does not exist yet, leave the row clickable-ready but do not create the details screen in this turn.
- Set TicketQueue as the app's default screen, so the app URL opens it.
- Roles: accessible to Employee, ITAgent and ITManager only (no anonymous / public access).

Guidelines: apply OutSystems UI to the screen and use OutSystems UI blocks/patterns (Table, Tag, Search, etc.), no bare HTML layouts; use ODC terminology. At the end give a short sanity check of what changed.
```
