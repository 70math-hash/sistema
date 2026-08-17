# Construir o próprio PDV

**Pesquisa de engenharia · 17 de agosto de 2026**

Terceiro documento da série. [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md)
mapeia o que o mercado vende. [`blueprint-stack.md`](blueprint-stack.md) diz o que roubar
de cada um pela lente de operação. Este aqui responde outra pergunta: **se a gente for
construir um sistema próprio a partir de 2027, o que exatamente precisa ser construído,
em que ordem, e o que é armadilha.**

## Como ler este documento

A pesquisa passou por verificação adversarial em três votos por afirmação. Muita coisa
não sobreviveu, e o motivo importa: a política de saída deste ambiente bloqueia acesso
direto a `gov.br`, `planalto.gov.br`, `developer.ifood.com.br`, `doc.toasttab.com`,
`projetoacbr.com.br` e à maioria dos sites de fornecedor. O que pôde ser conferido contra
código no GitHub ficou sólido. O que dependia de abrir uma página oficial ficou frágil,
e algumas afirmações foram derrubadas por falta de prova, não por prova em contrário.

Então cada afirmação daqui em diante vem marcada:

| Marca | Significa |
|---|---|
| **[confirmado]** | Verificado 3 a 0 contra fonte primária ou código-fonte |
| **[indício]** | Aparece em fonte confiável mas não foi possível reconferir |
| **[em aberto]** | Bloqueia decisão de arquitetura e precisa de resposta antes de virar premissa |

Preço de software e regra fiscal envelhecem rápido. A data no cabeçalho diz o quanto dá
para confiar nos números.

---

## 1. A tela de venda não é o projeto

O primeiro engano de quem pensa em construir um PDV é achar que o trabalho é a tela de
lançamento de comanda. Não é. A tela de venda é a parte fácil, e é a única parte que dá
para ver de fora, o que explica por que quase todo mundo subestima o resto.

O trabalho de verdade está em três lugares, e nenhum deles aparece na demonstração:

**Primeiro, sincronização confiável entre terminais quando a internet cai.** Não é
"salvar local e mandar depois". É decidir o que acontece quando dois garçons lançam item
na mesma mesa em terminais diferentes com o link caído, e o que acontece quando o
terminal que tinha a comanda mais recente é justamente o que queimou.

**Segundo, a camada fiscal.** Emissão, numeração sequencial, contingência, certificado
digital, e um alvo em movimento chamado reforma tributária que muda o layout do documento
exatamente na virada de 2027.

**Terceiro, homologações de terceiros.** iFood, casa TEF e SEFAZ. Cada uma é um portão
com gente do outro lado, prazo próprio, e a exigência de ter o aplicativo pronto antes de
liberar o acesso produtivo.

A implicação prática é dura e vale registrar antes de qualquer outra coisa: **as três
partes difíceis exigem aplicativo completo e funcionando antes de qualquer liberação de
produção.** Não existe caminho incremental que passe por elas. Ou o sistema está pronto,
ou ele não recebe pedido do iFood nem emite nota.

---

## 2. O que os grandes fazem, e o que dá para copiar

### Multi-loja: um token de parceiro, N lojas por cabeçalho **[confirmado]**

A Toast resolve multi-tenancy do jeito mais simples que existe, e é um padrão que vale
copiar. A autenticação é OAuth 2.0 client credentials, com o token obtido num
`POST /authentication/login`. Cada requisição escopada a restaurante carrega a loja-alvo
num cabeçalho HTTP, o `Toast-Restaurant-External-ID`, contendo o GUID da unidade. Omitir
o cabeçalho num endpoint que precisa dele devolve 400. Endpoints de nível de parceiro não
levam o cabeçalho e enumeram as lojas acessíveis sob aquele token.

Uma ressalva de quem for copiar. O fluxo da Toast desvia do RFC 6749 em detalhes:
o corpo é JSON com `clientId`, `clientSecret` e `userAccessType`, sem `grant_type`, e a
resposta vem aninhada em camelCase. Copie o conceito, não presuma conformidade estrita
com a especificação.

A lição de modelagem é que a identidade da loja não pertence ao token, pertence à
requisição. Isso mantém um único conjunto de credenciais por integração e deixa o
roteamento por loja explícito em cada chamada. Para a QT hoje é uma loja só, mas é a
decisão que decide se o sistema aceita a segunda unidade sem reescrita.

### O ecossistema é fechado por design **[confirmado]**

