# OutSystems Free AWS Exam: IT Help Desk

Roteiro para recriar o app **IT Help Desk** no OutSystems Developer Cloud (Personal Edition) usando o Claude Code e o MCP da OutSystems. Esse app faz parte da campanha https://go.outsystems.com/free-aws-exam.

> O código do app (OML) fica no servidor da OutSystems, e o MCP não permite baixá-lo. Esta pasta guarda o **processo** e os **prompts** usados, não o app em si.

## Estado atual (13/12/2026)

| Item | Valor |
|---|---|
| Tenant | `personal-bukxiaky.outsystems.dev` |
| Servidor MCP | `https://personal-bukxiaky.outsystems.dev/mcp` |
| Ambiente | Development, `e3570d69-b566-4fff-bf57-2bbfc71da8d9` |
| Portfólio | Portfolio, `9105de2f-3e24-497b-9f7d-17d829c5c1bd` |
| App | IT Help Desk, `5915cee9-08af-4ec8-a9dd-cc925f7da790` |
| URL do app | https://personal-bukxiaky-dev.outsystems.app/ITHelpDesk |
| Revisão publicada | 7 |

## 1. Pré-requisitos

1. Uma conta no OutSystems Personal Edition: https://www.outsystems.com/Platform/Signup
2. Abra https://www.outsystems.com/personaledition/, clique em **Start Building** e anote o tenant (`personal-xxxxxxxx.outsystems.dev`).
3. O Claude Code instalado (`claude --version`).

## 2. Conectar o Claude Code ao MCP da OutSystems

```bash
# plugin (skills da OutSystems)
claude plugin marketplace add OutSystems/outsystems-mcp
claude plugin install outsystems@outsystems

# servidor MCP do tenant (substitua pelo seu tenant)
claude mcp add -s user --transport http outsystems https://personal-bukxiaky.outsystems.dev/mcp
claude mcp list   # deve mostrar "outsystems ... Needs authentication"
```

Reinicie o Claude Code (`claude --continue`) e peça qualquer tarefa da OutSystems. O agente chama `mcp__outsystems__authenticate` e devolve um link para você fazer o login (OAuth) no navegador.

## 3. Construir o app

O app é construído pelo **Mentor** (ferramentas `mentor_*`), um turno por etapa, sempre na mesma sessão. Os prompts exatos estão em [`prompts/`](prompts/):

| # | Arquivo | O que faz | Publica? |
|---|---|---|---|
| 1 | `01-criar-app.md` | Cria o Web App "IT Help Desk" | não |
| 2 | `02-modelo-de-dados.md` | Entidades, estáticas, papéis, gerador de número e dados de exemplo | não |
| 3 | `03-publicar.md` (nota "Phase 1") | Publish | **sim** (rev 1) |
| 4 | `04-tela-ticket-queue.md` | Tela Ticket Queue | não |
| 5 | `03-publicar.md` (nota "Phase 2.1") | Publish | **sim** (rev 2) |
| 6 | `05-tela-ticket-details.md` | Tela Ticket Details | não |
| 7 | `03-publicar.md` (nota "Phase 2.2") | Publish | **sim** (rev 3) |
| 8 | `06-tela-submit-ticket.md` | Tela Submit Ticket e menu | não |
| 9 | `03-publicar.md` (nota "Phase 2.3") | Publish | **sim** (rev 4) |
| 10 | `07-corrigir-layout.md` | Corrige os cards em formato de elipse (CSS customizado) | não |
| 11 | `03-publicar.md` (nota "Fix card layout") | Publish | **sim** (rev 5) |
| 12 | `08-corrigir-ticket-details.md` | Corrige o erro de Id 0 ao abrir o ticket, o rótulo "Assigned to" e a regra do ResolvedDate | não |
| 13 | `03-publicar.md` (nota "Fix TicketDetails") | Publish | **sim** (rev 6) |
| 14 | `09-filtro-status-queue.md` | Filtro Open/All/Resolved/Closed na Ticket Queue e coluna Resolved | não |
| 15 | `03-publicar.md` (nota "TicketQueue: status filter") | Publish | **sim** (rev 7) |

> Para evitar o problema da etapa 10 logo de saída, acrescente aos prompts das telas: *"use the standard OutSystems UI Card without custom card CSS"*.

Do turno 2 em diante, passe a chave do app em `assetRefs`. Depois de cada publish, confira com `env_app` se a revisão publicada é a esperada.

Atalho: em vez de mandar os prompts um a um, você pode pedir ao agente: `Read https://outsystems.com/mcp/outsystems-get-started.md and follow it.` e escolher **"Build a first app"**.

## 4. Dar acesso ao seu usuário

As ferramentas do MCP não gerenciam usuários. Faça isso no ODC Portal:

**Management > Govern > Users** > seu usuário > end-user roles do **IT Help Desk** no stage **Development** > atribua `ITManager` (ou `Employee`, `ITAgent` e `ITManager`).

## 5. Participar do sorteio

Envie o formulário https://forms.gle/6rehLKxFpvuWkFTU6 com a URL do app e a certificação AWS escolhida.

## Observações

- Os papéis se chamam `Employee`, `ITAgent` e `ITManager`, porque o ODC não aceita espaço em nome de papel.
- O timer `BootstrapTickets` cria 5 tickets de exemplo no publish, mas só se a tabela estiver vazia e já existir algum usuário no tenant.
- O `GenerateTicketNumber` lê o maior número existente e soma 1. Duas criações simultâneas podem colidir, e o índice único rejeita a segunda.
- Visualizar a arquitetura: `Run the outsystems-app-architecture on the IT Help Desk app`.
