# Fornecedores brasileiros: preço, abertura e risco contratual

**Levantamento · 17 de agosto de 2026 · valores em BRL**

Complemento comercial de [`construir-o-proprio-pdv.md`](construir-o-proprio-pdv.md).
O [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md) descreve o
que cada fornecedor faz. Aqui está quanto custa, quão aberto é, e onde mora a armadilha
contratual.

## Aviso de proveniência, que não deve ser suavizado

**Este documento inteiro é indício.** Nenhum site de fornecedor foi aberto: a política de
saída do ambiente bloqueou `saipos.com`, `altec.ws`, `goomer.com.br`, `anota.ai`,
`reclameaqui.com.br` e a maioria dos institucionais. Tudo abaixo veio de resumo de
resultado de busca.

Use como **indício para negociação**, jamais como tabela vigente. Antes de qualquer
decisão, exija proposta escrita. Onde há divergência entre fontes, ela está registrada.

Baseline de mercado em 2026: a maioria das operações paga entre **R$ 130 e R$ 300 por
mês**, com a faixa geral indo de R$ 100 a mais de R$ 1.000. NFC-e cobrada à parte custa de
R$ 30 a R$ 80 por mês. Integração com maquininha, de R$ 30 a R$ 90.

---

## Comercial

| Fornecedor | Preço mensal e o que inclui | Loja ou terminal | Fiscal incluso | Fidelidade |
|---|---|---|---|---|
| **Saipos** (grupo iFood) | A partir de **R$ 240,79**. Sem taxa de instalação | Por loja, sem cobrança por usuário | Módulo próprio, NFC-e em A1. Não confirmado se é à parte | **Sim.** 4 meses no mensal, 12 no anual, com multa sobre o período restante |
| **Consumer** | Grátis limitado a 200 pedidos e 15 produtos. Premium **R$ 195,00 em 3x**, aparentemente trimestral | Por loja, sem cobrança por máquina | Citada na plataforma, custo não confirmado | **Sim**, apontada por terceiro como alta. Garantia de 7 dias |
| **Linx Degust** | sem dado, venda consultiva | sem dado, perfil rede | No escopo, com histórico de falha | Provável. Relatos de rescisão difícil |
| **Menew** (Linx) | **R$ 99,99** no Gestão Avançada. Origem mai/2024, **alta chance de defasagem** | sem dado | Sim, com entrada automática por NF-e | sem dado |
| **Teknisa** | sem dado, venda consultiva | sem dado | sem dado | Relato de implantação de **1 ano e 6 meses** |
| **Colibri** (NCR) | **R$ 80 a R$ 1.500** conforme módulos e terminais | **Por terminal e por módulo.** Único com esse modelo explícito | **Sim, nativo.** Homologado em todos os estados. TEF integrado | Descrita sem lock-in, mas o contrato é com a revenda |
| **Goomer** | Grátis até 30 pedidos. Básico **R$ 99,90**, Integrar **R$ 299,90** | Por loja, mais por pedido no grátis | **Não.** Fiscal fica no PDV parceiro | Na prática sim, via anual com renovação automática |
| **GrandChef** | Delivery a partir de **R$ 29,90**, Lite R$ 49,90, Pro **R$ 89,90 a 99,90**. Teste 15 dias | Por licença | **Não.** Módulo fiscal é adicional pago | sem dado |
| **Altec / Next** | sem dado, orçamento sob medida | sem dado | Sim, NF-e e NFC-e | sem dado |
| **Yooga** | Básico **R$ 249,00**, Essencial **R$ 269,00**. Sem setup | Por loja | Listado, não confirmado | Anuncia sem fidelidade e **é contraditada na prática** |
| **Meep** | sem dado. Receita híbrida com **tarifa ao consumidor**: R$ 3,00 na recarga, R$ 5,00 no reembolso | Híbrido | sem dado | sem dado |
| **Zig / Zigpay** | sem dado. Modelo é **percentual sobre a transação** | Percentual, não por terminal | sem dado | **Sim, com agravante: exclusividade e meta de faturamento** |
| **TOTVS Chef** | sem dado. Coexistem licença perpétua e assinatura | sem dado, perfil rede | **Módulo separado**, com login próprio | sem dado |
| **Cardápio Web** | Mesas a partir de **R$ 169,99**, Delivery R$ 209,99, Premium **R$ 269,99** | Por loja, escalonado por frente | **Não.** Emissão é módulo extra | Provável, com cobrança antecipada |
| **Neemo** | Iniciante **R$ 129,00**, Start R$ 189,00, Pro **R$ 289,00**. Sem taxa por pedido | Por loja, valor fixo | Não. É plataforma de delivery | sem dado |
| **Anota AI** (grupo iFood) | Start **R$ 219,99**, Advanced R$ 254,99, Premium **R$ 329,99** | Por loja, pedidos ilimitados | Fora de escopo | **Sim.** Cancelamento não isenta do pagamento integral, sem pro-rata |
| **ControleNaMão** | Essencial **R$ 79,90**, Operacional **R$ 159,90** com NFC-e ilimitada | Por loja, escalonado por usuário e módulo | **Depende do plano.** Incluso a partir do Operacional | **Sem fidelidade e sem multa.** O compromisso anti-lock-in mais explícito da lista |
| **iFood** (marketplace) | **R$ 110,00 mais 12%** com entrega própria, ou **23%** com entrega e pagamento. Somam-se 3,2% de pagamento online e ~3,99% de antecipação | Por loja mais percentual | Fora de escopo | sem dado |

