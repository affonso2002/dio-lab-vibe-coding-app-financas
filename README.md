# Clareia — Finanças Pessoais com IA

> **Entenda seu dinheiro. Planeje com clareza.**

Projeto conceitual desenvolvido para o desafio **App de Organização de Finanças Pessoais com IA — Vibe Coding**, da Digital Innovation One (DIO).

## Sobre o projeto

O **Clareia** é o conceito de um aplicativo de organização financeira pessoal pensado para quem deseja cuidar melhor do próprio dinheiro, mas considera planilhas e registros manuais complicados ou cansativos.

A proposta é tornar a organização financeira mais simples por meio de uma conversa em linguagem natural. Em vez de navegar por vários formulários, a pessoa pode escrever algo como *“Gastei R$ 38,50 no mercado hoje”*. O assistente interpreta a mensagem, sugere uma categoria e apresenta os dados para confirmação antes de registrar a movimentação.

Além do registro de receitas e despesas, o Clareia reúne um painel mensal, limites por categoria e metas de economia. Seu agente de IA tem uma postura educativa, clara e acolhedora: ajuda a entender hábitos e possibilidades de organização, sem julgamentos e sem prometer resultados financeiros.

## Problema e oportunidade

Muitas pessoas têm dificuldade para manter uma visão clara das próprias finanças porque precisam registrar cada movimentação manualmente, categorizar despesas e interpretar informações espalhadas. Essa fricção pode fazer com que abandonem o controle financeiro.

O Clareia busca reduzir essa barreira com uma experiência conversacional, visualizações simples e orientações contextualizadas. A ideia central não é substituir o planejamento da pessoa, mas ajudá-la a transformar movimentações do dia a dia em informações compreensíveis para tomar decisões mais conscientes.

## Público-alvo

- Pessoas que estão começando a organizar a vida financeira.
- Pessoas que desejam acompanhar receitas, despesas e saldo mensal sem depender de planilhas complexas.
- Pessoas que possuem objetivos financeiros — como montar uma reserva, quitar uma dívida ou economizar para uma compra — e precisam acompanhar seu progresso.

## Funcionalidades previstas para o MVP

1. **Registro por conversa:** informar receitas e despesas em linguagem natural.
2. **Categorização assistida:** receber uma sugestão de categoria para cada movimentação e poder corrigi-la.
3. **Visão mensal:** consultar total de receitas, despesas, saldo e principais categorias de gastos.
4. **Orçamento por categoria:** definir limites simples e acompanhar o quanto já foi utilizado.
5. **Metas financeiras:** criar objetivos, informar valor desejado e acompanhar o progresso.
6. **Resumo inteligente:** receber observações práticas e explicáveis sobre os próprios registros.

## Como seria a experiência

1. A pessoa abre o painel e visualiza um resumo do mês.
2. Envia uma mensagem ao assistente, por exemplo: “Recebi R$ 2.500 de salário”.
3. O Clareia identifica o tipo de movimentação, o valor, a data e uma categoria provável.
4. Antes de salvar, mostra um resumo para a pessoa confirmar ou editar.
5. A movimentação atualiza o painel e os limites da categoria.
6. Quando solicitado, o assistente apresenta um resumo do período e sugestões práticas com base nos dados registrados.

## Prompt final (PRD) para orientar a IA

O texto abaixo é o briefing principal do projeto. Ele foi estruturado para ser copiado no Lovable ou em outra ferramenta de criação assistida por IA. O PRD completo também está disponível em [`docs/PRD.md`](docs/PRD.md).

