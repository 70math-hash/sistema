# Construir o próprio PDV

**Pesquisa de engenharia · 17 de agosto de 2026**

Terceiro documento da série. [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md)
mapeia o que o mercado vende. [`blueprint-stack.md`](blueprint-stack.md) diz o que roubar
de cada um pela lente de operação. Este aqui responde outra pergunta: **se a gente for
construir um sistema próprio a partir de 2027, o que exatamente precisa ser construído,
em que ordem, e o que é armadilha.**

Complemento comercial em [`fornecedores-br-precos-e-apis.md`](fornecedores-br-precos-e-apis.md),
com preço e grau de abertura de 20 fornecedores brasileiros.

## Como ler este documento

A pesquisa rodou em duas ondas. A primeira passou por verificação adversarial em três
votos e derrubou 13 de 25 afirmações. A segunda descobriu que boa parte dessas quedas era
artefato do ambiente: a política de saída bloqueia `gov.br`, `developer.ifood.com.br`,
`projetoacbr.com.br`, `altec.ws` e a maioria dos sites de fornecedor, então os
verificadores não conseguiam reabrir a fonte e derrubavam por falta de prova. Reverifiquei
as cinco mais suspeitas pelo canal que funciona, que é ler código direto no GitHub.
**Quatro voltaram confirmadas e uma voltou confirmada em seis de sete elementos.**

Cada afirmação vem marcada:

| Marca | Significa |
|---|---|
| **[lido]** | Arquivo ou página efetivamente aberta. Na prática, código no GitHub ou dado nosso |
| **[indício]** | Veio de resumo de busca. Não é citação literal |
| **[em aberto]** | Bloqueia decisão e precisa de resposta antes de virar premissa |

Preço de software e regra fiscal envelhecem rápido. A data no cabeçalho diz o quanto dá
para confiar nos números.

---

## 1. A tela de venda não é o projeto

O primeiro engano de quem pensa em construir um PDV é achar que o trabalho é a tela de
lançamento de comanda. Não é. A tela de venda é a parte fácil, e é a única parte que dá
para ver de fora, o que explica por que quase todo mundo subestima o resto.

O trabalho de verdade está em três lugares, e nenhum deles aparece na demonstração.
Sincronização confiável entre terminais quando a internet cai, que não é "salvar local e
mandar depois" mas decidir o que acontece quando dois garçons lançam item na mesma mesa
com o link caído. A camada fiscal, com emissão, numeração, contingência e um alvo em
movimento chamado reforma tributária. E as homologações de terceiros, cada uma um portão
com gente do outro lado e prazo próprio.

A implicação prática vale registrar antes de tudo: **as três partes difíceis exigem
aplicativo completo e funcionando antes de qualquer liberação de produção.**

---

## 2. O que os grandes fazem, e o que dá para copiar

### Multi-loja: um token de parceiro, N lojas por cabeçalho **[lido]**

A Toast resolve multi-tenancy do jeito mais simples que existe. Autenticação OAuth 2.0
client credentials, token obtido num `POST /authentication/login`, e cada requisição
escopada a restaurante carrega a loja-alvo no cabeçalho `Toast-Restaurant-External-ID`
com o GUID da unidade. Omitir o cabeçalho onde ele é exigido devolve 400. Endpoints de
nível de parceiro não levam o cabeçalho e enumeram as lojas acessíveis sob aquele token.

Uma ressalva para quem copiar: o fluxo desvia do RFC 6749. O corpo é JSON com `clientId`,
`clientSecret` e `userAccessType`, sem `grant_type`, e a resposta vem aninhada em
camelCase. Copie o conceito, não presuma conformidade com a especificação.

A lição de modelagem é que **a identidade da loja não pertence ao token, pertence à
requisição.** Para a QT hoje é uma loja só, mas é a decisão que define se o sistema aceita
a segunda unidade sem reescrita.

### O ecossistema é fechado por design **[lido]**

O acesso padrão às APIs da Toast é somente leitura. A documentação define escrita como
"POST, PUT, PATCH e DELETE, além de interação com APIs outbound", e diz que isso não está
incluído no acesso self-service. Escrever exige entrar no programa de parceiros, com
aplicação formal e certificação, ou negociar integração customizada.

Não é curiosidade sobre a Toast, é o padrão estrutural do setor, e reaparece igual no
iFood. A conclusão que interessa: **construir o próprio PDV não elimina a dependência de
aprovação de terceiros, apenas muda de quem você depende.**

---

## 3. Offline-first é problema resolvido, mas não do jeito que parece

Bloco inteiramente verificado contra código em branch principal.

### O que o PowerSync entrega **[lido]**

