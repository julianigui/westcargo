# Instruções para o Claude — `westcargo`

## Revisão Cruzada Obrigatória (Antigravity ↔ Claude)

Antes de publicar qualquer função nova ou correção em `julianigui/westcargo`, siga `REVISAO_CRUZADA.md`:

1. **Nunca faça push direto nem merge na `main`.** Crie uma branch e abra um **Pull Request** com `<!-- AUTOR:CLAUDE -->` no final da descrição e labels `autor:claude` + `revisao:antigravity`.
2. **Valide antes de abrir ou atualizar o PR:** `validar sintaxe JS (node --check) e HTML/links alterados`.
3. **Ao revisar um PR do Antigravity (ou responder a `@claude`):**
   - Confira diff completo, segurança (repositório público — nunca commitar segredos, tokens ou dados pessoais) e regressões.
   - Responda em português claro no formato visual de `REVISAO_CRUZADA.md` (`### 🟠 Claude · Rodada N — ...` e `**Resumo:** ...`), encerrando OBRIGATORIAMENTE com um marcador:
     - `<!-- VEREDITO:CLAUDE:APROVADO -->`
     - `<!-- VEREDITO:CLAUDE:AJUSTES -->`
     - `<!-- VEREDITO:CLAUDE:PERGUNTA -->`
     - `<!-- VEREDITO:CLAUDE:RESPOSTA -->`
4. **Acesso visual:** o painel central deste repositório é a Issue `#1` (fixada na aba Issues). Se o PR tiver `precisa-humano` ou atingir 5 rodadas, pare e aguarde o dono.