```text
# CONTEXTO E OBJETIVO
Crie um protótipo navegável de um aplicativo de organização de finanças pessoais chamado Clareia. A frase de marca é “Entenda seu dinheiro. Planeje com clareza.” O produto deve ajudar pessoas iniciantes a registrar e compreender suas movimentações financeiras de forma simples, preferencialmente por uma conversa em linguagem natural.

# PROBLEMA
Muitas pessoas deixam de organizar as finanças porque os aplicativos exigem muitos preenchimentos manuais, apresentam informações difíceis de interpretar ou não ajudam a transformar os registros em ações práticas. O Clareia deve reduzir essa fricção com uma experiência acolhedora, visual e conversacional.

# PÚBLICO-ALVO
Pessoas que estão começando a organizar a vida financeira e desejam acompanhar receitas, despesas, orçamento e metas sem precisar dominar planilhas ou conceitos financeiros avançados.

# PROPOSTA DE VALOR
Permitir que a pessoa registre movimentações escrevendo como falaria normalmente, visualize sua situação financeira em um painel simples e acompanhe objetivos com apoio de um assistente educativo.

# FUNCIONALIDADES PRIORITÁRIAS DO MVP
1. Painel mensal com total de receitas, despesas, saldo do período e resumo por categoria.
2. Área de conversa com o Agente Clareia, que interpreta mensagens como “Gastei R$ 38,50 no mercado hoje” e propõe um registro.
3. Confirmação antes de salvar: mostrar tipo, descrição, valor, data e categoria sugerida; permitir editar ou cancelar.
4. Lista de movimentações com filtros simples e opção de editar/excluir registros de demonstração.
5. Orçamentos por categoria, com valor definido e indicador visual do quanto foi utilizado.
6. Metas financeiras com nome, valor-alvo, valor acumulado e barra de progresso.
7. Resumo inteligente com sugestões simples, contextualizadas e explicadas a partir dos dados fictícios do protótipo.

# PERSONALIDADE DO AGENTE
O Agente Clareia deve ser acolhedor, objetivo, respeitoso e didático. Deve usar português do Brasil, evitar termos técnicos sem explicação e nunca julgar os hábitos da pessoa. Quando faltar uma informação necessária, deve perguntar antes de concluir o registro. Deve explicar por que uma categoria ou sugestão foi proposta e permitir que a pessoa corrija a interpretação.

# SEGURANÇA, PRIVACIDADE E LIMITES
- Não conectar a bancos ou solicitar senhas, dados bancários, documentos ou informações sensíveis.
- Usar somente dados fictícios/demonstração no protótipo.
- Não registrar uma movimentação sem confirmação explícita da pessoa.
- Não inventar transações, saldos, rendimentos ou informações ausentes.
- Não apresentar recomendações de investimentos, promessas de retorno ou aconselhamento financeiro profissional. O agente oferece organização e educação financeira geral.
- Indicar claramente que o protótipo é demonstrativo e não está conectado a serviços bancários nem a um modelo de IA real.

# TELAS E NAVEGAÇÃO
Crie uma navegação simples com estas áreas:
1. Visão geral: cartões de receitas, despesas e saldo; gráfico simples de despesas por categoria; últimas movimentações; resumo do mês.
2. Assistente: conversa com o Agente Clareia, exemplos de mensagens e etapa de confirmação/edição do registro interpretado.
3. Movimentações: tabela ou lista com data, descrição, categoria, tipo e valor; filtros por período e categoria.
4. Orçamentos: cartões por categoria com limite, gasto acumulado e progresso.
5. Metas: cartões com nome, valor-alvo, valor guardado e progresso.

# DIREÇÃO VISUAL E ACESSIBILIDADE
Use uma identidade visual moderna, leve e confiável. Priorize fundo claro, tons de verde-petróleo e verde suave como cores de apoio, tipografia legível, bom espaçamento, cartões discretos e gráficos fáceis de entender. Evite excesso de elementos, linguagem infantil ou aparência de painel corporativo complexo. O layout deve ser responsivo, com prioridade para celular, bom contraste, rótulos claros e estados de foco visíveis.

# DADOS DE DEMONSTRAÇÃO
Inclua movimentações fictícias em reais (R$), com datas e categorias variadas, para que o painel e os gráficos tenham conteúdo desde o primeiro acesso. Identifique os dados como exemplos e permita testar o registro de novas movimentações sem recarregar a página.

# COMPORTAMENTO DO PROTÓTIPO
Implemente interações demonstrativas no próprio protótipo: navegação entre áreas, envio de mensagens de exemplo, exibição da interpretação da movimentação, confirmação/edição/cancelamento, filtros básicos e atualização visual de orçamentos e metas. Quando não houver integração real de IA ou backend, simule respostas com regras e dados locais e deixe essa limitação explícita na interface ou na documentação. Não finja que existe integração bancária.

# ENTREGA ESPERADA
Entregue um protótipo navegável e responsivo, em português do Brasil, com as telas e interações descritas. Antes de finalizar, revise a consistência entre navegação, textos, valores demonstrativos e estados de confirmação. Explique brevemente quais recursos são apenas simulados e quais funcionam no protótipo.
```