Sincronização bidirecional Postgres para SQLite. O aplicativo lê e escreve direto num
SQLite embarcado no terminal. As escritas locais são aplicadas sobre o último checkpoint
recebido e simultaneamente persistidas numa fila de upload, na tabela `ps_crud`, que
sobrevive a reinício do terminal. Se a rede cai, o SDK reenvia sozinho quando ela volta,
com retry padrão de 5 segundos.

A replicação é parcial e declarativa. As Sync Rules definem, em configuração, quais dados
descem para qual loja. Do lado do servidor, o serviço lê o WAL do Postgres por replicação
lógica padrão, com `CREATE_REPLICATION_SLOT ... LOGICAL pgoutput`. É replicação lógica de
prateleira, não CDC proprietário, o que reduz bastante o risco de ficar preso.

### As três ressalvas que decidem se serve **[lido]**

Nenhuma aparece no material comercial, e as três importam mais que o resto.

**O caminho de escrita não é automático.** O PowerSync só lê do Postgres diretamente.
Subir a escrita é código seu, com `uploadData()` no cliente e um endpoint no backend. A
resolução de conflito de comanda continua sendo lógica sua. A ferramenta entrega
transporte confiável, não semântica.

**A fila é FIFO bloqueante.** A documentação é explícita: a fila não avança se o backend
não confirmar a mutação, e um erro que devolva não-2xx faz o SDK repetir o mesmo upload
indefinidamente, travando tudo que veio depois. Traduzindo para o salão: um pedido
malformado numa terça trava a subida de todos os seguintes. Eles continuam gravados
localmente, mas param de subir, e ninguém percebe até o fechamento não bater. **Isso
precisa de monitoramento explícito desde o dia um.**

**"Parcial" vale para o que desce, não para o que sobe.** A ingestão para o serviço é
full-table, com `CREATE PUBLICATION powersync FOR ALL TABLES`.

### As bases open source examinadas **[lido]**

Duas candidatas foram lidas contra o repositório clonado, não contra o README de vitrine.

O **FloCafe** é MIT de verdade, confirmado no `/LICENSE` e no `package.json`, e a stack
confere: Electron 43, Express 5, Next.js 16.2.12 com React 19, better-sqlite3 13 com
`db.pragma('journal_mode = WAL')` explícito em `main/db.ts:621`, e `ws` 8 para WebSocket.

Duas correções sobre o que se lê por aí. A impressão **não** usa `node-thermal-printer`,
apesar de o README do próprio projeto afirmar isso na tabela de stack. A biblioteca não
está no `package-lock.json`, e o código a cita como a abordagem **descartada**: um
comentário em `main/printers/thermal.ts:1839` explica que a interface dela entrega o
documento a um driver que a impressora térmica não entende, e que escrever no spooler com
datatype RAW é o caminho documentado. O que se usa de fato é
`@point-of-sale/receipt-printer-encoder`, com transporte RAW via C# compilado em runtime
no Windows e via CUPS no Linux. **É um bom exemplo de por que ler o lockfile e não o
README.**

A segunda correção é de escopo: a especificação do motor diz textualmente que autorização
fiscal não faz parte do pacote de imposto. O FloCafe **calcula** tributo, não **emite**
documento, e os pacotes cobrem Índia e Tailândia. Existe interface em português do Brasil
e zero ocorrência de NFC-e, SAT ou SEFAZ. Como fonte de padrões de arquitetura é útil.
Como fundação fiscal, não existe.

O **POSR** tem a melhor modelagem de domínio que apareceu, e um problema jurídico que
elimina um cenário inteiro. Apesar de se anunciar "Open Source", é POSR Source Available
License v1.0. Permite modificar e operar para uso próprio, inclusive em várias unidades da
mesma entidade legal. E proíbe, textualmente, vender ou redistribuir como produto e
oferecer como SaaS hospedado ou multi-tenant. O próprio README admite ser modelo
source-available distinto de MIT ou Apache. **Para uso interno da QT, tudo bem. Para algum
dia vender o sistema, está fechado.**

---

## 4. A camada fiscal, que era a decisão travada e agora tem resposta

### O que mudou desde a primeira onda

Quatro coisas, e todas mudam o desenho.

**SAT e MFe morreram em 01/01/2026. [indício, fonte dupla]** Em São Paulo, a Portaria SRE
nº 79/2024 permitiu CF-e-SAT só até 31/12/2025 e revogou a Portaria CAT 147/2012, sem
prorrogação. No Ceará, o Decreto nº 36.417/2025 bloqueou novas ativações de MFE em
novembro de 2025, encerrou o suporte da SEFAZ-CE em janeiro de 2026 e bloqueou a emissão
de CF-e em 28/01/2026.

Para um PDV **novo**, isso apaga duas perguntas da lista de requisitos. "Cobre SAT?" e
"cobre MFe?" viram irrelevantes para emissão, e ficam só para leitura de histórico. **O
requisito real é NFC-e modelo 65, mais contingência offline, mais NT 2025.002.**

