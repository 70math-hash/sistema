# O que eu usaria de cada um, e como

**Blueprint · agosto de 2026**

Complemento de [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md).
Ali está o que o mercado oferece. Aqui está o que eu faria com isso.

---

## A premissa

Nenhum restaurante deveria comprar "um sistema". Deveria montar um stack, e
escolher em qual camada aceita ser mediano.

O erro clássico é trocar de PDV atrás de um relatório melhor. O PDV certo é o que
emite nota sem rejeição, não cai no sábado às 21h e a equipe aprende em uma
semana. Tudo que vem depois disso é decisão separada, e quase sempre resolvida
com outra ferramenta ou com dado exportado.

Então a regra que eu sigo: **o PDV é infraestrutura, a inteligência é
construída por cima.** Nunca o contrário.

---

## Camada 1 · Frente de caixa

**Ficaria com o que já roda.** Trocar PDV em 2026 é o pior timing possível: a
obrigatoriedade de IBS e CBS na NFC-e começou em 3 de agosto de 2026, e o ano é
educativo, com multa só a partir de 2027. Migrar agora significa estrear um
sistema no meio da mudança fiscal mais profunda em quarenta anos. Se o
fornecedor atual entregar a adequação, a janela de troca é 2027, não agora.

Mas eu cobraria quatro coisas, todas roubadas de fora:

**Do Aloha, o critério de escolha.** Nota 9,0/10 de usabilidade no terminal em
avaliação de operador. Não é feature, é tempo de treinamento de garçom novo. Se
o sistema exige mais de uma semana para alguém lançar uma comanda sem errar, o
sistema é o problema. Meça isso no seu, é um número que ninguém mede.

**Do Lightspeed Advanced Insights, quatro relatórios.** Este é o item mais
valioso desta lista inteira e não custa trocar nada, porque dá para construir
com dado exportado:

1. Lucro por item, não venda por item. Ranking por margem em reais, não por
   quantidade vendida.
2. Movimento em janelas de 15 minutos. É o que revela que a fila das 20h15 não é
   falta de gente, é gargalo de forno.
3. Performance por garçom, com foco em quem sobe ticket, não em quem vende mais.
4. Padrão de cancelamento e desconto por operador. É onde furo de caixa mora, e
   quase ninguém olha.

**Do SpotOn, o handheld de mesa.** Fechar a conta na mesa, não no caixa. Corta o
tempo morto do fim da refeição, que é a parte da experiência que o cliente mais
lembra e a que mais trava giro de mesa na hora do pico.

**Do Zig, a comanda amarrada ao CPF ou ao telefone.** Este é o pulo do gato mais
barato do mercado. A Zig vende cashless de balada, mas o efeito colateral é o que
interessa: cada conta vira um cliente identificado, sem cadastro, sem programa de
fidelidade, sem esforço. Em um ano você tem a base de clientes que o restaurante
nunca teve. E dá para fazer isso no fechamento de conta, com um campo só.

---

## Camada 2 · Cozinha

**Do Colibri, o SLA por prato no KDS.** Quase todo KDS do mundo mostra comanda em
tela. O Colibri distribui por estação com prioridade e prazo por prato, e essa é
a diferença entre uma tela e um sistema de produção.

Numa pizzaria isso significa separar forno, fria, sobremesa e bar em filas
distintas, cada uma com o seu relógio, e ter o tempo de prato como KPI publicado
no fim do turno. Não a média do restaurante, que esconde tudo. O tempo por
estação e por item.

**Do Square, o roteamento de canal único.** Pedido de salão, de canal próprio e
de delivery entram na mesma fila do KDS, com priorização por horário de retirada.
O erro operacional mais caro do delivery é a cozinha tratar pedido de aplicativo
como interrupção em vez de fila.

---

## Camada 3 · Canais de venda

**Do Goomer e do Olo, a mesma lição, dita duas vezes.** O canal próprio precisa
usar exatamente o mesmo cadastro do salão. Um cardápio, um preço, uma ficha
técnica. Quando o QR Code da mesa e o link de delivery vivem em cadastros
separados, você criou duas verdades e vai gastar o resto da vida conciliando.

O Olo levou isso ao extremo em 2026 lançando um app de consumidor sem comissão,
posicionado entre o marketplace e o app da marca, com o dado ficando no
restaurante. A ideia por trás vale mesmo sem o produto: **canal próprio não é
economia de comissão, é posse do cliente.** A comissão é o efeito, não a causa.

**Do Colibri e do Saipos, a fila única de delivery.** iFood, Rappi, 99Food, Keeta
e WhatsApp entrando numa tela só, com despacho automático. Tablet de marketplace
empilhado no balcão é erro de digitação garantido e é a fonte número um de
divergência entre venda registrada e venda faturada.