## Ferramentas e abordagem

- **Vibe Coding:** transformar a ideia em instruções claras e iterar com a IA.
- **Copilot:** apoiar a revisão e o refinamento do PRD, apontando ambiguidades, requisitos ausentes e critérios de aceitação.
- **Lovable:** usar o prompt final para explorar a criação de um protótipo visual e navegável.

O foco do desafio é a construção do conceito e a qualidade das instruções dadas à IA. O projeto não afirma possuir integração bancária, backend ou inteligência artificial em produção.

## Evidências das interações

As capturas de tela ou vídeos devem mostrar **interações reais realizadas durante o desafio**. Elas ainda precisam ser acrescentadas após executar os prompts nas ferramentas escolhidas; não foram substituídas por imagens ilustrativas.

Sugestão de evidências para inserir na pasta `evidencias/`:

- `01-copilot-revisao-prd.png` — revisão ou melhoria do PRD no Copilot.
- `02-lovable-prompt-inicial.png` — envio do prompt final ao Lovable.
- `03-lovable-resultado.png` — resposta da ferramenta, plano ou telas geradas.
- `04-lovable-iteracao.png` — uma solicitação de melhoria e a resposta correspondente, se houver.

Consulte [`evidencias/README.md`](evidencias/README.md) para orientações. Depois de adicionar os arquivos, atualize esta seção com as imagens ou links para os vídeos.

## Reflexão sobre o processo

A elaboração deste projeto mostrou a importância de organizar a ideia antes de pedir que uma IA crie uma solução. Definir o problema, o público-alvo, as funcionalidades prioritárias e os limites do produto torna o pedido mais claro e reduz interpretações diferentes do que se espera.

Também reforçou que um bom prompt não é apenas uma descrição visual: ele precisa explicar o contexto, o comportamento esperado, as regras de negócio e o que não deve ser feito. Dividir a solução em um MVP ajuda a priorizar o que realmente resolve o problema, sem tentar construir tudo de uma vez.

O principal aprendizado do Vibe Coding é que a pessoa continua responsável pelas decisões. A IA pode acelerar a exploração de ideias e a criação de protótipos, mas é necessário revisar as respostas, testar os fluxos e verificar se o resultado respeita os objetivos e os limites definidos.

> **Personalização recomendada:** após usar Copilot/Lovable, acrescente uma ou duas frases com algo concreto que aconteceu nas suas interações — por exemplo, uma sugestão útil da ferramenta, um ajuste que precisou pedir ou algo que não saiu como esperado.

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── PRD.md
│   ├── FLUXO-DO-MVP.md
│   ├── PLANO-DE-VALIDACAO.md
│   └── REFLEXAO.md
└── evidencias/
    └── README.md
```

## Como entregar na DIO

1. Faça um fork do repositório-base da DIO: <https://github.com/digitalinnovationone/dio-lab-vibe-coding-app-financas>.
2. Extraia este pacote e copie os arquivos para a raiz do seu fork, substituindo o `README.md` anterior e adicionando as pastas `docs/` e `evidencias/`.
3. Use as orientações da pasta `evidencias/` para adicionar capturas reais das interações com Copilot/Lovable.
4. Faça commit e push para o GitHub.
5. Envie na DIO o link público do seu repositório.

---

**Desafio:** DIO — App de Organização de Finanças Pessoais com IA | **Conceito:** Clareia | **Abordagem:** Vibe Coding