O acesso padrão às APIs da Toast é somente leitura. A própria documentação define escrita
como "POST, PUT, PATCH e DELETE, além de interação com APIs outbound", e diz que isso não
está incluído no acesso self-service. Escrever exige entrar no programa de parceiros, com
aplicação formal e certificação, ou negociar uma integração customizada. Certificação
específica ainda governa quais escopos são liberados.

Isto não é curiosidade sobre a Toast. É o padrão estrutural do setor, e o mesmo desenho
aparece no iFood. A conclusão que interessa: **construir o próprio PDV não elimina a
dependência de aprovação de terceiros, apenas muda de quem você depende.** Quem imagina
que sistema próprio significa autonomia está comprando a premissa errada.

### Retaguarda separada da transação **[indício]**

O padrão enterprise separa a camada transacional da camada analítica: o PDV grava a
venda, e o BI consome de outro lugar, com latência tolerada. A afirmação específica sobre
os nomes dos produtos Oracle não sobreviveu à verificação e não vou repeti-la como fato.
O princípio, no entanto, é o mesmo que o [`blueprint-stack.md`](blueprint-stack.md) já
defende pela via operacional: relatório não deve competir com venda pelo mesmo banco.

---

## 3. Offline-first é problema resolvido, mas não do jeito que parece

Este é o achado mais útil da pesquisa, e é o único bloco inteiramente verificado contra
código em branch principal, não contra material de marketing.

### O que o PowerSync entrega **[confirmado]**

O PowerSync faz sincronização bidirecional Postgres para SQLite. O aplicativo lê e escreve
direto num SQLite embarcado no terminal. As escritas locais são aplicadas sobre o último
checkpoint recebido do servidor e simultaneamente persistidas numa fila de upload, na
tabela `ps_crud`, que sobrevive a reinício do terminal. Se a rede cai, o SDK reenvia
sozinho quando ela volta, com retry padrão de 5 segundos.

A replicação é parcial e declarativa. As Sync Rules definem, em configuração, quais dados
descem para qual usuário e qual loja. Do lado do servidor, o serviço lê o WAL do Postgres
por replicação lógica padrão, com `CREATE_REPLICATION_SLOT ... LOGICAL pgoutput`, tratando
insert, update e delete linha a linha. É replicação lógica de prateleira, não CDC
proprietário, o que reduz bastante o risco de ficar preso ao fornecedor.

### As três ressalvas que decidem se serve **[confirmado]**

Nenhuma delas aparece no material comercial, e as três importam mais que o resto.

**O caminho de escrita não é automático.** O PowerSync só lê do Postgres diretamente.
Subir a escrita é código seu: você implementa `uploadData()` no cliente e um endpoint no
backend. Toda a resolução de conflito de comanda continua sendo lógica sua. O que a
ferramenta entrega é o transporte confiável, não a semântica.

**A fila é FIFO bloqueante.** A documentação é explícita: a fila não avança se o backend
não confirmar a mutação, e um erro de validação que devolva não-2xx faz o SDK repetir o
mesmo upload indefinidamente, travando o sync de tudo que veio depois. Traduzindo para o
salão: um pedido malformado numa terça-feira trava a subida de todos os pedidos
seguintes. Eles continuam gravados localmente, mas param de subir, e ninguém percebe até
o fechamento não bater. **Isso precisa de monitoramento explícito desde o dia um.**

**"Parcial" vale para o que desce, não para o que sobe.** A ingestão Postgres para o
serviço é full-table, com `CREATE PUBLICATION powersync FOR ALL TABLES`.

### O que ele não resolve **[confirmado]**

Numeração e sequência de documento fiscal, contingência de NFC-e, impressão ESC/POS e
TEF continuam sendo trabalho manual inteiro. A camada de sync resolve o transporte dos
dados de negócio. A parte brasileira do problema fica de fora, e é ela que dá trabalho.

### As bases open source examinadas não servem de fundação **[confirmado]**

Duas candidatas foram lidas contra o repositório, não contra o README de vitrine.

O **FloCafe** entrega regras tributárias como pacotes de dados assinados e versionados,
o que é uma boa decisão de arquitetura e vale copiar. Só que os pacotes oficiais cobrem
Índia e Tailândia, e a ausência do Brasil não é inferência do silêncio: a especificação do
motor diz textualmente que autorização fiscal não faz parte do pacote de imposto, e que
isso permanece como plugin de capacidade executável. Ou seja, o motor **calcula** tributo,
não **emite** documento. Existe interface em português do Brasil e zero ocorrência de
NFC-e, SAT, CF-e, MFE ou SEFAZ na documentação. Some-se que o projeto nasceu em maio de
2026 e tem 29 issues abertas: é jovem demais para virar fundação de algo que vai operar
caixa de restaurante.

