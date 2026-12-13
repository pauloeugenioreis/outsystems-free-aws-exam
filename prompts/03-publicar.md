# 03: Publicar (repetir após cada etapa)

`mentor_prompt` com `assetRefs: [{ "assetKey": "<chave do app>" }]`, sempre num turno só para isso. Troque a nota conforme a etapa:

```text
Publish the IT Help Desk app with the note: "Phase 1: data model, roles, ticket number generator and sample data bootstrap".
```

Notas usadas:
- `Phase 1: data model, roles, ticket number generator and sample data bootstrap` (rev 1)
- `Phase 2.1: Ticket Queue screen` (rev 2)
- `Phase 2.2: Ticket Details screen` (rev 3)
- `Phase 2.3: Submit Ticket screen and menu` (rev 4)

Depois de cada publish, chame `env_app { env_key: <Development>, key: <app> }` e confira se `revision` é igual à revisão do evento `publishAccepted`. Só comece o próximo publish depois que o anterior terminar.
