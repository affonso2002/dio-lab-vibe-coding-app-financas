# PRD — Clareia: Finanças Pessoais com IA

## 1. Visão do produto

**Nome:** Clareia  
**Assinatura:** Entenda seu dinheiro. Planeje com clareza.  
**Categoria:** organização financeira pessoal com experiência conversacional assistida por IA.  
**Formato inicial:** protótipo demonstrativo, responsivo e em português do Brasil.

O Clareia ajuda pessoas iniciantes a registrar movimentações financeiras, acompanhar o orçamento e visualizar metas com menos esforço. A conversa é a principal porta de entrada, mas os registros também ficam disponíveis em listas e painéis para consulta e correção.

## 2. Problema

O controle financeiro pode ser abandonado quando depende de muitos registros manuais, categorização trabalhosa e relatórios difíceis de interpretar. A pessoa precisa de uma forma simples de transformar acontecimentos cotidianos — receber salário, pagar uma conta, fazer compras — em informações organizadas.

## 3. Objetivo e proposta de valor

Reduzir a fricção do controle financeiro por meio de uma experiência conversacional que converte mensagens comuns em propostas de movimentação, sempre sujeitas à confirmação da pessoa. Reunir os dados em um painel compreensível e oferecer apoio educativo para acompanhar objetivos.

## 4. Público-alvo e necessidade

**Público primário:** pessoas que estão começando a organizar suas finanças e querem entender receitas, despesas e saldo sem depender de planilhas complexas.

**Necessidades principais:**
- Registrar uma movimentação rapidamente.
- Saber para onde o dinheiro está indo.
- Perceber quando uma categoria está próxima do limite.
- Criar um objetivo e acompanhar o progresso.
- Receber explicações simples, respeitosas e contextualizadas.

## 5. Jobs to be Done

- Quando faço uma compra ou recebo dinheiro, quero registrar isso com uma frase simples para não esquecer a movimentação.
- Quando olho para o mês, quero entender quanto entrou, quanto saiu e quais categorias pesaram mais.
- Quando tenho uma meta, quero acompanhar o progresso e entender o que falta para alcançá-la.
- Quando não entendo meus gastos, quero receber uma explicação simples baseada nos registros que forneci.

## 6. Funcionalidades e prioridade

| Funcionalidade | Prioridade | Critério de aceitação |
|---|---|---|
| Painel mensal | Essencial | Exibe receitas, despesas, saldo e resumo por categoria com dados de demonstração. |
| Registro conversacional | Essencial | Interpreta uma mensagem de exemplo e apresenta uma proposta de movimentação. |
| Confirmação do registro | Essencial | A pessoa consegue confirmar, editar ou cancelar antes de salvar. |
| Histórico de movimentações | Essencial | Exibe data, descrição, categoria, tipo e valor; permite filtrar os dados. |
| Orçamento por categoria | Essencial | Permite visualizar limite, gasto acumulado e percentual utilizado. |
| Metas financeiras | Essencial | Exibe valor-alvo, valor acumulado e progresso. |
| Resumo inteligente | Desejável | Apresenta observações educativas e justificadas pelos dados disponíveis. |
| Integração bancária | Fora do MVP | Não conectar contas nem coletar credenciais. |
| Sincronização em nuvem | Fora do MVP | Não necessária para validar o conceito. |

## 7. Requisitos funcionais

**RF01 — Painel:** apresentar o resumo do mês selecionado, incluindo receitas, despesas e saldo (receitas menos despesas).

**RF02 — Mensagem:** permitir que a pessoa envie uma frase descrevendo uma receita ou despesa.

**RF03 — Interpretação:** identificar, quando disponível, tipo, valor, descrição, data e categoria provável.

**RF04 — Esclarecimento:** quando faltar dado indispensável ou houver ambiguidade, solicitar esclarecimento em vez de adivinhar.

**RF05 — Confirmação:** exibir os campos interpretados e aguardar confirmação explícita antes de registrar.

**RF06 — Correção:** permitir editar a proposta antes da confirmação e editar ou excluir registros demonstrativos depois de salvos.

**RF07 — Histórico:** listar movimentações e permitir filtros básicos por período e categoria.

**RF08 — Orçamento:** permitir visualizar limites e progresso por categoria.

**RF09 — Metas:** permitir visualizar objetivos, valores acumulados e progresso.

**RF10 — Resumo:** apresentar observações simples, contextualizadas e explicáveis, sem inventar dados ausentes.

## 8. Requisitos não funcionais