**Do Anota AI, a captura de pedido no WhatsApp.** Não pelo robô em si, mas pelo
que ele resolve: WhatsApp entupido de áudio e texto solto é pedido que se perde e
atendente que trava. Qualquer coisa que transforme conversa em comanda
estruturada paga por si.

**Do Sunday, a jogada com melhor retorno desta pesquisa inteira.** Pagar a conta
por QR Code na mesa converte 83% de quem escaneia, 67% deixa feedback, e 12%
deixa avaliação de 5 estrelas no Google, o que representa de 5 a 10 vezes mais
avaliação.

Leia de novo: **o momento de pedir a avaliação do Google é o momento do
pagamento**, não depois, não por e-mail, não no dia seguinte. O cliente está
satisfeito, com o celular na mão e a experiência fresca. Mesmo sem contratar o
Sunday, o QR Code de pagamento com redirecionamento para o Google reproduz a
maior parte do efeito.

---

## Camada 4 · Custo, que é onde o dinheiro está

**Do MarginEdge, a ideia inteira, com uma melhoria brasileira.**

O MarginEdge cobra cerca de US$ 400 por loja/mês para fotografar a nota do
fornecedor e devolvê-la digitalizada linha a linha em 24 a 48 horas, com a receita
se reprecificando sozinha quando o insumo muda de preço.

No Brasil isso é melhor e é de graça: **toda compra já vem com XML de NF-e.** Não
precisa de OCR, não precisa de fotografia, não precisa esperar 48 horas. O XML tem
o item, a quantidade, a unidade e o valor, estruturados, sem erro de leitura.

O que eu montaria: uma rotina que lê os XMLs de entrada, casa cada item com o
insumo da ficha técnica, atualiza o custo, e reprecifica automaticamente todos os
pratos que usam aquele insumo. É o MarginEdge, mais confiável e sem mensalidade.
Esta é a construção de maior valor que a gente pode fazer neste repositório.

**Do MarginEdge também, a classificação automática de prato.** Estrela,
Quebra-cabeça, Cavalo de batalha e Abacaxi, que é a matriz de Kasavana e Smith,
recalculada sozinha toda semana em vez de virar um exercício de planilha uma vez
por ano. A classificação só tem valor quando é contínua, porque o insumo muda de
preço e o prato muda de quadrante sem ninguém perceber.

**Do Apicbase e do xtraCHEF, o teórico contra o real, mas com escopo curto.** O
erro que quase todo mundo comete aqui é tentar rastrear tudo. Não funciona,
porque exige inventário completo e ninguém sustenta a disciplina.

O que funciona é escolher de cinco a oito insumos que representam a maior parte
do custo e pesar só eles, semanalmente. Numa pizzaria: farinha, muçarela, tomate
pelado, azeite, e a proteína mais cara do cardápio. Compara o que a ficha técnica
diz que deveria ter saído contra o que o estoque diz que saiu. A diferença é o
diagnóstico, e ela aponta para uma de quatro coisas: porção fora do padrão,
quebra não registrada, furo de caixa, ou ficha técnica errada.

**Do Winnow, o método sem o hardware.** Câmera com IA na lixeira custa caro e
entrega 3% a 8% de redução no custo de compra. O grosso desse ganho vem de uma
coisa simples: registrar o desperdício no momento em que ele acontece, com o
motivo junto.

Balança na área de descarte e três campos no fim do turno: item, peso, motivo. Os
motivos são fechados, nada de texto livre: sobra de produção, erro de pedido,
devolução de cliente, vencimento, queima. Em um mês você sabe se o problema é
previsão, execução ou compra. É 80% do resultado do Winnow por 0% do custo.

**Do Choco e do BlueCart, a conciliação automática.** Ordem de compra digital
casada com a nota que chegou, apontando divergência de preço e de quantidade
sozinha. O fornecedor que sobe preço sem avisar é a fuga de margem mais comum e
mais invisível do setor, porque aparece diluída em cinquenta itens.

---

## Camada 5 · Financeiro

**Do Restaurant365, o princípio, não o produto.** Entre US$ 469 e US$ 689 por
loja/mês com contrato plurianual é fora de escala para casa independente. Mas a
tese central é correta e replicável: **estoque e contabilidade precisam morar no
mesmo banco de dados**, senão o DRE sempre chega tarde demais para servir para
alguma coisa.

O que eu faria: DRE operacional semanal, não contábil mensal. Não precisa estar
certo até o centavo, precisa estar na segunda-feira de manhã. Um número errado em
2% na segunda vale dez vezes mais que o número exato no dia 20 do mês seguinte,
porque só um dos dois ainda dá para agir em cima.