**A licença do ACBr é LGPL 2.1 e permite PDV proprietário. [lido]** Isto estava travando a
decisão inteira. O cabeçalho de `Fontes/ACBrComum/ACBrBase.pas` diz, palavra por palavra,
que a biblioteca pode ser redistribuída sob os termos da LGPL "versão 2.1 da Licença, ou
qualquer versão posterior". O mesmo cabeçalho aparece idêntico em `ACBrNFe.pas`,
`ACBrPosPrinter.pas` e `ACBrTEFD.pas`. O `LICENSE` da organização oficial no GitHub traz
o texto LGPL 2.1 integral em 504 linhas, e a seção 6 permite combinar ou linkar uma obra
que use a biblioteca e distribuí-la sob termos próprios.

**Mas tem uma condição que quase todo resumo omite, e que decide a arquitetura.** A seção
6 exige cumprir uma de cinco alternativas. Como os componentes ACBr são Pascal compilado
**estaticamente** dentro do executável, a via limpa 6b, que é usar mecanismo de biblioteca
compartilhada, não se aplica ao uso clássico. Na prática, **quem quer código fechado sem
obrigações extras consome via ACBrLib, a DLL ou `.so`, que satisfaz a 6b diretamente.**
Não existe cláusula de exceção de linking adicional no projeto, então as obrigações da
seção 6 valem integralmente. Também é exigido que o seu contrato de uso permita
modificação pelo cliente e engenharia reversa para depurar, o que conflita com EULA que
proíba engenharia reversa de forma absoluta.

**O ACBrPosPrinter existe e vive no mesmo binário do emissor. [lido]** O componente está
em `Fontes/ACBrSerial/ACBrPosPrinter.pas`, com enum de modelos cobrindo Epson, Bematech,
Daruma, Elgin, Diebold, Star, ZJiang, GPrinter e Datecs. E o DataModule da própria
ACBrLibNFe já o instancia: `ACBrLibNFeDataModule.pas` declara
`ACBrPosPrinter1: TACBrPosPrinter` e liga o DANFE NFC-e em ESC/POS quando
`TipoRelatorioBobina = tpEscPos`. Emissão fiscal e impressão térmica no mesmo lugar.

**O split payment não cobre cartão na v1.0. [indício, convergência de 6 buscas]** O Manual
de Integração v1.0 contempla seis arranjos: boleto, Pix Dinâmico, Pix Automático, Pix
Estático, TED e TEF. Cartão de crédito, débito, pré-pago e voucher ficaram para fase
posterior, **sem data**. Cuidado com a leitura: o Decreto nº 12.955/2026 inclui cartão
expressamente entre os arranjos sujeitos ao split. O que foi adiado é a integração
técnica, não a sujeição. Ler como "cartão está fora do split payment" seria erro material.

### O que isso resolve, e a prova de risco que apareceu junto

A resposta é **arquitetura híbrida: ACBr ou ACBrLib local como núcleo, mais API comercial
como canal de transmissão e fallback.** O raciocínio tem quatro pernas.

**Contingência offline é o requisito que separa as opções, e API cloud pura não atende.**
Uma API em nuvem resolve "a SEFAZ caiu". Não resolve "a internet do restaurante caiu na
sexta às 21h". Só componente rodando local resolve isso.

**A Nuvem Fiscal foi desativada em 31/07/2026, com aviso de 90 dias. [indício]** Estava
operando normalmente em abril e não existe mais em agosto. É a prova empírica de que
depender de um único endpoint de terceiro para toda a emissão significa que a
descontinuidade dele para o seu faturamento.

**O ACBr cobre mais do que qualquer SaaS, com licença zero. [lido]** NF-e, NFC-e,
CF-e-SAT, MFe-CE, NFS-e com 420 arquivos de provedores municipais, CT-e, MDF-e, BP-e,
NFCom, NF3e, além de `ACBrTEFD` para TEF, `ACBrPIXCD` para Pix com QR dinâmico,
`AbecsPinpad` e `ACBrOpenDelivery`.

**Numeração fica sob controle local.** Delegar numeração ao fornecedor é conveniente até o
dia em que você precisa emitir offline e reconciliar faixas. Mantenha número e série
persistidos localmente, com série dedicada para contingência.

Como parceiro comercial de transmissão, a **Focus NFe** é a única com preço público e
previsível, em R$ 109,00 por mês com 200 documentos mais R$ 0,65 por documento extra, sem
setup e sem fidelidade, com contingência offline automática. **[indício]**

### A armadilha de versão, que é o item mais fácil de errar **[lido]**

O espelho do ACBr no GitHub declara conformidade com a **NT 2025.002 versão 1.20**, de
01/08/2025. A NT vigente está na **v1.51**. São doze meses e meio de defasagem, e eles
atravessam justamente o go-live do IBS e da CBS.