Não localizados: **Bill.la**, que não apareceu em três buscas distintas, e **Alfa
Sistemas**, cujo nome é ambíguo entre pelo menos três empresas diferentes. Não cotar
nenhum dos dois antes de fixar CNPJ e domínio.

---

## Abertura técnica

| Fornecedor | API pública | Exporta dados | Ponto forte | Ponto fraco |
|---|---|---|---|---|
| **TOTVS Chef** | **Sim, a mais aberta do painel.** Doc em rota pública, endpoint concreto, homologação formal | **Melhor lead do mercado**: existe API chamada "Capa Venda", sugerindo leitura real. Não validada | Multi-unidade nativo, código de estabelecimento é chave em toda a API | Módulos com logins separados que não se comunicam |
| **GrandChef** | **Sim.** Swagger publicamente linkável, REST por tenant | Parcial, se a v1 for de leitura. Não validado | Preço de entrada mais baixo da lista | Fiscal é adicional. 20 repos públicos e **nenhum SDK do produto** |
| **Linx Degust** | **Parcial, 3ª melhor.** API de pedidos com polling ~60s e API de cardápio com escrita | Parcial. O polling é extração contínua de vendas na prática | CMV por produto com inventário contado versus calculado | Relatos de 20 dias sem sistema e dados financeiros corrompidos após atualização |
| **Saipos** | **Parcial.** Order API documentada, credencial por formulário, escopo é entrada | sem dado. Relatórios ricos, sem dump | Único com CMV teórico e real automático nomeado | Fidelidade dura. Agora é do grupo iFood |
| **Teknisa** | **Parcial.** Mesmo escopo de entrada | Parcial. Aceita importação em massa, export completo não evidenciado | Ficha técnica nutricional, rastreabilidade de lote | É ERP de alimentação coletiva, não de à la carte |
| **Goomer** | **Parcial**, com exportação de cardápio estruturada | Parcial, só do domínio cardápio | Camada de cardápio e QR madura | Não é PDV nem retaguarda, não emite fiscal |
| **Colibri** | **Parcial.** API existe no discurso, mas o host da doc **não resolve em DNS** | sem dado | **Arquitetura offline-first.** Homologação fiscal em todos os estados. Hub unifica iFood, Rappi, 99Food, Keeta | Cobrança por terminal multiplica rápido |
| **Zig** | **Parcial.** "API aberta conforme viabilidade técnica", negociada caso a caso | sem dado | Cashless de evento, dashboard em tempo real | **Exclusividade e meta de faturamento é o ponto contratual mais crítico da lista** |
| **Consumer** | **Parcial e invertida.** A API é do parceiro, e o Consumer faz polling nela. **Exige plano Premium** | sem dado | Versão gratuita real, sem cobrança por máquina | API atrás de paywall mais modelo invertido é o maior atrito de saída |
| **Cardápio Web** | sem dado | sem dado | RA1000 em jan-jun/2026, nota 8,4 | Tempo médio de resposta de 20 dias e 12 horas |
| **ControleNaMão** | Parcial, sem API pública documentada | sem dado | Sem fidelidade. NFC-e ilimitada a partir de R$ 159,90 | Preços publicados inconsistentes entre si |
| **Anota AI** | Parcial | sem dado | 70 mil restaurantes conectados | **59,7% de resolução no Reclame Aqui, a pior da amostra** |
| **Yooga** | sem dado, nenhum portal localizado | sem dado | Sincronização bidirecional com iFood e Rappi | Relato de PIX automático com 2% ativado sem autorização |
| **Meep** | sem dado | sem dado | Cashless maduro para bar e evento | Tarifas recaem sobre o consumidor e queimam a marca da casa |
| **Menew** | sem dado | sem dado | KDS próprio, ficha técnica padronizada para rede | Suporte piorou após a Linx assumir, chamados acima de 3 meses |
| **Altec / Next** | **Não.** Quatro buscas dirigidas: sem portal, sem Swagger, sem endpoint | **Parcial e trabalhosa.** Só relatório por relatório em Excel | Cobertura funcional ampla e real | Sistema fechado, e o CMV tem erro de modelagem. Ver seção 7 do documento de engenharia |

