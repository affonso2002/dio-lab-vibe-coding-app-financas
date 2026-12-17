# Fluxo do MVP — Clareia

## Fluxo 1 — Registrar uma despesa por conversa

1. A pessoa abre a área **Assistente**.
2. Digita: “Gastei R$ 38,50 no mercado hoje”.
3. O agente propõe:
   - Tipo: despesa
   - Descrição: mercado
   - Valor: R$ 38,50
   - Data: hoje (a data corrente da demonstração)
   - Categoria sugerida: Alimentação
4. A pessoa revisa os campos.
5. A pessoa escolhe **Confirmar**, **Editar** ou **Cancelar**.
6. Somente após confirmar, a movimentação aparece no histórico e atualiza o painel demonstrativo.

**Regra:** se o valor estiver ausente ou ambíguo, o agente deve perguntar. Não deve inventar o dado.

## Fluxo 2 — Consultar o mês

1. A pessoa abre **Visão geral**.
2. Confere receitas, despesas e saldo.
3. Consulta as principais categorias de despesas.
4. Abre **Movimentações** para entender os lançamentos que compõem os totais.

## Fluxo 3 — Acompanhar um orçamento

1. A pessoa abre **Orçamentos**.
2. Seleciona ou consulta uma categoria, por exemplo, Alimentação.
3. Visualiza limite, total utilizado e progresso.
4. Ao registrar uma nova movimentação confirmada nessa categoria, o valor demonstrativo é atualizado.

## Fluxo 4 — Acompanhar uma meta

1. A pessoa abre **Metas**.
2. Consulta uma meta, por exemplo, “Reserva de emergência”.
3. Visualiza o valor-alvo, o valor acumulado e o percentual de progresso.
4. No protótipo, pode simular uma contribuição para observar a atualização do indicador.

## Navegação sugerida

`Visão geral` → `Assistente` → `Confirmação` → `Movimentações` → `Orçamentos` / `Metas`.

O fluxo deve ser simples e funcionar em telas pequenas. A conversa acelera a entrada de dados, mas o histórico e as telas de resumo garantem transparência e possibilidade de correção.