O **POSR** tem a melhor modelagem de domínio de restaurante que apareceu na pesquisa, mas
tem um problema jurídico que elimina um cenário inteiro. Apesar de se anunciar como
"Open Source", é licenciado sob POSR Source Available License v1.0. O texto lido direto do
repositório permite modificar e operar para uso próprio, inclusive em múltiplas unidades
da mesma entidade legal, e contratar consultores externos. E proíbe, textualmente, vender
ou redistribuir como produto e oferecer como SaaS hospedado ou multi-tenant. O próprio
README admite ser um modelo source-available distinto de MIT ou Apache.

Para a QT usar internamente, tudo bem. **Para a QT algum dia vender o sistema a outros
restaurantes, está fechado.** É o tipo de detalhe que só aparece quando alguém abre o
arquivo LICENSE, e que custa caro descobrir tarde.

---

## 4. A camada fiscal é a decisão que trava todas as outras

### O que está confirmado

**O ACBr é chamável de stack moderna sem escrever Pascal. [confirmado]** Os componentes
são Object Pascal nativo, mas a ACBrLib os expõe como biblioteca compartilhada, DLL no
Windows e `.so` no Linux, em 32 e 64 bits, com convenções StdCall e Cdecl. Isso foi
conferido nos build modes do próprio `.lpi` e nos `{$IfDef STDCALL}` do código. O
repositório traz demos para C#, Java, Python, PHP, Node.js, C++, VB6, Visual FoxPro,
xHarbour e COBOL, e existe wrapper oficial em TypeScript para Node, atualizado em junho de
2026. Há inclusive um demo `ACBr.PDV` em C#. Os repositórios oficiais têm commits em
agosto de 2026, então o projeto está vivo.

**O split payment não é integração do PDV. [confirmado, confiança média]** A Plataforma
Pública do Split Payment é um hub entre operadores de arranjo de pagamento e prestadores
de serviço de pagamento eletrônico de um lado, e Receita Federal e Comitê Gestor do IBS do
outro. Quem segrega e recolhe CBS e IBS na liquidação financeira é o adquirente ou o PSP.
Software de PDV do comerciante não está na lista de obrigados, e a lista é enumerativa, o
que torna a inferência negativa sólida. Um repositório independente de toolkit de split
payment, criado em julho de 2026, confirma de fora do governo que a plataforma é restrita
a PSPs homologados.

Cuidado com uma ambiguidade de vocabulário: "adquirente" aqui é a credenciadora de
pagamento. A LC 214/2025 usa "adquirente" também no sentido de comprador, em outro
contexto. São coisas diferentes.

**Mas o PDV não fica sem trabalho. [confirmado, confiança média]** O valor de CBS e IBS
é segregado no pagamento eletrônico e recolhido direto ao fisco, sem passar pelo caixa do
fornecedor. Isso muda o fluxo de caixa e cria a obrigação de conciliar valor bruto vendido
contra valor líquido recebido. Optantes do Simples Nacional poderão ter IBS e CBS quitados
automaticamente na liquidação a partir de 2027, e o verbo é "poderão", faculdade e não
obrigação universal.

Quatro qualificações que mudam o tamanho do problema, e que precisam entrar em qualquer
projeção de caixa:

1. O split alcança apenas pagamento **eletrônico** em arranjos participantes. Venda em
   dinheiro fica de fora, o que ainda é material numa pizzaria.
2. Em 2027 a perna do IBS é de minimis, com alíquotas de teste de 0,05% estadual e 0,05%
   municipal até 2028. Na prática, "IBS e CBS" em 2027 é esmagadoramente CBS.
3. No modelo inteligente o valor segregado não equivale necessariamente ao tributo nominal
   cheio, porque existem créditos e uma perna de ajuste.
4. Especificação publicada em junho de 2026 vai iterar, e cronograma de reforma no Brasil
   historicamente escorrega.

### O que está em aberto e bloqueia decisão

Três perguntas. Nenhuma delas é detalhe, e as três precisam de resposta antes de escrever
a primeira linha do módulo fiscal.

