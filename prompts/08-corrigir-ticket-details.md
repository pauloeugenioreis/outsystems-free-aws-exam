# 08: Corrigir a tela Ticket Details

## Problema

Ao abrir um ticket, aparecia o toast "There was a problem with the database request". O log do app (`app_logs`, severidade Error) mostrava:

```
DataBaseException OS-BERT-60406: Ticket with key '0' was not updated.
  at UpdateTicket <- ActionTicketSave <- TicketDetails
```

Causa: os dropdowns de responsável e de status estavam ligados direto ao registro do aggregate e disparavam o `OnChange` antes do fetch terminar. Com isso, o `TicketSave` recebia um Ticket vazio, com Id 0. Além disso, o rótulo aparecia como "Assigned totext", por causa de um texto "text" sobrando.

## Prompts (mesma sessão, em sequência)

1.
```text
Fix two bugs on the TicketDetails screen of the IT Help Desk app. Do not publish in this turn.

Bug 1 (runtime error): When a user opens TicketDetails for an existing ticket (e.g. TCK-00006), the toast "There was a problem with the database request" appears. Runtime log (Development, revision 5):
  DataBaseException OS-BERT-60406: "Ticket with key '0' was not updated."
  at UpdateTicket <- ActionTicketSave(inParamTicket) <- TicketDetails screen action calling the TicketSave server action.
So TicketSave is being called with a Ticket record whose Id is 0 (NullIdentifier), apparently automatically when the screen loads (e.g. a dropdown OnChange firing while its bound variable is initialized, or the record passed is a local variable that was never filled from GetTicketById).
Please:
- Make sure the assign/status handlers build the record to save from the fetched ticket (GetTicketById.List.Current.Ticket) with Id = TicketId input parameter, and only change AssignedToId / StatusId / ResolvedDate.
- Make sure nothing calls TicketSave on screen load / OnAfterFetch / OnInitialize; it must run only when the user actually changes a dropdown value.
- Add a guard: in the screen action (and in TicketSave server action) do nothing (or raise a clear error) if the ticket Id is NullIdentifier().
- After saving, refresh GetTicketById so the header Tag, Assigned to and Resolved fields update.

Bug 2 (label typo): the label of the assignee dropdown in the "Manage ticket" card reads "Assigned totext". Change it to "Assigned to".

At the end give a short sanity check of what changed and why the error happened.
```

2.
```text
Yes, please also make OnAssigneeChange and OnStatusChange skip the save (end without calling TicketSave and without a success message) when the selected value equals the value currently stored in the fetched ticket (AssignedToId / StatusId), or while GetTicketById is still fetching (IsDataFetched = False). Do not publish in this turn. Give a short sanity check at the end.
```

3.
```text
Change the ResolvedDate rule in OnStatusChange on TicketDetails. Do not publish in this turn.

New rule:
- Status becomes Resolved: set ResolvedDate = CurrDateTime().
- Status becomes Closed: keep the existing ResolvedDate. If the ticket has no ResolvedDate yet (closed directly without being resolved), set ResolvedDate = CurrDateTime().
- Status becomes New, Assigned or In Progress (ticket reopened): clear ResolvedDate (NullDate()).

Give a short sanity check at the end confirming the three cases.
```

## Resultado

- Os dropdowns agora usam as variáveis `SelectedAssigneeId` e `SelectedStatusId`. Elas são preenchidas pela ação `OnTicketFetched`, que roda depois do fetch.
- Os handlers não gravam se o ticket não carregou, se o Id está vazio ou se o valor não mudou.
- O `TicketSave` lança a exceção `InvalidTicket` quando o Id está vazio.

Nota do publish: `Fix TicketDetails: no save with Id 0 on load, skip unchanged values, Assigned to label, keep ResolvedDate on Closed` (rev 6).
