# 02: Modelo de dados, papéis e dados de exemplo

`mentor_prompt` com `assetRefs: [{ "assetKey": "<chave do app>" }]`.

```text
In the IT Help Desk app, build the data model, roles and sample data. Do not create screens and do not publish in this turn.

Entities:
1. Ticket with attributes:
   - TicketNumber (Text, unique index), generated in the format TCK-00001, TCK-00002, ... (create a server action GenerateTicketNumber that returns the next number)
   - Subject (Text)
   - Description (Text, long)
   - SubmittedDate (DateTime)
   - ResolvedDate (DateTime, optional)
   - CreatedById (User Identifier)
   - AssignedToId (User Identifier, optional)
   - StatusId (TicketStatus Identifier)
   - CategoryId (TicketCategory Identifier)
2. Comment with attributes:
   - CommentText (Text, long)
   - CreatedDate (DateTime)
   - AuthorId (User Identifier)
   - TicketId (Ticket Identifier, delete rule Delete, so deleting a ticket deletes its comments)

Static entities:
- TicketStatus with records: New, Assigned, In Progress, Resolved, Closed
- TicketCategory with records: Hardware, Software, Network, Account Access, Other

Roles: Employee, IT Agent, IT Manager.

Sample data: add a bootstrap (timer that runs on publish) that, only when the Ticket entity is empty, creates 5 sample tickets spread across different categories and statuses, each with one or two comments. Use the user running the bootstrap (or the first available user) for CreatedById and AuthorId.

Use ODC terminology only. At the end, give a short sanity check of what changed.
```

Resultado: entidades `Ticket`, `Comment`, `TicketStatus` e `TicketCategory`; papéis `Employee`, `ITAgent` e `ITManager`; ações `GenerateTicketNumber` e `BootstrapTickets`, este último disparado pelo timer de mesmo nome.