**[em aberto] Qual é a licença real do ACBr, e ela permite linkar num PDV proprietário
sem abrir o código?** A afirmação de que seria LGPL foi refutada 0 a 3 por falta de
verificação. Não é que se tenha provado o contrário, é que ninguém conseguiu abrir o
arquivo. Enquanto isso não for lido direto do repositório, o ACBr não pode ser premissa
de arquitetura. E se a resposta for uma copyleft mais forte, o caminho muda inteiro.

**[em aberto] O ACBr cobre de fato NFC-e, SAT-CF-e paulista, MFE cearense, contingência
offline e certificado A1 e A3 na mesma stack, ou é preciso um emissor por regime?**
Refutada 1 a 2. A alternativa é terceirizar em Tecnospeed/PlugNotas, Focus NFe,
WebmaniaBR, nfe.io ou Nuvem Fiscal, e a comparação de custo por CNPJ por mês nunca foi
levantada.

**[em aberto] O split payment cobre cartão de crédito e débito na primeira fase, ou só
boleto, Pix, TED e TEF?** Refutada 1 a 2, e é a pergunta mais cara desta lista. Para uma
pizzaria, cartão é o meio dominante. Se cartão entra em 2027, o fluxo de caixa muda de
patamar já no primeiro ano. Se entra depois, o impacto é diferido e o desenho de
conciliação pode esperar.

### Uma divergência interna a resolver

O [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md) afirma que a
obrigatoriedade de IBS e CBS na NFC-e começou em 3 de agosto de 2026. A busca desta
pesquisa apontou datas diferentes, ligadas ao CRT: início de 2026 para Regime Normal e
início de 2027 para Simples Nacional e MEI, conforme a NT 2025.002. **[em aberto]**

As duas versões não podem estar certas ao mesmo tempo, e a diferença decide se a QT tem
urgência agora ou prazo até 2027. Isso precisa ser conferido direto no Portal da NF-e
antes de virar plano.

---

## 5. Integrações: o portão é o cronograma

### iFood

**Acknowledgment e idempotência são obrigatórios. [confirmado, confiança média]** É
preciso enviar `POST /events/acknowledgment` para todos os eventos recebidos logo após o
polling, com limite de 2000 IDs por requisição, dividindo em várias se necessário. Eventos
não confirmados são reentregues. A aplicação precisa descartar duplicatas. O ack vale para
todos os eventos, inclusive os tipos que o seu sistema não usa.

A consequência de engenharia é direta: **o pipeline de pedidos precisa de idempotência e
deduplicação por event ID desde o primeiro dia.** Não é otimização, é requisito, porque a
reentrega é comportamento normal do protocolo e não exceção.

Uma ressalva de escopo: essa obrigação pertence ao fluxo de **polling**. Existe também
entrega por webhook, onde o ciclo de ack e reentrega não opera do mesmo jeito.

**A homologação é portão de produção, não de desenvolvimento. [confirmado, confiança
média]** Só contas Profissionais com CNPJ são aceitas, e contas Pessoais ou de Estudante
com CPF são recusadas. O teste é conduzido sobre o aplicativo inteiro pronto, não apenas
sobre chamadas de API, tipicamente com demonstração dos cenários na interface do próprio
parceiro.

E aqui vai o detalhe que muda o sequenciamento de 2027, e que é fácil ler errado: **existe
ambiente de teste e merchant de sandbox antes da homologação.** O portão de CNPJ e
aplicativo pronto se aplica ao corte para produção, não ao começo do desenvolvimento. Dá
para construir e exercitar a integração inteira antes. Quem lê isso errado adia o início
do trabalho por um ano sem necessidade.

**[em aberto]** A afirmação de que o polling precisa ocorrer a cada 30 segundos e de que a
loja perde status ONLINE se o polling parar foi refutada 0 a 3, de novo por bloqueio de
acesso. Ela aparece de forma consistente em várias fontes secundárias e é provavelmente
verdadeira, mas não vou tratá-la como fato. Se for, muda a arquitetura: significa que o
serviço de polling tem que viver na nuvem, sempre ligado, e não pode depender do PC do
caixa estar aceso.

### Open Delivery, que é a peça mais subestimada **[indício]**

O Open Delivery é o padrão aberto liderado pela Abrasel que normaliza publicação de
cardápio e recebimento de pedido entre PDVs, marketplaces e plataformas. É a resposta
direta ao problema de N vezes M integrações.