O espelho `frones/ACBr` está congelado. **Quem for usar ACBr precisa baixar o trunk2
direto do SVN oficial ou o instalador, não o GitHub.** E vale a regra geral: "suporta a NT
2025.002" sem número de versão não significa nada. O `sped-nfe` em PHP declara v1.01, o
`node-sped-nfe` traz o schema PL_010b_V1.30, e a NT está em v1.51.

O lado bom: o ACBr já implementa `TcClassTrib` com 130 códigos, de `ct000001` a
`ct830001`, e `TCSTIBSCBS` com 17 CSTs, escrevendo as tags `UB12`, `UB13`, `UB35`, `UB83`
e os grupos `gIBSCBS`, `gIBSUF`, `gIBSMun`, `gCBS`. Tudo exposto no `IniWriter` e no
`IniReader`, **o que significa que um PDV proprietário integrando via ACBrLib preenche os
campos da reforma sem tocar em Pascal.**

### A divergência de datas, resolvida

O [`sistemas-para-restaurantes-2026.md`](sistemas-para-restaurantes-2026.md) dizia 3 de
agosto de 2026. Este documento apontava datas ligadas ao CRT. **Os dois estavam
parcialmente certos, e a NT mudou no meio do caminho. [indício]**

A NT v1.40, de 20/05/2026, marcava 03/08/2026 como a data em que documento de regime
regular sem grupo IBS/CBS deixaria de ser autorizado. A **NT v1.51, de 01/08/2026,
prorrogou as validações para 01/09/2026 e, especificamente para a regra UB12-10, removeu a
data, deixando como implementação futura sem novo prazo.** Como hoje é 17 de agosto, a
leitura da v1.51 prevalece.

O que não mudou: a obrigação legal de destaque existe desde janeiro de 2026. O que se
prorrogou foi o travamento técnico na autorização, não a obrigação.

**E aqui a resposta é o pior cenário possível de cronograma: a QT é Lucro Real, ou seja,
CRT 3, Regime Normal.**

A dispensa durante 2026 vale para CRT 1, 2 e 4, que são Simples Nacional e MEI, e que só
entram em 04/01/2027 pelo art. 348 da LC 214/2025. **A QT não está nesse grupo.** Para o
Regime Normal a obrigatoriedade começou no início de 2026, e a obrigação legal de destaque
de IBS e CBS na NFC-e **já existe hoje**. O que a NT v1.51 prorrogou foi o travamento
técnico na autorização, que é a rejeição que impede o documento de ser autorizado, não a
obrigação de emitir com os campos.

Duas consequências, e as duas invertem o que eu tinha escrito antes.

**A primeira é operacional e é para agora, não para 2027.** A NFC-e da QT deveria estar
saindo com os grupos `gIBSCBS`, `gIBSUF`, `gIBSMun` e `gCBS` preenchidos, e com `CST` mais
`cClassTrib` cadastrados por produto. A pergunta urgente virou: **o Altec já emite assim?**
Se ele ainda não emite, isso não é risco futuro, é exposição corrente, e vira o item mais
urgente da lista inteira deste documento. **[em aberto]**

**A segunda é de projeto.** Um PDV construído a partir de 2027 para um contribuinte de
Lucro Real nasce tendo que emitir no layout completo da reforma desde o primeiro dia. Não
existe fase de carência para aprender o layout com volume baixo, que é o alívio que um
optante do Simples teria. Isso reforça a recomendação da seção 8: a camada fiscal é o
primeiro módulo a ser construído, não o último, e usar emissor pronto em vez de escrever o
XML na mão deixa de ser conveniência e passa a ser proteção.

Uma nota lateral que ajuda no resto do desenho: como Lucro Real, a QT toma crédito sobre
as aquisições sujeitas a IBS e CBS pelo art. 57, o que torna a captura estruturada do XML
de NF-e de entrada duplamente valiosa. O mesmo dado que alimenta o custo de ficha técnica
alimenta o crédito. Já o art. 276 continua valendo contra: o cliente pessoa jurídica não
toma crédito da refeição.

### O regime de bares e restaurantes vira requisito de cadastro **[indício]**

A LC 214/2025, arts. 273 a 276, dá redução de 40% nas alíquotas de IBS e CBS no
fornecimento de alimentação. A alíquota efetiva citada gira em torno de 16,7%, derivada de
27,91% vezes 0,60, mas **27,91% é estimativa do CGIBS sem caráter normativo** e está acima
do teto de 26,5% da própria LC. A alíquota de referência oficial ainda não foi fixada.

O que fica de fora do regime: bebidas **alcoólicas**, ainda que preparadas na casa, que
pegam alíquota cheia e Imposto Seletivo a partir de 2027, e bebidas não alcoólicas
compradas prontas de terceiros.