**Do Toast Capital, a lógica de crédito, não o crédito.** O Toast empresta com
repagamento diário automático que flexiona com o fluxo de caixa, porque conhece o
faturamento diário do cliente melhor que o próprio cliente. Não é para pegar
empréstimo. É para chegar no mesmo nível de conhecimento: saber, sem abrir
planilha, quanto o restaurante gera por dia da semana, e portanto quanto ele
aguenta comprometer. Quem sabe isso negocia prazo com fornecedor de outro jeito.

---

## Camada 6 · Gente

**Do 7shifts, a escala puxada por previsão.** O auto-escalador considera fluxo de
cliente e sazonalidade para dimensionar o turno. A maioria dos restaurantes
escala por hábito, e hábito é a média de dezoito meses atrás.

Você já tem o dado para fazer isso sem comprar nada: venda por dia da semana e
por faixa de hora. Cruzar isso com a escala mostra em qual turno sobra gente e em
qual falta, e esses dois erros costumam conviver na mesma semana.

**Do 7shifts também, o rateio de gorjeta puxando direto do PDV.** Conta de
gorjeta feita na mão é fonte de conflito interno e de erro, e é semanal, o que
significa que consome tempo de gestão toda semana para sempre.

**Do Nory, a métrica única.** Nory não mede mão de obra e CMV separados. Mede
prime cost, a soma dos dois, contra uma meta. E o motivo é bom: os dois se
compensam. Automatizar preparo sobe o CMV e derruba a mão de obra. Produzir
interno faz o contrário. Olhar um sem o outro leva a decisão errada com
frequência.

---

## Camada 7 · Cliente

**Do SevenRooms, a regra e só a regra: nunca alugue o cliente.** O modelo do
OpenTable cobra de US$ 0,25 a US$ 1,00 por couvert que ele te manda. O SevenRooms
cobra assinatura e o dado é seu. Em volume, a diferença entre alugar e possuir é
o negócio inteiro.

Ferramenta enterprise não se justifica para casa independente. A regra se
justifica sempre: qualquer canal que te cobre por cliente entregue está te
alugando a sua própria base.

**Do SevenRooms e do Resy, o perfil de cliente com três campos que importam.**
Preferência, restrição alimentar e histórico de visita. Não precisa de CRM
para isso. Precisa de disciplina no momento da reserva e de um lugar para
guardar. Reconhecer o cliente na segunda visita é a coisa mais barata e de maior
impacto que um restaurante faz, e a que quase ninguém sustenta.

**Do Olo Engage, o valor de vida do cliente e o risco de churn.** Eles calculam
com ML. Você calcula com aritmética: frequência média, ticket médio, tempo desde
a última visita. Quem passou de duas vezes o intervalo normal está saindo. É uma
lista, não um algoritmo, e ela cabe numa consulta.

---

## Camada 8 · Inteligência

**Do Nory, o desenho todo.** É o produto mais bem pensado desta pesquisa e o que
mais se parece com o que a gente consegue construir aqui.

Nory não é painel. É um time de assistentes, um para previsão, um para escala, um
para compra, um para nota, um para folha e um para compliance, todos rodando
contra uma meta de prime cost. Os números divulgados são fortes: 95% a 97% de
acerto na previsão de demanda diária, queda de 10% a 20% no custo de mão de obra
nas primeiras oito semanas, cerca de 50% menos desperdício.

A diferença entre isso e um dashboard é a direção da conversa. O painel te mostra
que o CMV subiu. O agente te diz qual insumo subiu, quantos pratos ele afeta, o
que fazer nesta semana, e volta na semana seguinte para verificar se foi feito.

**É exatamente isso que eu construiria neste repositório**, com a vantagem de que
o Nory precisa generalizar para milhares de clientes e a gente não precisa
generalizar para ninguém.

---

## O stack, em uma tabela

| Camada | Onde eu ficaria | De quem eu roubaria a ideia | Custo |
|---|---|---|---|
| Frente de caixa | O PDV atual, até 2027 | Aloha (usabilidade como critério), Lightspeed (4 relatórios), SpotOn (handheld), Zig (CPF na comanda) | Zero |
| Cozinha | KDS atual | Colibri (SLA por prato e por estação), Square (fila única) | Zero a baixo |
| Canais | Canal próprio com cadastro único | Goomer e Olo (posse do cliente), Colibri (fila única), Sunday (QR de pagamento vira review) | Baixo |
| Custo | Construção própria sobre XML de NF-e | MarginEdge (motor inteiro), Apicbase (teórico vs real), Winnow (registro de descarte) | Zero, é trabalho |
| Financeiro | DRE operacional semanal | Restaurant365 (banco único), Toast Capital (conhecer o fluxo diário) | Zero, é trabalho |
| Gente | Escala por previsão | 7shifts (auto-escala, rateio de gorjeta), Nory (prime cost como meta única) | Zero, é trabalho |
| Cliente | Base própria | SevenRooms (nunca alugar), Resy (perfil de 3 campos), Olo (LTV por aritmética) | Zero, é disciplina |
| Inteligência | Agentes rodando contra meta | Nory (o desenho inteiro) | Zero, é aqui |