---

## Os três achados estruturais

**A consolidação já aconteceu.** O iFood comprou Opdv, Saipos e 3S Checkout em 2024, e a
Anota AI depois de investir nela em 2022. A Linx, que é StoneCo, detém Degust e Menew.
Restam poucos independentes de porte real: Colibri, Teknisa, TOTVS, Altec, ControleNaMão,
GrandChef, Cardápio Web e Yooga.

**Exportação de dados é o eixo pior coberto do mercado inteiro.** Nenhum dos treze sistemas
analisados funcionalmente documenta publicamente um mecanismo de export completo em
formato aberto. O padrão real é exportar relatório a relatório para Excel.

**E as APIs que existem são de entrada, não de saída.** Saipos, Teknisa, TOTVS Chef e
Consumer têm todas o mesmo desenho: servem para um terceiro empurrar pedido para dentro do
PDV. Quase nenhuma serve para ler vendas, estoque, clientes ou fiscal. **A integração
existe para o fluxo de pedido do fornecedor, não para a portabilidade do cliente.**

Esse último ponto é o que mais importa para quem quer construir por cima. Se a decisão for
manter um PDV de terceiro como base fiscal e construir a inteligência em volta, o critério
número um de escolha deixa de ser funcionalidade e passa a ser **capacidade de saída de
dado**. Por esse critério, os dois leads a validar são **TOTVS Chef**, pela API "Capa
Venda", e **GrandChef**, pelo Swagger por tenant. Nenhum dos dois foi confirmado, porque os
hosts estavam bloqueados.

---

## Camada fiscal, se for construir

Comparativo dos emissores, para o caso de o sistema próprio precisar emitir. Detalhe e
justificativa na seção 4 de [`construir-o-proprio-pdv.md`](construir-o-proprio-pdv.md).

| Opção | NFC-e | Contingência offline | NT 2025.002 | Custo mensal |
|---|---|---|---|---|
| **ACBr / ACBrLib** (LGPL 2.1) | Sim | **Sim, executa local** | Declara v1.20 de ago/2025 no espelho GitHub. **NT vigente é v1.51** | **R$ 0,00** de licença |
| **Focus NFe** | Sim | **Sim, automática** | Sim | **R$ 109,00** com 200 docs, mais R$ 0,65 por extra. Sem setup, sem fidelidade |
| **Migrate / InvoiCy** | Sim | Sim, via Connector local | Sim, versão não confirmada | Sem preço público |
| **Tecnospeed / PlugNotas** | Sim | Parcial. API cloud pura não resolve queda de link | Sim | Sem preço público |
| **WebmaniaBR** | Sim | sem dado | Sim | A partir de **R$ 69,90**, planos com dados conflitantes |
| **sped-nfe** (PHP, open source) | Sim | Não automática | Declara v1.01 | R$ 0,00 |
| **PyNFe** (Python) | Sim | Parcial | Só no master, **178 dias parado** | R$ 0,00 |
| **Nuvem Fiscal** | — | — | — | **DESATIVADA em 31/07/2026. Não contratar** |

Duas observações que valem mais que a tabela.

**A Nuvem Fiscal é a prova de risco.** Estava operando normalmente em abril de 2026, deu
aviso de 90 dias, e não existe mais em agosto. Quem depende de um endpoint único de
terceiro para toda a emissão descobre da pior forma o que é ponto único de falha.

**"Suporta a NT 2025.002" sem número de versão não significa nada.** ACBr declara v1.20,
sped-nfe declara v1.01, node-sped-nfe traz PL_010b_V1.30, e a NT vigente é v1.51. Exigir a
versão é pergunta obrigatória em qualquer cotação.

---

Nada aqui é decisão tomada. É material para negociar.