Três características que decidem como usá-lo. Primeiro, **não existe servidor central nem
baseURL**: cada empresa que adota hospeda os próprios endpoints. Aderir significa
implementar e operar a API, não consumir a de terceiro. Segundo, **não existe
`POST /orders`**: o pedido nasce na plataforma, é anunciado por evento `CREATED`, e o
sistema busca o snapshot em `GET /orders/{orderId}`, que é a fonte de verdade do status.
Eventos são fatos imutáveis, deduplicados por `eventId`, e podem chegar fora de ordem.
Terceiro, a v1.7.1 de agosto de 2026 adicionou `billingAddress` no objeto `takeout` para
cumprir o Ajuste SINIEF nº 9/2026, que passou a exigir endereço de cobrança em pedido de
retirada para permitir emissão de NFC-e.

Esse terceiro ponto é o mais revelador de todos: **o padrão de delivery brasileiro já
carrega requisito fiscal brasileiro dentro do payload do pedido.** Fiscal e integração não
são camadas separadas aqui, e quem desenhar como se fossem vai descobrir isso tarde.

A v2.0.0-rc está em release candidate desde julho de 2026, trocando o escopo único
`od.all` por escopos granulares. A v1.7.x segue sendo produção. Para quem começa em 2027,
é alvo móvel.

**A decisão de arquitetura que sai daí:** modelar o domínio interno de pedido no contrato
Open Delivery e escrever adaptadores por marketplace, em vez de modelar em cima do JSON
específico do iFood. Um contrato canônico, N adaptadores finos.

---

## 6. Pagamento: a única resposta é não construir

No Brasil o PDV não fala com a adquirente. Fala com uma casa TEF, que fala com Stone,
Cielo ou Rede. O conjunto de casas TEF homologadas é fechado, e Stone e Rede exigem
homologação técnica antes de qualquer implantação em produção. **[indício]**

Do lado global, a lógica que confirma o caminho é o modelo semi-integrado: o aplicativo de
PDV opera um terminal certificado de terceiro sem que dado de cartão passe pelo software
do desenvolvedor, e o fornecedor do terminal absorve certificação EMV e escopo PCI.
**[indício]**

A conclusão é a mesma pelos dois lados, e é a mais confortável desta pesquisa inteira:
**integrar por pinpad certificado elimina a certificação mais cara do projeto.** Não existe
cenário em que valha a pena tocar em dado de cartão. Esta é a decisão que transforma
"impossível para um restaurante" em "difícil mas viável".

---

## 7. Build versus buy, sem romantismo

Os números levantados não sobreviveram à verificação e nenhum preço datado passou, então
trato tudo abaixo como ordem de grandeza e não como fato. **[indício]**

O limiar que aparece na literatura é de porte: abaixo de cinco unidades, a solução de
prateleira quase sempre vence, e entre cinco e quinze a conta fica apertada. A QT é uma
unidade. O custo total de propriedade costuma exceder o orçamento inicial de
desenvolvimento em 40% a 60%. Tratar offline como funcionalidade posterior custa caro em
refatoração, e o caminho correto é local-first desde o dia zero. E o item que mais pesa
numa operação de uma casa só: hora de PDV parado tem custo alto e imediato, e construir o
próprio transfere para o dono a obrigação de plantão na sexta à noite, que é justamente o
que a assinatura de um fornecedor embute.

Este é o contra-argumento honesto, e ele é forte. Mas ele responde a uma pergunta que não
é exatamente a nossa, e é aí que a conversa fica interessante.

---

## 8. O que eu construiria, e o que eu não construiria

A pesquisa de engenharia chega, por outro caminho, na mesma conclusão do
[`blueprint-stack.md`](blueprint-stack.md), e a convergência é o achado mais forte do
conjunto.

Repare no que a pesquisa mostrou: as partes genuinamente difíceis de um PDV são fiscal,
TEF e integração de marketplace. E essas três são exatamente as partes **comoditizadas**,
que qualquer fornecedor entrega e onde não existe diferenciação nenhuma. Já as partes
genuinamente diferenciadoras, custo real por prato, previsão de demanda, o agente que diz
o que fazer nesta semana, são exatamente as que **ninguém vende bem** e que não dependem
de homologação de ninguém.

Construir um PDV do zero é gastar o orçamento inteiro nas três partes onde o melhor
resultado possível é empatar com o mercado.

### A recomendação

