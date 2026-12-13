# 07: Corrigir o layout dos cards

Problema: o Mentor criou as classes `.tq-card` e `.td-card` no tema com border-radius totalmente arredondado. Os cards viraram elipses e cortavam o formulário (Subject e o botão Submit ficavam escondidos).

Numa sessão nova: `mentor_request_upload` do screenshot, PUT dos bytes (`Content-Type: image/png`), depois `mentor_prompt` com `attachmentRefs: [<attachmentId>]` e `assetRefs` do app.

```text
Fix the layout of the IT Help Desk app. Do not publish in this turn.

The attached screenshot shows the published SubmitTicket screen. It is broken: the card around the form renders as a giant ellipse/oval (huge border-radius), clipping the content. The Subject label and input are cut off at the top (only "...hort summary of the issue" is visible), and the "Submit ticket" button is clipped on the right. There is also an odd extra horizontal line/box above the form.

Please:
1. Inspect the custom styles you added to the app theme (the "tq-" and "td-" classes, and any style used by the SubmitTicket card) and remove or correct any rule that causes this (e.g. border-radius in % or very large values, overflow:hidden, fixed heights, negative margins, clip-path). Cards should use the standard OutSystems UI Card look (small border-radius, normal padding, no clipping).
2. Prefer the standard OutSystems UI classes/blocks (Card, margin/padding helper classes) over custom CSS; delete custom CSS that is no longer needed.
3. Make sure the SubmitTicket form shows clearly, top to bottom: Subject label + input, Category label + dropdown, Description label + text area, then Cancel and "Submit ticket" buttons aligned right and fully visible.
4. Check TicketQueue and TicketDetails for the same problem (they share the custom card styles) and fix them the same way so all three screens look consistent and clean.

At the end give a short sanity check of what changed.
```

Resultado: as classes `.tq-card`, `.td-card` e `.td-form` foram removidas, e os 6 cards passaram a usar o Card padrão do OutSystems UI.

Nota do publish: `Fix card layout: remove custom tq-card/td-card/td-form styles, use standard OutSystems UI Card` (rev 5).