A gorjeta fica fora da base se repassada integralmente ao empregado e se não exceder 15%.
**A taxa usual de 10% está dentro do teto.** O risco é probatório: chamar de "taxa de
serviço" não basta, é preciso demonstrar o repasse. E há divergência doutrinária não
resolvida sobre se, acima de 15%, tributa-se só o excedente ou perde-se a exclusão toda.

No delivery por plataforma, os valores retidos pelo marketplace ficam fora da base.

E o ponto que muda o motor de preço: **IBS e CBS são calculados por fora**, ao contrário
de ICMS, ISS, PIS e Cofins. O divisor `1 − carga` do método por dentro deixa de valer, e
todo o markup precisa ser recalculado.

**Tradução para software:** a comanda passa a ter tratamento tributário distinto por item.
O PDV precisa carregar `CST` mais `cClassTrib` **por produto**. Pizza e suco da casa num
enquadramento, cerveja e vinho em outro, refrigerante em lata possivelmente num terceiro,
gorjeta como item separado. Isso não é configuração, é modelagem de cadastro.

---

## 5. Integrações

### iFood: contrato conhecido e não negociável **[lido em SDK, indício na doc]**

A afirmação sobre polling, que a primeira onda tinha derrubado, voltou confirmada. A prova
veio de código aberto: o repositório `cleitonleonel/Pyfood` chama
`GET /order/v1.0/events:polling` num laço com `await asyncio.sleep(30)`, e faz
`POST /v1.0/events/acknowledgment`. O README de `xxdannilinxx/integracao-ifood-js` diz
"buscar por novos eventos a cada 30 segundos". A doc oficial, por snippet convergente de
quatro consultas, confirma que a validação `is-connected` significa "polling recebido nos
últimos 30 segundos" e que sem polling regular a loja é marcada offline.

| Requisito | Detalhe |
|---|---|
| Consumo de eventos | `GET /order/v1.0/events:polling` em `merchant-api.ifood.com.br`, a cada 30s, ou webhook com KEEPALIVE |
| Acknowledgment | `POST /v1.0/events/acknowledgment`, obrigatório, até 2000 IDs por requisição |
| Rate limit | 1 requisição a cada 30s por token. Acima disso, HTTP 429 e bloqueio temporário |
| Presença | Polling para, loja fica offline, para de receber pedido |
| Homologação | Só conta CNPJ. Teste sobre o aplicativo inteiro, não sobre chamadas de API |

Três correções de precisão. O caminho não é literalmente `/polling`. Polling **não** é
obrigatório: existe webhook, e nesse modo a presença é mantida por KEEPALIVE que o iFood
envia ao endpoint do parceiro. E os 30 segundos são simultaneamente o piso exigido para
presença e o teto do rate limit, então polling mais agressivo atrapalha em vez de ajudar.

A consequência arquitetural: **um worker resiliente, com backoff, que não morre junto com
a interface do caixa.** Se o polling estiver acoplado à tela e o operador fechar o app, a
loja cai. É o erro clássico.

E existe sandbox antes da homologação. **O portão de CNPJ e aplicativo pronto se aplica ao
corte para produção, não ao começo do desenvolvimento.** Quem lê errado adia o início do
trabalho por um ano sem necessidade.

Um requisito fiscal que quase todo mundo esquece: a comissão retida pelo marketplace fica
fora da base de IBS e CBS. Isso exige que o pedido carregue, no modelo de dados, a
separação entre valor repassado e valor retido.

### Open Delivery, e uma descoberta que muda o plano **[lido]**

O padrão da Abrasel normaliza cardápio e pedido entre PDVs e plataformas. Não existe
servidor central nem baseURL: cada empresa hospeda os próprios endpoints. Não existe
`POST /orders`: o pedido nasce na plataforma, é anunciado por evento `CREATED`, e o
sistema busca o snapshot em `GET /orders/{orderId}`, que é a fonte de verdade do status.
Eventos são imutáveis, deduplicados por `eventId`, e podem chegar fora de ordem. A v1.7.1
adicionou `billingAddress` no `takeout` para cumprir o Ajuste SINIEF nº 9/2026, que exige
endereço de cobrança em pedido de retirada para permitir NFC-e.

Esse último ponto é o mais revelador: **o padrão de delivery brasileiro já carrega
requisito fiscal dentro do payload do pedido.** Fiscal e integração não são camadas
separadas aqui.

E a descoberta: **o ACBr já tem `Fontes/ACBrOpenDelivery/`.** Existe implementação LGPL do
padrão pronta para avaliar. Com uma ressalva concreta: `Projetos/ACBrLib/Fontes/` **não**
tem ACBrLib para OpenDelivery, então o módulo só é acessível na suíte de componentes
Pascal, não como DLL. Se a arquitetura for ACBrLib dinâmica, que é o caminho que resolve a
questão de licença, isso é uma incompatibilidade a resolver.

### Rappi e o resto **[em aberto]**