**Camada 0, o PDV como eletrodoméstico fiscal.** Manter um sistema de terceiro para
emitir nota, passar cartão e receber pedido de marketplace. Com um único requisito
inegociável, que passa a ser o critério número um de escolha de fornecedor: **exportação
completa dos dados, de preferência por API.** Se o fornecedor atual não entrega isso, esse
é o motivo para trocar, e é o único que justifica troca.

**Camada 1, a espinha de dados, que é nossa.** Um repositório de eventos que ingere venda
item a item, XML de NF-e de entrada, e contagem de estoque. É aqui que mora o valor, é
aqui que não existe homologação, e é aqui que dá para começar em 2027 sem pedir licença a
ninguém.

**Camada 2, a inteligência.** Já está desenhada no `blueprint-stack.md`: o motor de XML
que reprecifica ficha técnica sozinho, Kasavana e Smith contínuo, teórico contra real nos
insumos que concentram custo, DRE operacional na segunda-feira, e o agente semanal.

**E se depois disso ainda fizer sentido ter PDV próprio**, aí sim, e nesta ordem, que não
é negociável: microserviço fiscal primeiro, com ACBr ou emissor SaaS, porque é o que
trava tudo. Depois captura de pedido offline-first. Depois KDS. Marketplace por último,
via contrato Open Delivery. Nunca ao contrário, porque cada etapa depende da anterior
estar estável, e a tela de venda é a única que dá para adiar sem custo.

### O atalho que a pesquisa revelou

Tem um caminho intermediário que não estava no radar e que vale investigar com carinho.

Como o Open Delivery é padrão aberto onde **você hospeda os endpoints**, dá para construir
um sistema que fala Open Delivery e recebe pedido de marketplace **sem ser um PDV
completo**. Isso quebra o problema em pedaços com valor próprio: cada etapa entrega algo
funcionando em produção, em vez de exigir o sistema inteiro pronto antes da primeira
homologação.

É a única rota incremental que apareceu numa pesquisa em que todo o resto é tudo ou nada.
**[em aberto]** Precisa ser validada contra a especificação real e contra quem já
implementa o padrão no Brasil.

---

## 9. O que precisa ser respondido antes de 2027

Em ordem de quanto cada uma trava o resto.

1. **O Altec exporta os dados?** Tem API documentada? Dá para puxar venda item a item,
   histórico e cadastro? Esta é a primeira pergunta a fazer, para eles, por escrito.
   Ela decide o cronograma inteiro, porque sem dado não existe camada 1.
2. **Licença real do ACBr e cobertura por modelo fiscal.** Ler o arquivo LICENSE direto do
   repositório. Sem isso, o módulo fiscal não sai do papel.
3. **Split payment cobre cartão na primeira fase?** Decide a projeção de caixa de 2027.
4. **A data real da obrigatoriedade de IBS e CBS na NFC-e para o regime da QT.** Resolve a
   divergência entre os dois documentos deste repositório e diz se existe urgência agora.
5. **Preço atual, em reais, de Saipos, Consumer, Teknisa, Zig, Goomer e do próprio
   Altec** para uma operação deste porte. Nenhum preço datado sobreviveu à verificação, e
   sem eles não existe conta de build versus buy honesta.
6. **Requisitos de webhook do iFood**, além do polling, e o que o sandbox permite
   exercitar antes da homologação. Sem isso não dá para sequenciar 2027 direito.

---

## Nota de método

Seis ângulos de busca, 36 fontes localizadas, 29 lidas, 63 afirmações extraídas, 25
submetidas a verificação adversarial em três votos, 12 confirmadas e 13 refutadas.

A taxa de refutação é alta e a causa principal é ambiental, não metodológica: o bloqueio
de saída impediu reabrir as fontes primárias mais importantes. As afirmações verificadas
contra código no GitHub, que era o único canal aberto, são as mais robustas do conjunto,
e não por acaso são as que sustentam as seções 3 e 4.

O material bruto, com as 63 afirmações e as citações literais, está em
[`fontes/bastidores-pesquisa.md`](fontes/bastidores-pesquisa.md).

Duas advertências que valem para a leitura inteira. Citações do iFood e do gov.br foram
recuperadas em inglês embora as páginas sejam em português, o que significa que são
traduções de recuperação e não texto literal. E a camada de reforma tributária é a mais
volátil de todas, com documentação técnica publicada dois meses antes desta pesquisa para
um regime que começa a valer em 2027.

Nada aqui é decisão tomada. É material para decidir.