O ponto que salta da tabela: **quase tudo que importa não é compra, é
construção.** O software que falta no seu restaurante custa menos do que parece.
O que custa é a disciplina de registrar na fonte.

---

## A ordem de execução

Ordem importa mais que escopo. Cada fase precisa entregar valor sozinha, porque
projeto de tecnologia em restaurante morre na fase 2 quando a fase 1 não deu
resultado visível.

### Fase 0 · Esta semana, sem gastar nada

1. Confirmar com o fornecedor do PDV a adequação a IBS e CBS: `cClassTrib`,
   campos novos na NFC-e, e separação de salão contra delivery na emissão. Peça
   por escrito e peça a data. Este é o único item urgente de verdade.
2. Conferir a classificação tributária item a item do cardápio. Alimentação
   preparada tem redução de 40% na alíquota. Bebida alcoólica fica na padrão e
   ainda pega Imposto Seletivo. Na mesma comanda, a pizza e a cerveja andam
   por caminhos diferentes, e é o cadastro do produto que decide.
3. Ativar o registro de descarte: balança, três campos, motivos fechados.

### Fase 1 · Primeiros 30 dias

4. Os quatro relatórios do Lightspeed, construídos sobre a exportação do PDV:
   lucro por item, movimento em janelas de 15 minutos, performance por garçom,
   padrão de cancelamento e desconto.
5. Kasavana e Smith recalculado semanalmente, com o prato mudando de quadrante
   sozinho quando o custo muda.
6. QR Code de pagamento redirecionando para avaliação do Google.

### Fase 2 · 90 dias

7. O motor de XML: leitura da NF-e de entrada, casamento com insumo, atualização
   de custo e reprecificação automática da ficha técnica.
8. Teórico contra real semanal nos cinco a oito insumos que concentram o custo.
9. DRE operacional fechando toda segunda-feira.

### Fase 3 · 6 a 12 meses

10. Previsão de demanda por dia e por faixa de hora, alimentando a escala.
11. Prime cost como meta única, com acompanhamento semanal.
12. O agente do Nory, versão caseira: uma rotina semanal que lê venda, nota e
    contagem, produz o relatório de variação, aponta as três ações da semana e
    cobra as três da semana passada.

---

## O que eu não faria

**Não trocaria de PDV agora.** A janela é 2027, depois que a poeira do IBS e da
CBS assentar. Trocar sistema durante mudança fiscal é assumir dois riscos ao
mesmo tempo para resolver um problema que não é do PDV.

**Não pagaria por couvert.** Nenhum canal deveria cobrar por cliente entregue,
porque isso transforma a sua base em aluguel e o valor sobe justamente quando
você cresce.

**Não compraria plataforma completa de retaguarda.** Restaurant365, Crunchtime e
similares são infraestrutura de rede com dezenas de lojas, com contrato
plurianual e implantação pesada. Para casa independente, o mesmo resultado sai de
dado exportado mais construção própria, e sem contrato.

**Não rastrearia estoque de tudo.** Inventário completo semanal não se sustenta,
e um controle que não se sustenta é pior que nenhum, porque gera número errado
com cara de número certo. Cinco a oito insumos, sempre, é melhor que cinquenta,
às vezes.

**Não colocaria robô no WhatsApp antes de arrumar o cadastro.** Automação
construída sobre cardápio desatualizado escala o erro em vez do atendimento.

---

## Como saber se funcionou

Quatro números, medidos antes de começar e revisados toda semana. Se em noventa
dias eles não se moverem, o problema é o desenho, não a execução.

| Métrica | Por que essa |
|---|---|
| Prime cost (CMV + mão de obra) sobre a venda | A meta única do Nory. Os dois se compensam, então só a soma diz a verdade |
| Diferença entre CMV teórico e CMV real | O diagnóstico. Um CMV alto é sintoma, essa diferença é a causa |
| Tempo de prato por estação no pico | Onde a experiência quebra e o giro de mesa trava |
| Clientes identificados na base, e quantos voltaram | O ativo que ninguém constrói porque não aparece no DRE |