`dev-portal.rappi.com` e `developer-food.99app.com` estão bloqueados e não foi coletada
nenhuma evidência técnica. Sabe-se apenas, por terceiros, que Altec, Menew, Saipos, Yooga
e Colibri Hub integram Rappi. Não vou fingir que temos base para recomendar aqui.

---

## 6. Pagamento: não construir, e não amarrar

No Brasil o PDV não fala com a adquirente, fala com uma casa TEF. Do lado global, a
mesma lógica aparece no modelo semi-integrado, em que o aplicativo opera um terminal
certificado de terceiro sem que dado de cartão passe pelo software, e o fornecedor do
terminal absorve certificação EMV e escopo PCI. **[indício]**

**Integrar por pinpad certificado elimina a certificação mais cara do projeto.** É a
decisão que transforma "impossível para um restaurante" em "difícil mas viável".

O ACBr entrega os componentes prontos e sob LGPL: `ACBrTEFD` para TEF, `ACBrPIXCD` para
Pix com cobrança dinâmica e QR, e `AbecsPinpad` para pinpad no padrão ABECS. **[lido]**
O padrão ABECS é o que permite trocar de adquirente sem trocar de software. Integrar
direto contra o SDK proprietário de uma adquirente específica é repetir o erro de
aprisionamento, só que com o fluxo de caixa em vez dos dados.

Duas regras contratuais que saíram do levantamento e valem mais que qualquer detalhe
técnico. **Nunca aceitar contrato de PDV que amarre o canal de pagamento:** os contratos
da Zig podem incluir cláusula de exclusividade e meta de faturamento, o que não é
fidelidade de prazo, é amarrar a adquirência inteira a um fornecedor de software. E
**nunca repassar tarifa ao consumidor final:** Meep e Zig concentram reclamação de
consumidor por taxa de conveniência e de reembolso, e o cliente associa a taxa ao
restaurante, não ao fornecedor. **[indício]**

Uma preparação que custa pouco agora e muito depois: **a chave que amarra a transação de
pagamento à NFC-e precisa existir no modelo de dados desde já.** O split payment vai exigir
valor de CBS, valor de IBS e identificação do documento fiscal. Enquanto a etapa de cartão
não chega, você recolhe normalmente. Quando chegar, a amarração já está lá.

---

## 7. O Altec, com evidência de primeira mão

Esta é a única parte do relatório com prova direta, e ela não veio da web. Veio das
planilhas exportadas, das fichas técnicas e da rotina de parsing que já existe do nosso
lado. **É o diagnóstico mais confiável de todo o material.**

O produto é amplo e a cobertura é legítima: PDV com fechamento rápido, comanda em tablet
com envio imediato à cozinha, KDS próprio, cardápio digital, delivery no mesmo painel,
integração nativa com iFood, 99Food, Rappi, Keeta e Aiqfome, NF-e e NFC-e, estoque em
tempo real com múltiplos pontos de armazenagem, ficha técnica com produção intermediária,
Retaguarda Cloud com DRE, contas a pagar e receber e fluxo de caixa.

Na superfície é completo. Por baixo tem três problemas, e dois deles são de cálculo.

### O CMV subestima custo porque ignora rendimento **[lido]**

O motor faz `custo = quantidade × preço_kg`. O correto é
`custo = (quantidade × preço_kg) / RN`. **O Altec não divide pelo rendimento líquido.**
Todo insumo com aparas, cascas, talos ou gordura descartada tem custo subestimado.

O caso documentado é a Salada Caprese: CMV do Altec em 26,4%, dentro da meta, contra CMV
real de 32,5%, fora da meta, por causa de manjericão com rendimento de 60%. Decidindo pelo
número da tela, a ficha é mantida. Pelo número real, o prato deveria ser reformulado.
**O sistema induz à decisão errada.**

### O rendimento de produção intermediária cai para 1 kg em silêncio **[lido]**

Fichas de produção intermediária têm o campo `Total p/ Unidade de Rendimento`. Se ele
ficar vazio, o sistema divide o custo da batelada por 1 kg default, **sem alertar**. Uma
batelada de R$ 95,25 com rendimento real de 2,2 kg deveria custar R$ 43,30 por quilo, e
foi registrada a R$ 108,79, ou seja, 251% superestimada. O Creme de Abobrinha caiu de
R$ 20,44 para R$ 9,73 por quilo depois que o campo foi preenchido.

Aqui o erro é para cima, ao contrário do rendimento.

**Na QT isso já foi auditado e as fichas intermediárias estão preenchidas.** Fica
registrado como comportamento conhecido do sistema, não como pendência: é armadilha para
ficha nova e para quem replicar o cadastro, e é o tipo de default silencioso que um sistema
próprio não deve reproduzir. **A regra de projeto que sai daqui: campo que altera custo
não pode ter default silencioso. Ou o sistema exige o valor, ou ele avisa que assumiu um.**

