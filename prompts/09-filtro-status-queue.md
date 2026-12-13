# 09: Ver tickets Resolved e Closed na Ticket Queue

## Problema

Pela especificação original, a Ticket Queue mostrava só os tickets em aberto. Tickets Resolved e Closed não apareciam em nenhuma tela.

## Prompts (mesma sessão, em sequência)

1.
```text
Change the status filter on the TicketQueue screen of the IT Help Desk app so users can also see Resolved and Closed tickets. Do not publish in this turn.

- The status dropdown options must be, in this order: "Open" (default), "All", "New", "Assigned", "In Progress", "Resolved", "Closed".
- "Open" (default when the screen opens) = current behavior: only tickets whose status is not Resolved and not Closed.
- "All" = every ticket, any status.
- Each status option = only tickets with that status.
- Keep ordering by SubmittedDate descending and the search by Subject working together with the filter.
- Add a "Resolved" column showing ResolvedDate (empty when null) after the Submitted column.
- Give the Resolved and Closed statuses their own Tag colors (e.g. green for Resolved, neutral/grey for Closed), consistent with the existing tags.
- Update the screen subtitle from "Open tickets waiting to be worked on, newest first" to "IT support tickets, newest first".
- Use the standard OutSystems UI patterns; no custom card CSS.

At the end give a short sanity check of what changed.
```

2.
```text
On TicketQueue, make the Resolved column display exactly like the Submitted column: same widget type/formatting so a ResolvedDate shows as e.g. "2026-12-13 20:35:38", and show nothing (empty) when ResolvedDate is NullDate(). Do not publish in this turn. Short sanity check at the end.
```

## Resultado

- Nova entidade estática `TicketStatusFilter`, com as opções Open, All, New, Assigned, In Progress, Resolved e Closed. O filtro começa em Open.
- Nova coluna Resolved, no mesmo formato da Submitted.
- Cores das tags: Resolved verde, Closed cinza (`Neutral5`).

Nota do publish: `TicketQueue: status filter with Open/All/Resolved/Closed, Resolved column, tag colors` (rev 7).