- Interface em português do Brasil.
- Formatação monetária em Real (R$) e datas no padrão brasileiro.
- Layout responsivo, com prioridade para telas móveis.
- Navegação previsível, textos objetivos e boa legibilidade.
- Bom contraste, rótulos claros, foco visível e controles identificáveis.
- Dados de demonstração claramente identificados como fictícios.
- Protótipo não deve solicitar senhas, dados bancários ou documentos.

## 9. Regras de negócio e comportamento do agente

1. O agente tem tom acolhedor, objetivo, respeitoso e didático.
2. Não julga hábitos de consumo nem utiliza linguagem de culpa.
3. Não confirma uma movimentação por conta própria: a pessoa precisa revisar e confirmar.
4. Não inventa valor, data, categoria ou saldo. Quando faltar informação, pergunta.
5. Explica que a categoria é uma sugestão e aceita correção.
6. Não oferece indicação de investimentos, promessa de retorno ou aconselhamento financeiro profissional.
7. Sugestões devem ser gerais, prudentes e vinculadas aos registros fornecidos.
8. O protótipo deve deixar explícito que respostas podem ser simuladas e que não há conexão bancária ou IA em produção.

## 10. Telas principais

### 10.1 Visão geral
- Cartões de receitas, despesas e saldo do período.
- Visualização das despesas por categoria.
- Últimas movimentações.
- Resumo do mês e acesso rápido ao assistente.

### 10.2 Assistente Clareia
- Histórico de conversa.
- Campo para digitar uma mensagem.
- Exemplos de mensagens para orientar a primeira interação.
- Cartão de confirmação com tipo, valor, descrição, data e categoria.
- Ações de confirmar, editar e cancelar.

### 10.3 Movimentações
- Lista com data, descrição, categoria, tipo e valor.
- Filtros por período e categoria.
- Ações de edição e exclusão de registros de demonstração.

### 10.4 Orçamentos
- Cartões por categoria.
- Limite definido, valor utilizado e indicador de progresso.
- Destaque discreto quando o limite estiver próximo ou ultrapassado.

### 10.5 Metas
- Nome da meta.
- Valor desejado e valor acumulado.
- Indicador de progresso.
- Exemplo de metas: reserva de emergência ou compra planejada.

## 11. Direção visual

- Marca: Clareia.
- Personalidade: clara, acolhedora, confiável e simples.
- Paleta sugerida: fundo claro, verde-petróleo como cor principal e verde suave como apoio; textos em tom escuro com contraste adequado.
- Componentes: cartões limpos, ícones consistentes, gráficos simples e botões com rótulos explícitos.
- Evitar: excesso de informações na tela, jargões financeiros sem explicação e gamificação infantilizada.

## 12. Dados e privacidade

O MVP conceitual utiliza somente dados fictícios para demonstração. Não há integração com bancos, importação de extratos, coleta de credenciais ou armazenamento de dados financeiros reais. Uma versão futura precisaria definir consentimento, segurança, controle de acesso, retenção e exclusão de dados antes de qualquer integração real.

## 13. Métricas para validação inicial

- Percentual de participantes que conseguem registrar uma movimentação sem ajuda.
- Tempo médio para registrar uma movimentação de teste.
- Percentual de interpretações aceitas sem edição.
- Percentual de participantes que conseguem localizar o saldo mensal e identificar a maior categoria de despesa.
- Avaliação de clareza e confiança percebida após um teste curto.

## 14. Hipóteses e validação

**Hipótese principal:** registrar gastos por conversa reduz a dificuldade percebida em comparação com um formulário tradicional.

**Teste inicial:** apresentar o protótipo a um pequeno grupo de pessoas, pedir que registrem três movimentações fictícias, consultem o resumo do mês e criem uma meta. Observar dificuldades, erros de interpretação e dúvidas. Coletar comentários sobre clareza, confiança e utilidade.

## 15. Fora de escopo

- Acesso a contas bancárias ou cartões.
- Pagamentos, transferências ou contratação de crédito.
- Recomendação de investimentos.
- Consultoria financeira profissional.
- Previsões garantidas de saldo, renda ou economia.
- Autenticação e sincronização em nuvem no protótipo inicial.

## 16. Definição de pronto do protótipo

O protótipo conceitual é considerado pronto quando as cinco áreas principais podem ser navegadas, os dados demonstrativos aparecem corretamente, o fluxo de conversa apresenta uma interpretação editável e exige confirmação, e as telas de orçamento e metas comunicam seus valores de maneira clara. As limitações da simulação devem estar documentadas.