### Não há API, e a exportação é dump de relatório **[confirmado pelo cliente]**

Quatro buscas dirigidas não retornaram portal de desenvolvedor, Swagger, coleção Postman,
referência de endpoint ou esquema de autenticação. **Confirmado diretamente por quem usa o
sistema: a saída de dado é somente relatório.** O que existe são conectores fechados
mantidos pela própria Altec para os marketplaces, o que é integração de produto e não
superfície programável entregue ao cliente.

Isso encerra a pergunta que estava no topo da lista de pendências e fixa a premissa do
projeto: **qualquer coisa construída por cima do Altec entra pelo relatório exportado, e
por mais nada.** Não é limitação a contornar depois, é a fundação do desenho.

Cuidado com um homônimo: a organização `github.com/altec-sistemas` tem 22 repositórios
públicos, incluindo `hub-api-docs`. **Ela não é a Altec de restaurantes.** A listagem foi
lida via API do GitHub e cerca de dez dos 22 repos são SDKs do gateway de pagamento PAGGI,
mais bibliotecas Elixir e um framework Dart. Não há um único repositório de domínio de
restaurante. Uma pesquisa superficial concluiria que a Altec tem SDK público, e seria
falso.

O relatório R3, que é o de vendas por produto detalhado, sai em Excel com seis atritos
conhecidos: doze linhas de cabeçalho institucional antes do cabeçalho de dados, linhas de
subtotal misturadas no meio, acentuação removida, números em formato brasileiro com ponto
de milhar, sufixos operacionais colados no nome, e download manual um relatório por vez.

O mitigante real, e é genuíno: **existe ID estável de produto no export.** O ID é bem mais
confiável que o nome para casar registros, e deve ser explorado.

### Veredito

O produto é completo na superfície e fechado por baixo. Dá para sair com os dados, mas se
paga em engenharia. **O risco de aprisionamento não é "não te devolvem o dado", é "o dado
só sai em formato de impressão, um relatório por vez, e o número mais importante dele está
errado".**

Três ações que não dependem de trocar de fornecedor. Não confiar no CMV da tela, mantendo
o rendimento por ingrediente fora do sistema e recalculando o CMV real por fora. Tratar o
R3 como fonte de dado e não como relatório, com parser versionado e casamento por ID e
nunca por nome. E arquivar o histórico por conta própria e periodicamente, porque sem API
o único backup do seu dado é o que você baixou.

Uma semântica de coluna que muda o resultado e é fácil errar: **`Total` já vem líquido de
descontos** e **`Val. Bruto` é valor de tabela cheia**. Use `Total` para CMV operacional e
`Val. Bruto` para CMV de cardápio. Confundir os dois distorce a análise inteira.

---

## 8. O que eu construiria, e o que eu não construiria

A pesquisa de engenharia chega, por outro caminho, na mesma conclusão do
[`blueprint-stack.md`](blueprint-stack.md), e a convergência é o achado mais forte do
conjunto.

As partes genuinamente difíceis de um PDV são fiscal, TEF e integração de marketplace. E
são exatamente as partes **comoditizadas**, onde o melhor resultado possível é empatar com
o mercado. As partes diferenciadoras, que são custo real por prato, previsão de demanda e
o agente que diz o que fazer nesta semana, são as que **ninguém vende bem** e que não
dependem de homologação de ninguém.

E o levantamento comercial mostrou por que isso importa tanto aqui: **o eixo pior coberto
do mercado brasileiro inteiro é exportação de dados.** Nenhum dos treze sistemas analisados
documenta publicamente um mecanismo de export completo em formato aberto. Praticamente
toda API de restaurante no Brasil é de **entrada**, para um terceiro empurrar pedido para
dentro do PDV. Quase nenhuma é de **saída**. A integração existe para o fluxo de pedido do
fornecedor, não para a portabilidade do cliente. **[indício]**

### A recomendação

**Camada 0, o PDV como eletrodoméstico fiscal.** Manter sistema de terceiro para emitir
nota, passar cartão e receber pedido de marketplace, com um requisito inegociável que
passa a ser o critério número um de escolha: **exportação completa dos dados,
preferencialmente por API.**

No caso da QT esse critério já foi testado e o Altec reprovou: **só relatório, sem API.**
Isso não obriga a trocar agora, porque relatório exportado ainda é dado e o parser resolve.
Mas fixa duas coisas. A troca de PDV, se acontecer, se decide por portabilidade e não por
funcionalidade, e os únicos dois leads que valem cotar por esse critério são TOTVS Chef e
GrandChef. E enquanto o Altec ficar, **o histórico precisa ser baixado e arquivado por
nossa conta**, porque sem API não existe outro backup do seu próprio dado.

**Camada 1, a espinha de dados, que é nossa.** Um repositório de eventos que ingere venda
item a item, XML de NF-e de entrada e contagem de estoque. É aqui que mora o valor, aqui
não existe homologação, e dá para começar sem pedir licença a ninguém. **Começa pelo parser
do R3 casado por ID**, que já sabemos exatamente como fazer, com o CMV real recalculado por
fora corrigindo o rendimento. Sendo a QT Lucro Real, o XML de entrada serve duas vezes: ele
alimenta o custo da ficha técnica e alimenta o crédito de IBS e CBS.

**Camada 2, a inteligência.** Já desenhada no `blueprint-stack.md`.

**E se depois disso ainda fizer sentido ter PDV próprio**, a ordem não é negociável.
Microserviço fiscal primeiro, com ACBrLib local mais Focus NFe como fallback, porque é o
que trava tudo. Depois captura de pedido offline-first. Depois KDS. Marketplace por
último, via contrato Open Delivery.

### O atalho, agora com nome

Como o Open Delivery é padrão aberto onde **você hospeda os endpoints**, dá para construir
algo que fala o padrão e recebe pedido de marketplace **sem ser um PDV completo**. Cada
etapa entrega algo funcionando em produção, em vez de exigir o sistema inteiro pronto
antes da primeira homologação.

E o `ACBrOpenDelivery` existe, sob LGPL, pronto para avaliar. É a única rota incremental
que apareceu numa pesquisa em que todo o resto é tudo ou nada. **[em aberto]** Falta
validar contra a especificação real e resolver a ausência de ACBrLib para esse módulo.

### A ordem de canal, que é decisão econômica antes de técnica

Se e quando construir integração, **canal próprio primeiro, iFood depois.** O iFood custa
entre 20% e 32% do faturamento do canal somando comissão, pagamento online e antecipação.
Cada real migrado para canal próprio vale três a quatro vezes mais em margem que um real
novo no marketplace. **Um PDV próprio que só sabe falar com marketplace nasce com o
problema que deveria resolver.**

Vale registrar o pano de fundo: o iFood é dono do marketplace e também de Saipos, Opdv,
3S Checkout e Anota AI. Quem usa PDV do grupo entrega ao mesmo grupo o dado de venda de
salão e de delivery. Construir o próprio e integrar o iFood apenas como canal é exatamente
a forma de manter a integração sem a dependência.

---

## 9. O que continua sem resposta

Duas perguntas foram respondidas e saíram da lista: **a QT é Lucro Real**, então a
obrigatoriedade de IBS e CBS não é adiada para 2027, e **o Altec só exporta relatório**,
então a espinha de dados entra pelo parser do R3.

O que resta, em ordem de quanto cada uma trava o resto.

1. **O Altec já emite NFC-e com os grupos de IBS e CBS preenchidos?** Único item que é
   exposição corrente e não decisão de projeto. Pedir por escrito, com a versão da NT
   2025.002 que eles implementaram, e um XML de exemplo de venda recente para conferir os
   grupos `gIBSCBS` e o `cClassTrib` por produto.
2. **Qual versão da NT 2025.002 o ACBr do trunk2 suporta hoje?** O espelho do GitHub está
   em v1.20 e a NT está em v1.51. Conferir no SVN oficial, não no GitHub.
3. **O `ACBrOpenDelivery` serve, e como usar sem ACBrLib?** É o que viabiliza a rota
   incremental da seção 8.
4. **Requisitos de webhook do iFood** e o que o sandbox permite exercitar antes da
   homologação. Sem isso não dá para sequenciar 2027 direito.
5. **Cotação de adquirência.** MDR por bandeira, prazo de liquidação, custo de antecipação,
   e se o pinpad é comprado ou alugado. São três cotações, não busca na web.
6. **Rappi, 99Food e Keeta**, sobre os quais não temos nada. Só se e quando o volume
   justificar.

---

## Nota de método

Duas ondas. A primeira teve seis ângulos, 36 fontes localizadas, 29 lidas, 63 afirmações
extraídas, 25 verificadas em três votos, com 12 confirmadas e 13 refutadas. A segunda teve
sete frentes de levantamento mais cinco reverificações dirigidas.

A taxa de refutação alta da primeira onda foi ambiental, não metodológica. Das cinco
afirmações reverificadas na segunda onda, **quatro voltaram confirmadas e uma voltou
confirmada em seis de sete elementos**, todas com leitura direta de código. Isso é lição
de método que vale guardar: quando a verificação não consegue abrir a fonte, ela produz
falso negativo, e falso negativo tem a mesma cara de fato refutado.

Toda a seção comercial é indício. Nenhum site de fornecedor, nenhum PDF de norma e nenhuma
página do Reclame Aqui foi aberta. Preço serve para negociar, nunca como tabela vigente.

O material bruto da primeira onda está em
[`fontes/bastidores-pesquisa.md`](fontes/bastidores-pesquisa.md).

Nada aqui é decisão tomada. É material para decidir.
