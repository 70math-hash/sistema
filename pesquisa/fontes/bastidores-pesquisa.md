# Deep Research — bastidores (SEARCH + FETCH)
**Ângulos:** 6 · **Agentes de busca:** 6 · **Fontes lidas:** 29 · **Claims extraídas:** 63

---

## FASE 1 — SCOPE (os 6 ângulos)

### 1. Players globais e preços

**Query:** `restaurant POS comparison 2026 Toast vs Square for Restaurants vs Lightspeed K-Series vs Oracle Simphony vs TouchBistro pricing per terminal per month developer API documentation architecture`

Cobre o bloco 1 pela lente de produto e comercial: o que cada plataforma global realmente entrega, como é arquitetada e quanto custa (com data e moeda), puxando developer portals e páginas oficiais de pricing como fontes primárias.

### 2. Ecossistema brasileiro

**Query:** `melhores sistemas PDV para restaurante Brasil 2026 comparativo Saipos Colibri Consumer Degust Teknisa Goomer Menew Zigpay Yooga Meep Anota AI retaguarda KDS delivery emissão fiscal NFC-e`

Cobre o bloco 2 com o vocabulário real do mercado brasileiro (PDV, retaguarda, KDS, delivery, fiscal), mapeando cobertura funcional de cada fornecedor nacional e revelando o que o Altec/Next faz ou não faz frente aos concorrentes.

### 3. Arquitetura offline-first e open source

**Query:** `offline-first point of sale architecture CRDT event sourcing local-first SQLite sync ElectricSQL PowerSync kitchen display system ESC/POS printer routing order table check data model open source POS GitHub`

Cobre o bloco 3 e as bases open source do bloco 1: sincronização e conflitos, modelagem de comanda/mesa/pedido, KDS, impressão ESC/POS e roteamento de impressoras — o núcleo de engenharia de quem vai construir, com repositórios GitHub como evidência primária.

### 4. Fiscal e reforma tributária

**Query:** `emissão NFC-e SAT-CF-e MFE contingência offline certificado digital A1 integração PDV ACBr Focus NFe PlugNotas reforma tributária CBS IBS split payment cronograma 2027 2033 obrigações restaurante`

Cobre o bloco 4, o maior risco regulatório do projeto: documentos fiscais por estado, contingência, bibliotecas emissoras e o impacto da CBS/IBS e do split payment em um PDV que começa a ser construído justamente na virada 2026-2027.

### 5. Integrações e homologação

**Query:** `iFood Merchant API developer portal homologação integração PDV requisitos parceiro Rappi 99Food Uber Eats Deliverect Otter middleware pedidos cardápio digital webhook`

Cobre o bloco 5: como funcionam de fato as APIs de marketplace, quais são os requisitos e etapas de homologação (o gargalo prático de qualquer PDV próprio no Brasil) e quando um middleware agregador substitui integrações ponto a ponto.

### 6. Build vs buy e falhas

**Query:** `building custom restaurant POS system from scratch failure lessons learned total cost of ownership maintenance PCI DSS certification 24/7 support white label POS SDK build vs buy`

Cobre o bloco 6 com a lente cética/praticante: relatos de fracasso, custo real de manutenção e certificação, suporte contínuo e o ponto em que white-label ou fork de open source vence o desenvolvimento do zero.

---

## FASE 2 — SEARCH (o que cada agente achou)

### Ângulo 1 — Players globais e preços

**[high] Restaurant POS Pricing & Plans | Square (página oficial de preços)**  
<https://squareup.com/us/en/point-of-sale/restaurants/pricing>

> Fonte primária de preço, consultada em 17/08/2026. Square unificou planos: Square Free (USD 0/mês, dispositivos e locais ilimitados, paga só taxa de processamento), Square Plus USD 49/mês POR LOCAL (taxa presencial 2,5% + 15¢) e Square Premium USD 149/mês por local (2,4% + 15¢, suporte telefônico 24/7, relatórios avançados). O antigo 'Square for Restaurants Plus' (USD 60/mês/local) virou legado e não aceita novos assinantes. Importante para o benchmark de engenharia de produto: mostra o modelo de monetização real do setor — software barato/grátis subsidiado pela margem de adquirência, algo que o usuário NÃO conseguirá replicar num sistema próprio no Brasil sem virar subadquirente ou ter rebate de TEF/gateway. Serve também de referência de empacotamento (Free/Plus/Premium por local, não por terminal).

**[high] Toast Platform Docs — API Overview / Developer Guide**  
<https://doc.toasttab.com/doc/devguide/apiOverview.html>

> Documentação oficial do developer portal da Toast (doc.toasttab.com), fonte primária para arquitetura. Cobre o desenho das APIs REST (GET para leitura; POST/PUT/PATCH/DELETE para escrita), APIs outbound/webhooks, Menus API V2 vs V3 (V3 refatorada para parceiros de pedido retornarem só entidades visíveis ao parceiro, eliminando filtragem no cliente), Orders API com /ordersBulk (janela máxima de 1 mês por chamada, throttling de 5–10s entre chamadas) e webhook 'orders updated' para atualizações em tempo real. É o melhor modelo público de como estruturar o modelo de dados de pedido/menu/restaurante e a estratégia de sincronização de um PDV multi-tenant — leitura obrigatória antes de desenhar o schema de comanda/mesa/pedido do sistema próprio a partir de 2027. Preço da Toast (secundário): Starter Kit USD 0/mês, plano Point of Sale ~USD 69/mês por terminal, Build Your Own a partir de ~USD 165/mês; processamento cartão presente ~2,49% + USD 0,15.

**[high] Lightspeed Restaurant K-Series API Documentation (portal oficial)**  
<https://api-docs.lsk.lightspeed.app/>

> Portal oficial de API da Lightspeed Restaurant K-Series (ex-Kounta), fonte primária. Expõe endpoints REST reais e úteis como referência de modelagem: Create To Go Order, Get Discounts, e um grupo dedicado de webhooks 'Order and Pay' — exatamente os fluxos de pedido, desconto e pagamento que o PDV próprio precisa modelar. Também existe documentação separada para O-Series e X-Series (retail), mostrando como a Lightspeed segmenta produtos por vertical. Preço de referência (não está no portal de API): Lightspeed Restaurant a partir de USD 69/mês por local, escalando até faixa de USD 399/mês nos planos superiores — cotação de 2026. Relevante para comparar granularidade de API paga vs. o que o usuário teria que construir do zero.

**[high] Next-Gen Simphony APIs Accelerate POS Integrations | Oracle Food & Beverage**  
<https://www.oracle.com/food-beverage/restaurant-pos-systems/pos-integrations/next-gen-api-for-restaurant-pos/>

> Fonte primária Oracle sobre a arquitetura moderna do MICROS Simphony: Simphony Transaction Services Gen2 e Business Intelligence API — APIs REST escaláveis para dados transacionais em tempo real — além de Labor Management API, Inventory Management API e Configuration/Content APIs (docs em docs.oracle.com/en/industries/food-beverage/). Representa o extremo 'enterprise' do espectro: separação clara entre camada transacional (PDV) e camada analítica/retaguarda (BI, estoque, mão de obra), que é o padrão de arquitetura que um sistema próprio deveria copiar em vez de misturar tudo num banco só. Preço: Simphony Essentials anunciado a partir de USD 55/mês (2026); Simphony Plus a partir de ~USD 75/mês; deployments single-tenant só sob cotação. Contraponto direto ao Altec/Next e ao que o usuário quer construir.

**[high] Deliverect Developer Hub — API Authentication and Scope**  
<https://developers.deliverect.com/docs/getting-started>

> Documentação oficial do middleware de delivery mais usado globalmente. Explica o modelo de credenciais com SCOPES (cada integração só enxerga as APIs do seu caso de uso), como construir uma integração de PDV para sincronizar produtos, preços e taxonomia com os canais de pedido, e como receber eventos de pedido em tempo real e devolver status de preparo. É o desenho canônico da camada 'agregador de canais' que o usuário terá que reimplementar para iFood/Rappi/99Food/Uber Eats no Brasil — inclusive o padrão de menu push (POS → canal) vs. order pull/webhook (canal → POS). Coleções Postman públicas disponíveis para testar antes de codar. Relevante para os blocos 1, 3 e 5 da pesquisa.

**[medium] Toast — Integration Partnership Process (requisitos de homologação)**  
<https://doc.toasttab.com/doc/devguide/integrationDevProcess.html>

> Fonte primária sobre o que uma plataforma séria exige para HOMOLOGAR um integrador — diretamente aplicável ao bloco 5/6 da pesquisa. O processo formal: aplicação e vetting de fit, aprovação obrigatória dos times de compliance, privacy, security e legal da Toast, contrato de parceria assinado e um representante do time de integração designado ANTES de liberar o ambiente de desenvolvimento. Serve de baliza de custo oculto e prazo: quem for construir um PDV próprio a partir de 2027 vai enfrentar exatamente esse tipo de gate em iFood Merchant API, adquirentes/TEF e certificação fiscal — não é só escrever código, é passar por auditoria de segurança e contrato. Bom insumo para a seção 'o que dá errado' e build vs buy.

### Ângulo 2 — Ecossistema brasileiro

**[high] iFood Developer — Parceiros Homologados (lista oficial de integradores)**  
<https://developermercado.ifood.com.br/docs/partners/>

> Fonte primária: lista oficial dos sistemas de PDV/ERP brasileiros já homologados pelo iFood como integradores. É o mapa mais confiável de quem realmente existe no ecossistema nacional (Saipos, Colibri, Consumer, Degust/Menew, Teknisa, Grand Chef, Anota AI, TOTVS Chef etc.) e, ao mesmo tempo, define o requisito mínimo de homologação que um PDV próprio terá de cumprir a partir de 2027: receber pedido, aceitar/negar e refletir status via Merchant API — todo o resto (cardápio, cancelamento, catálogo, logística) fica a critério do integrador implementar. Complementar: o portal developer.ifood.com.br/pt-BR traz a documentação da Merchant API, cadastro de aplicação e ambiente de teste. Verificado apenas via resultados de busca (fetch direto não realizado).

**[high] Altec Sistemas — Sistema PDV para Restaurante / Retaguarda Cloud**  
<https://altec.ws/solucoes/sistema-pdv-para-restaurante/>

> Site oficial do fornecedor que a QT usa hoje (Altec/Next) — a linha de base funcional a ser superada pelo sistema próprio. Descreve: lançamento de pedido em comanda digital por tablet/celular/PC com envio imediato para cozinha/bar em KDS ou impresso; controle de estoque com múltiplos pontos de armazenagem, ficha técnica e estoque mínimo; retaguarda com DRE/resumo financeiro, contas a pagar e receber, transferências, fluxo de caixa e emissão de NF-e/NFC-e; suporte 24/7 com tempo médio de resposta citado em 10 minutos; ~1.800 clientes desde 2003. O que NÃO aparece na comunicação oficial e vira lacuna a investigar: API pública documentada, exportação de dados, CMV real vs teórico, multi-loja/franquia, arquitetura offline-first e roadmap para a reforma tributária (CBS/IBS). Observação: o domínio altec.ws e altecsistemas.com.br estão bloqueados pelo proxy de egress deste ambiente; conteúdo obtido via sumarização de busca — vale confirmar em navegação manual.

**[high] Goomer — Quais PDVs a Goomer possui integração (mapa do ecossistema nacional)**  
<https://goomer.com.br/blog/pdvs-parceiros>

> Melhor inventário público único do mercado brasileiro de frente de caixa: 28+ PDVs integrados e 70+ parceiros entre ERPs e PDVs, com TOTVS Chef, Colibri, Raffinato, Eclética, Saipos, Menew e Linx Degust citados nominalmente. Serve para dois usos na pesquisa: (a) enumerar fornecedores nacionais reais com o vocabulário do setor (PDV, retaguarda, hub de delivery, cardápio QR), e (b) entender o padrão de integração de terceiros — quem constrói PDV próprio precisará expor os mesmos endpoints que a Goomer e similares consomem (cardápio, pedido, status, fechamento). Também revela o dado de mercado de que o Colibri roda em 15 mil+ pontos de venda. Verificado via resultados de busca; fetch direto bloqueado pelo proxy.

**[high] Linx Share — Configuração de TRP/KDS por PDV (documentação Degust PDV)**  
<https://share.linx.com.br/pages/viewpage.action?pageId=118374107>

> Documentação técnica primária de fornecedor brasileiro, rara e diretamente útil para engenharia de produto: mostra como o Degust PDV modela o roteamento de KDS/TRP por ponto de venda (qual PDV alimenta qual tela/setor de produção) e, em página irmã, o cálculo de tempo de produção no KDS. É a referência concreta de como o mercado nacional resolve roteamento cozinha/bar, agrupamento de itens por setor e SLA de preparo — decisões de modelagem que o sistema próprio da QT terá de tomar (item → setor → impressora/tela, tempo alvo, bumping). Útil como espelho do que Altec/Next entrega de forma menos documentada.

**[medium] Saipos — Planos e Preços (âncora de preço em BRL do mercado nacional)**  
<https://saipos.com/planos-e-precos>

> Página oficial de preços do que hoje é referência em delivery-first no Brasil (grupo iFood): planos a partir de R$ 240,79/mês (valor citado em resultado de busca, consulta em 17/08/2026, BRL) — âncora concreta para o cálculo de build vs buy da QT. Material correlato do fornecedor descreve 70+ recursos, 50-100+ integrações, CMV teórico e real automático, estoque, fiscal e financeiro. Complementa com faixa de mercado observada de R$ 80 a R$ 1.500/mês conforme módulos e número de terminais, o que dá a ordem de grandeza do custo evitado (e do custo de manutenção a ser reproduzido internamente) ao construir o sistema próprio a partir de 2027.

**[medium] Anota AI — Integração com iFood / plataforma WhatsApp para restaurantes**  
<https://anota.ai/home/funcionalidade/integracao-com-ifood/>

> Camada tipicamente brasileira que um PDV próprio precisa cobrir ou integrar: robô de atendimento no WhatsApp/Instagram/Messenger, cardápio digital com QR Code, comanda digital, KDS, estoque e emissão automática de nota, com centralização de pedidos de iFood e logísticas (Pick n' Go, Uber Direct, Foody, Box Delivery). Declara integração com 38 sistemas de PDV — versus 7 ERPs/PDVs e 4 logísticas da concorrente Neemo — o que dimensiona quantos conectores um sistema próprio precisaria manter para ficar no mesmo patamar. Relevante também porque a Anota AI foi adquirida pelo iFood, sinalizando a consolidação vertical (iFood comprando/investindo em gestão e PDV) que muda o cálculo de dependência de plataforma para quem constrói do zero.

### Ângulo 3 — Arquitetura offline-first e open source

**[high] Local-first software: You own your data, in spite of the cloud (Ink & Switch / Martin Kleppmann)**  
<https://www.inkandswitch.com/essay/local-first/>

> Fonte primária e fundacional do paradigma local-first, exatamente o modelo mental que um PDV de restaurante precisa (o caixa não pode parar quando a internet cai). Define os 7 ideais (rápido — sem round-trip de rede na leitura/escrita; multi-dispositivo; offline pleno; colaboração; longevidade; privacidade; propriedade do dado) e estabelece CRDTs (Automerge) como base técnica para merge automático sem conflito entre réplicas. Serve como justificativa arquitetural para o bloco 3 (offline-first e sincronização) e como critério de projeto: o terminal grava local primeiro, sincroniza depois. Também há a versão em PDF do paper (martin.kleppmann.com/papers/local-first.pdf) para citação acadêmica.

**[high] FloCafe — PDV offline-first open source (MIT) para cafés e restaurantes**  
<https://github.com/FreeOpenSourcePOS/FloCafe>

> Evidência primária em GitHub de uma arquitetura offline-first completa e recente para restaurante, licença MIT (sem tiers nem paywall) — candidata real a base de fork. Stack: Electron (desktop) + Express/TypeScript (backend) + Next.js/React/Tailwind/shadcn (frontend) + SQLite via better-sqlite3 em modo WAL + WebSocket para tempo real. Pedidos, clientes, recibos e backups ficam no SQLite local, então o caixa continua operando sem internet. Impressão: envia bytes ESC/POS crus direto para a fila de impressão, contornando o driver, com suporte USB, rede e Bluetooth, largura de papel configurável e diagnóstico de falha de impressão (offline, papel, tampa, driver). KDS roda como servidor standalone na porta 3002. Cobre balcão, mesa, retirada e delivery, com mesas, comandas em espera, modificadores, add-ons, descontos e fidelidade.

**[high] restaurant-pos (POSR) — PDV completo React + SurrealDB + IndexedDB com KDS multi-estágio**  
<https://github.com/ahmedali5530/restaurant-pos>

> Referência de modelagem de domínio de restaurante, que é justamente o bloco 3 do relatório. Arquitetura offline-first com React + IndexedDB + SurrealDB e WebSockets para tempo real. O KDS tem etapas de preparo customizáveis com roteamento automático por estação (station-based routing) e processamento paralelo — várias estações trabalhando em partes do mesmo pedido, com handoff entre estágios. Modelo de dados cobre pedido por mesa, múltiplos pedidos concorrentes na mesma mesa e split de conta por assento (split by seat). Impressão ESC/POS sobre USB, Serial, TCP/IP e Bluetooth, com builders separados para ficha de cozinha, cupom do cliente, romaneio de delivery e resumo de vendas. Inclui modificadores aninhados, baixa de estoque por ficha técnica (recipe-based deduction) e gestão de delivery. ATENÇÃO ao licenciamento: não é OSI — usa 'POSR Source Available License (PSAL) v1.0', que permite usar e modificar para operar o próprio negócio mas proíbe revenda comercial e hospedagem SaaS sem licença comercial paga. Relevante para a decisão build vs buy / white-label do bloco 6.

**[high] PowerSync — motor de sincronização bidirecional Postgres ⇄ SQLite (documentação oficial)**  
<https://powersync.com/blog/introducing-powersync-v1-0-postgres-sqlite-sync-layer>

> Fonte primária do fornecedor sobre o motor de sync mais adequado ao cenário de PDV multi-terminal com backend SaaS multi-tenant. Arquitetura em dois componentes: um serviço que faz sync parcial de alta escala (lê o WAL do Postgres por replicação lógica, capturando cada insert/update/delete) e SDKs cliente que gerenciam persistência local, consistência, reatividade e upload das escritas. O app lê e escreve direto no SQLite local; as escritas entram numa fila de upload e sobem para a sua API assim que houver conectividade — o padrão exato de contingência de caixa. A resolução de conflito é feita por lógica customizada na API de backend (você controla como aplicar as escritas), o que importa para regras de negócio de comanda (ex.: dois garçons lançando itens na mesma mesa). Suporta Postgres (estável), MongoDB (estável) e MySQL (alpha), com SDKs para React Native, Flutter, web e Kotlin Multiplatform. Comparar com o ElectricSQL, que em 2024 mudou para o modelo 'Electric Next', apenas servidor, streaming de tabelas Postgres para o cliente sem exigir CRDT no lado SQLite.

**[medium] python-escpos — biblioteca de impressão ESC/POS (documentação oficial)**  
<https://python-escpos.readthedocs.io/en/latest/>

> Documentação primária da implementação do conjunto de comandos ESC/POS da Epson, base técnica para impressão não fiscal (ficha de cozinha, comanda, cupom de conferência) e roteamento de impressoras. Cobre texto com alinhamento/justificação, troca de fonte por tamanho/tipo/peso, imagens, códigos de barras e QR Code, além de funções de hardware como corte de papel, caracteres de controle e reset da impressora. Suporta conexão Serial, USB, rede (TCP/IP) e arquivo de dispositivo UNIX — os quatro caminhos que um roteador de impressoras de cozinha precisa abstrair. Útil como especificação de referência mesmo para quem for implementar em Node/TypeScript (ver também node-escpos e o topic github.com/topics/escpos), e para entender por que projetos como o FloCafe optam por enviar bytes crus em vez de passar pelo driver do SO.

**[medium] awesome-local-first — lista curada de tecnologias local-first e sync engines**  
<https://github.com/alexanderop/awesome-local-first>

> Ponto de partida para o levantamento comparativo de motores de sincronização e bibliotecas CRDT que o bloco 3 exige: agrega ElectricSQL, PowerSync, Automerge, Yjs, cr-sqlite, PouchDB/CouchDB, Replicache/Zero e afins, com links para repositórios e docs oficiais. Serve para mapear o trade-off central da decisão de arquitetura — CRDT genérico (merge automático, mas semântica fraca para regras de negócio de comanda) versus event sourcing com log de eventos append-only e reconciliação no servidor (mais trabalho, mas auditoria fiscal e reconstrução de estado da comanda, o que casa melhor com exigência de trilha fiscal no Brasil). Complementar: relatos de engenharia descrevem o padrão em produção de SQLite em modo WAL por terminal com commit local em menos de 15ms e um daemon fora do processo transmitindo os eventos imutáveis para um cluster Kafka quando há conexão.

### Ângulo 4 — Fiscal e reforma tributária

**[high] Portal da Nota Fiscal Eletrônica — Notas Técnicas (NT 2025.002 IBS/CBS/IS e NT 2025.001)**  
<https://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=04BIflQt1aY%3D>

> Fonte primária oficial (SEFAZ/ENCAT). Hospeda a NT 2025.002 (v1.34, publicada em 04/12/2025), que altera os layouts de NF-e (mod. 55) e NFC-e (mod. 65) para a Reforma Tributária do Consumo: novos grupos de IBS/CBS/IS, Grupo UB, totalizadores W03, o código cClassTrib, novas finalidades de Nota de Crédito/Débito e regras de validação mais rígidas. Traz também o cronograma de obrigatoriedade em produção — 05/01/2026 para CRT 3 (Regime Normal) e 04/01/2027 para CRT 1/2/4 (Simples Nacional e MEI) — data que coincide exatamente com o início da construção do PDV próprio. O mesmo portal publica o Manual de Especificação Técnica da Contingência Off-line da NFC-e (v2.0) e os schemas XSD, que são o insumo obrigatório para qualquer emissor caseiro.

**[high] Ministério da Fazenda — Receita Federal e CGIBS publicam a documentação técnica da Plataforma Pública do Split Payment (junho/2026)**  
<https://www.gov.br/fazenda/pt-br/assuntos/noticias/2026/junho/receita-federal-e-comite-gestor-do-ibs-publicam-documentacao-tecnica-da-plataforma-publica-do-split-payment>

> Anúncio oficial da publicação do Manual de Integração e do Swagger da Plataforma Pública do Split Payment, com base no Ato Conjunto RFB/CGIBS nº 2, de 27/05/2026 (divulgado em 03/06/2026). A plataforma é o HUB de comunicação entre instituições operadoras de arranjos de pagamento / prestadores de serviço de pagamento eletrônico e as administrações tributárias (RFB e CGIBS), segregando CBS e IBS no momento da liquidação financeira. Crítico para o projeto: o split payment é o elo entre o documento fiscal emitido no PDV e a liquidação do cartão/Pix — o PDV precisa carregar a chave do DF-e até o adquirente. Obrigatório a partir de 2027, ou seja, já nasce como requisito do sistema, não como evolução futura.

**[high] Reforma Tributária — Bares e Restaurantes (arts. 273 a 276 da LC 214/2025)**  
<https://marangehlen.adv.br/reforma-tributaria-bares-e-restaurantes-art-273-a-276-da-lc-214-2025/>

> Detalha o regime específico de bares e restaurantes: redução de 40% nas alíquotas de IBS e CBS sobre a alíquota de referência (algo entre ~15,9% e ~16,8% sobre uma alíquota padrão estimada de 26,5%–28%), exclusão da base de cálculo das gorjetas limitadas a 15% e dos próprios tributos, vedação de crédito ao adquirente da refeição, e direito do estabelecimento a crédito sobre todas as aquisições sujeitas a IBS/CBS exceto uso e consumo pessoal (art. 57). Regra de negócio direta para o motor de cálculo do PDV da QT: a taxa de serviço de 10% precisa ser um item segregado no XML, o cClassTrib do regime específico tem que estar no cadastro de cada produto, e o cálculo de preço/margem muda de patamar.

**[high] Projeto ACBr — Automação Comercial Brasil (componentes open source LGPL)**  
<https://projetoacbr.com.br/>

> Conjunto de componentes open source (licença LGPL) mantido há duas décadas para automação comercial brasileira, escrito em Delphi/Lazarus e com espelhos no GitHub (frones/ACBr, Dieterw/ACBr). Cobre exatamente o núcleo fiscal de um PDV próprio: emissão de NF-e, NFC-e, CF-e SAT e MF-e (Ceará), comunicação com o equipamento SAT, e ainda a biblioteca de impressão não fiscal ESC/POS (ACBrSATExtratoESCPOS, DANFE NFC-e em ESC/POS). Como o binário roda em Windows, a decisão de arquitetura relevante é usá-lo via ACBrLib (DLL/SO) atrás de um microserviço fiscal, ou optar por uma API SaaS — é o principal ponto de bifurcação build vs buy da camada fiscal.

**[high] Focus NFe — Nota Técnica 2025.002 (NF-e/NFC-e, Reforma Tributária do Consumo) e API de NFC-e**  
<https://focusnfe.com.br/notas-tecnicas/nfe/2025-002/>

> Documentação de desenvolvedor que traduz a NT 2025.002 em campos e comportamento de API, útil para dimensionar o esforço de implementar o layout IBS/CBS/IS. A API de NFC-e da Focus faz cancelamento, consulta, reenvio e inutilização, detecta indisponibilidade da SEFAZ e aciona automaticamente a contingência off-line, com controle automatizado de numeração e fila — justamente as três partes que mais quebram em emissor próprio (numeração sequencial, retentativa e contingência). Serve tanto como referência de requisitos quanto como alternativa de terceirização da camada fiscal (comparável a PlugNotas/Tecnospeed, WebmaniaBR e Nuvem Fiscal).

**[medium] Fim do CF-e-SAT em São Paulo: o que muda para o restaurante (Portaria SRE nº 79/2024)**  
<https://controlenamao.com.br/blog/fim-do-cf-e-sat-em-sao-paulo/>

> Explica, na ótica de restaurante, a Portaria SRE nº 79/2024: a partir de 01/01/2026 o varejo paulista emite exclusivamente NFC-e (modelo 65) ao consumidor final, encerrando o CF-e-SAT, com desativação formal dos equipamentos SAT no portal da Fazenda. Consequência de engenharia para um PDV construído a partir de 2027: em SP não se investe mais em suporte a SAT como caminho principal (embora o Ceará siga com MFE), e a contingência deixa de ser hardware e passa a ser software — contingência off-line da NFC-e com numeração local, armazenamento de XML e transmissão posterior. Também lista os pré-requisitos operacionais: IE ativa, certificado digital A1/A3, credenciamento na SEFAZ, homologação e parametrização de NCM/CFOP/CST/CSOSN.

### Ângulo 5 — Integrações e homologação

**[high] iFood Developer — Critérios de homologação (Módulo de Pedidos)**  
<https://developer.ifood.com.br/pt-BR/docs/guides/modules/order/homologation/>

> Fonte primária e o gargalo prático central do bloco 5: define os critérios mínimos que qualquer PDV precisa cumprir para ser homologado no módulo de Pedidos do iFood. Pontos que impactam diretamente a arquitetura de um sistema próprio: só são aceitas contas Profissionais (CNPJ) — contas Pessoais/Estudante (CPF) são recusadas; a loja precisa estar dentro do horário configurado, com catálogo ativo, ao menos um cardápio habilitado, ao menos uma área de entrega e sem pausas ativas; e o sistema precisa manter polling a cada 30s para validar conectividade. O fluxo de homologação é: desenvolver → abrir chamado no portal de parceiros (Suporte) para agendar validação → se aprovado, o iFood cria uma nova aplicação homologada com os módulos desenvolvidos → só então o integrador ganha autonomia para habilitar o recurso em lojas de produção. Ou seja: não existe self-service em produção — há uma etapa humana de validação por módulo (Pedidos, Catálogo, Merchant, Financeiro, Logística), o que precisa entrar no cronograma de quem vai construir a partir de 2027.

**[high] iFood Developer — Guia de implementação e Polling de eventos (Módulo de Pedidos)**  
<https://developer.ifood.com.br/pt-BR/docs/guides/modules/order/workflow/>

> Especifica o contrato técnico real que o PDV próprio precisa implementar: chamar o endpoint /polling regularmente a cada 30 segundos (com header x-polling-merchants para filtrar eventos por loja em cenários multi-tenant), e enviar /acknowledgment para todos os eventos recebidos com HTTP 200 imediatamente após o polling — no body, um array com os IDs dos eventos (a API usa apenas o ID). Se o acknowledgment não for enviado, os eventos são reentregues; se o polling falhar, a loja é fechada automaticamente na plataforma. Isso tem consequências de engenharia importantes para um sistema offline-first: o serviço de polling precisa ser um worker sempre online no servidor (não pode depender do PDV local do salão estar ligado), com idempotência no processamento de eventos e fila durável — é um dos motivos pelos quais a arquitetura de PDV próprio no Brasil praticamente exige um componente cloud, mesmo num desenho local-first.

**[high] Open Delivery — Portal do desenvolvedor (padrão aberto Abrasel)**  
<https://developer.opendelivery.com.br/api-portal/content/open-delivery>

> Resposta direta ao problema de N×M integrações: o Open Delivery é uma iniciativa liderada pela Abrasel que padroniza, via um conjunto de APIs REST abertas e gratuitas, a publicação de cardápios e o recebimento de pedidos entre PDVs, marketplaces e plataformas de delivery. Especificação e código são open source (documentação técnica pública, repositórios em abrasel-nacional.github.io/docs). Para quem vai construir o próprio PDV a partir de 2027, essa é a decisão arquitetural mais relevante do bloco de integrações: implementar o contrato Open Delivery uma vez como camada canônica interna de pedido/cardápio e adaptar cada marketplace para esse contrato, em vez de modelar o domínio em cima do JSON específico do iFood. Já é adotado por players como Anota AI para sincronização de cardápio com iFood e Rappi.

**[high] Rappi Developer Portal — API Reference, Authentication e Webhooks**  
<https://dev-portal.rappi.com/en/api-reference/>

> Documentação oficial da Rappi Partners API, o contraponto ao modelo do iFood. Autenticação por OAuth 2.0: o parceiro recebe client_id e client_secret manualmente da Rappi após onboarding (acesso NÃO é self-serve — exige aprovação de um contato comercial da Rappi), troca por bearer token em POST token/login/integrations e renova o token pelo menos semanalmente. A API cobre gestão de cardápio/catálogo, toggle de disponibilidade de produto e loja, ciclo de vida do pedido (aceitar e progredir status), dados da loja e uma superfície Financial separada para conciliação. Diferença arquitetural crítica frente ao iFood: a Rappi entrega eventos por webhooks (callback URLs hospedadas pelo parceiro), enquanto o iFood usa polling — um PDV próprio precisa suportar os dois padrões de entrega de eventos, o que exige endpoint público com TLS, verificação de assinatura e retry/idempotência.

**[medium] Uber Eats Marketplace APIs — Developer Documentation**  
<https://developer.uber.com/docs/eats/introduction>

> Documentação oficial das Marketplace APIs do Uber Eats, útil como referência de benchmark global de como um marketplace maduro modela a integração com PDV: gestão programática de lojas, sincronização de cardápio em tempo real e processamento automatizado de pedidos em escala. Relevante para o contexto brasileiro de 2026-2027 porque o Uber Eats voltou ao jogo no Brasil via integração com o iFood, e porque a Uber exige, como a maioria dos marketplaces, um processo de certificação de parceiro POS antes da liberação em produção (merchants.ubereats.com/technology/manage-orders/pos-integration lista os integradores já certificados). Serve de modelo para desenhar a camada de adaptadores do PDV próprio de forma agnóstica ao marketplace.

**[medium] Deliverect — Integração Rappi ↔ PDV (middleware agregador)**  
<https://www.deliverect.com/en/integrations/rappi>

> Caso concreto de quando o middleware substitui integrações ponto a ponto: a Deliverect mantém integração bidirecional homologada com a Rappi, injetando pedidos direto no PDV, devolvendo atualizações automáticas de status e permitindo sincronizar e gerir o cardápio da Rappi a partir do próprio PDV. O mesmo vale para o Otter (tryotter.com/pt-br/integracoes/rappi), que agrega iFood, Rappi, Justo, James, AppJusto e aiqfome num painel único com repasse ao PDV. Para o projeto do usuário, o trade-off é claro: integrar com um agregador significa homologar UMA vez contra o middleware, em vez de passar pelo processo de homologação de cada marketplace separadamente — ao custo de fee por loja/mês e de perder acesso a campos e recursos que só a API nativa expõe. A recomendação prática é integrar nativamente com o iFood (que concentra o volume no Brasil) e usar agregador ou Open Delivery para a cauda longa (Rappi, 99Food, Keeta, aiqfome).

### Ângulo 6 — Build vs buy e falhas

**[high] How Much Does a Restaurant Mobile App Cost in 2026? (Build vs Buy Breakdown)**  
<https://www.unplugdining.com/blog/how-much-does-a-restaurant-mobile-app-cost-in-2026>

> Fonte central para o bloco 6: quantifica build vs buy com números de 2026 e, principalmente, dá o limiar de decisão por porte — 'abaixo de 5 unidades, a solução de prateleira quase sempre vence; entre 5 e 15 a conta fica apertada'. Isso ataca diretamente o caso do QT (unidade única). Custos citados: build customizado US$ 150.000–300.000; white-label/template US$ 15.000–75.000 de entrada + US$ 500–5.000/mês. O dado mais útil para o relatório é o do TCO: o custo total de propriedade (integração de PDV, fidelidade, marketing) costuma exceder o orçamento inicial de desenvolvimento em 40–60% — ou seja, o orçamento que o dono imagina em 2027 deve ser corrigido para cima antes de qualquer decisão.

**[high] Building a Multi-Terminal Restaurant POS with C# .NET — Architecture & Lessons (DEV Community)**  
<https://dev.to/iamahsanmehmood/building-a-multi-terminal-restaurant-pos-with-c-net-architecture-lessons-56e2>

> Relato de praticante que de fato construiu um PDV multi-terminal de restaurante — exatamente a lente cética pedida. Modos de falha concretos e citáveis: (1) tratar o offline como funcionalidade posterior custa US$ 30.000–50.000 só de refatoração, e o caminho correto é local-first desde o dia zero (toda ação grava primeiro num banco local no dispositivo e sincroniza depois); (2) 'impressão térmica é mais difícil do que parece' e exige orçamento extra de tempo; (3) o que separa demo de produto são as features chatas — perfis de usuário, logs de auditoria e tratamento de erro. Também caracteriza o estado da arte do mercado como sistemas 'lentos, não confiáveis, confusos para a equipe e impossíveis de manter', o que ajuda a explicar por que o dono está insatisfeito com o Altec/Next sem que isso justifique construir do zero.

**[high] Terminal API — Square Developer Documentation**  
<https://developer.squareup.com/docs/terminal-api/overview>

> Fonte primária que define a rota de fuga técnica mais importante para quem vai construir PDV próprio: o modelo semi-integrado. A Terminal API permite que um aplicativo de PDV próprio (iOS, Android, desktop ou web) opere o hardware da Square sem que o dado sensível de cartão passe pelo software do desenvolvedor — a Square absorve a certificação EMV e a conformidade PCI do terminal. Isso é o argumento decisivo contra 'construir o pagamento junto': integrar por pinpad/terminal certificado de terceiro elimina a certificação EMV por endpoint e reduz drasticamente o escopo PCI, que é onde projetos próprios costumam quebrar. Relevante também porque a PA-DSS foi aposentada em 28/10/2022 e substituída pelo PCI Secure Software Framework (SSF), padrão que se aplicaria a um PDV que tocasse dado de cartão diretamente.

**[high] Documentação oficial do TEF Stone (tefdoc.stone.com.br)**  
<https://tefdoc.stone.com.br/>

> Fonte primária brasileira sobre o equivalente local da certificação de pagamento — e a prova de que, no Brasil, o PDV próprio não fala direto com a adquirente. A automação comercial conversa com uma Casa TEF, que por sua vez conversa com Stone/Cielo/Rede. Stone e Rede exigem homologação técnica antes de qualquer implantação em produção, processo que pode levar semanas. As Casas TEF homologadas pela Stone são um conjunto fechado (Software Express, OKI, Linx, NTK Solutions, Auttar, VBI), o que significa que o projeto próprio precisa contratar e integrar uma delas, não substituí-la. Some-se a isso a homologação separada em ambiente de testes da SEFAZ para NFC-e, e o custo real de 'certificação' de um PDV brasileiro aparece como duas frentes distintas e recorrentes, não como um evento único.

**[medium] POS System Downtime Costs for Restaurants: What the Numbers Actually Look Like**  
<https://vivantcorp.com/pos-system-downtime-costs-for-restaurants-what-the-numbers-actually-look-like/>

> Quantifica o item 'suporte 24/7' — o custo escondido que mata PDV próprio de operação única. Restaurante perde em média US$ 5.400–5.600 por hora de indisponibilidade do PDV, e 82% dos comerciantes tiveram ao menos uma interrupção significativa no último ano (73% dos operadores relatam perda de receita em quedas de internet). Decompõe o prejuízo além da venda perdida: 8 funcionários a US$ 15/h queimam US$ 120/h de folha parada, e estudo Visa de 2024 aponta que 30% dos clientes que sofrem falha de pagamento não voltam em 30 dias. O argumento derivado é o que interessa ao dono: construir o próprio PDV transfere para ele a obrigação de plantão em sexta à noite, algo que a assinatura de um fornecedor embute e que uma equipe interna de uma pizzaria não sustenta.

**[medium] Top Open Source POS Solutions: Features, Benefits, and Comparisons**  
<https://www.poszeo.com/blog-channel/open-source-pos-best-systems-how-to-choose/>

> Cobre a alternativa 'fork de open source como base' e o risco jurídico que quase ninguém avalia antes de começar. Compara Open Source POS, uniCenta oPOS (fork Java do Openbravo, GPLv3, multiloja com base centralizada), NexoPOS 4 e Odoo POS (edição open source sob LGPLv3, integrada a estoque, vendas e contabilidade de forma modular). O ponto crítico: o licenciamento importa se houver intenção de modificar, redistribuir ou embutir o PDV num serviço comercial — licenças copyleft como GPL e AGPL determinam se as customizações precisarão ser abertas. Para o QT isso separa dois cenários muito diferentes: uso interno de um fork (praticamente sem fricção de licença) versus a ambição futura de vender o sistema como SaaS a outros restaurantes (onde AGPL vira um problema real).

---

## FASE 3 — FETCH (claims extraídas por fonte)

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: Não informado na página (documentação viva, sem data de publicação; consultada em 17/08/2026). URL alvo doc.toasttab.com bloqueada pelo proxy de egress — conteúdo recuperado via índice de busca das mesmas páginas oficiais do Toast Developer Guide (apiOverview.html, authentication.html, apiRateLimiting.html, devApiAccessUserGuide.html, apiStock.html, menu_information_config_api.html). · 5 claims

**1. [central]** As APIs Toast são REST/JSON autenticadas por OAuth 2.0 client-credentials (token bearer obtido em POST /authentication/login, com validade limitada informada na resposta), e o endereçamento multi-loja é feito por header: cada requisição indica o restaurante-alvo no campo HTTP Toast-Restaurant-External-ID contendo o GUID da loja. Esse é o padrão de multi-tenancy 'um token de parceiro + N lojas por header' que serve de referência arquitetural para um PDV próprio multi-tenant.

> _"To specify the restaurant that is the subject of a Toast API request, you include the Toast system GUID for that restaurant in the Toast-Restaurant-External-ID HTTP header field. For example, Toast-Restaurant-External-ID: 47286e0a4-4fef-9230-b3dae11e7a9."_

**2. [central]** O acesso de ESCRITA às APIs Toast não é aberto: exige entrada no programa Toast Partner Integrations, com aplicação formal e processo de certificação. O chamado 'Standard API access' entrega credenciais somente-leitura, sem POST/PUT/PATCH/DELETE — ou seja, integrar-se de fato ao ecossistema Toast é um processo de homologação com gatekeeping do fornecedor, análogo à homologação exigida por iFood/Rappi no Brasil.

> _"Standard API access provides you with credentials with read-only access to Toast's APIs, which you can use to read and review data from a single location or multiple locations in your management group. However, write access is not included with Standard API access, so your integration can only read data from Toast."_

**3. [supporting]** A Toast impõe rate limits explícitos e granulares por endpoint e por loja: limite padrão de 20 requisições/segundo e 10.000 requisições por 15 minutos; GET /ordersBulk limitado a 5 req/s por cliente por loja; GET /menus limitado a 1 req/s por loja. O rate limit é aplicado por restaurante quando o header Toast-Restaurant-External-ID está presente e por endereço IP quando ausente — restrição que inviabiliza sincronização por polling agressivo e empurra a arquitetura para webhooks/eventos.

> _"The GET /menus endpoint of the menus API uses an endpoint rate limit for each client of one request per second per location. ... When the Toast-Restaurant-External-ID header is included in the request, then rate limiting is applied per restaurant location. If the Toast-Restaurant-External-ID header is absent, then rate limiting is applied per IP address."_

**4. [supporting]** O modelo de dados da Toast é GUID-cêntrico: o cardápio é exposto pela configuration/menus API em JSON contendo os GUIDs de cada componente de menu, e são esses GUIDs que o integrador usa para montar pedidos válidos e consultas de preço na orders API. A validação de pedido, portanto, depende de referenciar entidades de cardápio versionadas por identificador estável — decisão de modelagem central para quem for construir comanda/pedido próprio.

> _"The menu resources available from the configuration API provide JSON representations of the menu components for your restaurant, including Toast GUIDs for menu components that can be used to submit pricing queries to the orders API."_

**5. [supporting]** A superfície de API da Toast é decomposta em domínios funcionais distintos — orders, menus (V2 e V3), labor, restaurants/configuration, stock, packaging, partners, restaurant availability, cash management, kitchen, gift cards e loyalty — e a stock API modela disponibilidade como estado de três valores (em estoque, esgotado, quantidade baixa) no nível de item E de modificador, que é exatamente o mecanismo de '86/pausar item' necessário num PDV com delivery.

> _"The stock API provides inventory information for menu items and modifiers, including the stock status (in stock, out of stock, or low quantity) and may include quantity information."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: Não informado na página (sem data de publicação/atualização explícita); as APIs são descritas como lançadas "earlier this year" em relação à publicação. Acesso em 17/08/2026. · 5 claims

**6. [central]** A Oracle disponibiliza duas APIs de nova geração para o Simphony — Simphony Transaction Services Gen2 e Business Intelligence API — ambas RESTful, escaláveis e entregues em nuvem, definindo o padrão arquitetural (REST/cloud) do POS enterprise de referência.

> _"highly scalable and secure RESTful APIs"_

**7. [supporting]** A Business Intelligence API do Simphony expõe dados transacionais, operacionais e de cozinha em tempo real, com latência declarada de cerca de 90 segundos até estarem disponíveis para consumo em dashboards de analytics — um benchmark concreto de retaguarda/BI para quem for construir o próprio sistema.

> _"real-time access to key Simphony transactional, operational, and kitchen data ... ready in 90 seconds to be consumed in the restaurant analytics dashboard"_

**8. [supporting]** A Transaction Services Gen2 cobre pedido omnicanal, operações de combos complexos e dados enriquecidos de item de menu (alérgenos, informação nutricional e imagens), indicando os requisitos mínimos do modelo de dados de cardápio/pedido de um PDV moderno.

> _"access to enhanced menu item data (allergens, nutritional, and images)"_

**9. [central]** A integração com o Simphony passa obrigatoriamente por um programa formal de homologação — o Simphony Partner Integration Program — que fornece documentação, um ambiente Simphony Lab temporário gratuito para desenvolvimento/teste e uma etapa de validação antes da publicação no Simphony Cloud Marketplace.

> _"Our developer-friendly program provides partners with access to POS integration resources during development for guidance, free temporary Simphony Lab for development/testing, and validation once their integration is ready."_

**10. [supporting]** Middlewares de delivery e ferramentas de back-office citados na pesquisa já figuram como parceiros validados nas novas APIs do Simphony — incluindo Deliverect, Itsacheckmate, Apicbase e Tenzo — evidenciando o padrão de mercado de integrar agregadores via middleware em vez de conectar cada marketplace diretamente ao PDV.

> _"Aigens, CBORD - Cstore, Deliverect, Fanz, Future Ordering, Itsacheckmate, Line10, Pej, Vouch, Apicbase, CustomerX.i, Shogo, and Tenzo"_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · 4 claims

**11. [supporting]** O acesso à API de produção da Toast não é aberto: as credenciais de produção só são emitidas pela equipe de integrações da Toast DEPOIS que a integração passa por uma certificação formal, e mesmo então a integração entra primeiro em fase alpha habilitada para um único restaurante antes de qualquer expansão.

> _"After your integration is certified, the Toast integrations team issues production credentials and your integration enters the alpha phase. The alpha phase aims to ensure that there is nothing preventing the integration's usage or negatively impacting restaurant operations. During this phase, your integration is enabled for a single restaurant."_

**12. [supporting]** A homologação técnica da Toast é uma 'certification call' de uma hora, em formato de demo interativa, na qual a Toast revisa os workflows reais da integração (polling de dados históricos, envio de dados à plataforma, obtenção de relatórios e reconciliação entre os dados do parceiro e os da Toast) no ambiente de produção.

> _"The certification call is a one-hour interactive demo-style review of your integration workflows. The demo is meant to reproduce your integration experience as accurately as possible in the production environment while checking the following workflows: how you poll historical data, how you send data to the Toast platform if applicable, and how to retrieve restaurant reports, and how your Toast data and the Toast platform data align."_

**13. [supporting]** Antes da disponibilidade geral, a Toast exige uma fase beta com 3 a 5 locais ou grupos de gestão reais usando a integração em produção por várias semanas — ou seja, a homologação inclui validação operacional em campo, não apenas testes técnicos.

> _"You choose three to five locations or management groups to participate in the beta phase. Each restaurant or restaurant group should use the integration in the production environment for several weeks, which gives them enough time to familiarize themselves with the integration and adopt it into their daily workflows."_

**14. [tangential]** A integração com a Toast exige a assinatura prévia de um contrato de parceria (partner agreement) com termos comerciais negociados entre as partes, condição obrigatória para avançar no processo de desenvolvimento da integração — ou seja, é uma barreira contratual/comercial, não só técnica.

> _"The partner agreement defines the details and business terms of the partnership between the integration partner and Toast. The partner agreement must be signed before moving forward in the integration development process."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · 5 claims

**15. [supporting]** O Linx Degust PDV suporta roteamento de KDS por terminal de PDV: o mesmo produto pode ser enviado para telas de cozinha (KDS) diferentes dependendo de qual PDV registrou o pedido, e não apenas por regra global de produto.

> _"Diferente da configuração geral, nesta podemos especificar que cada PDV envie um produto para determinado(s) KDS(s), e um outro PDV envie esse mesmo produto para outro(s) KDS(s)."_

**16. [supporting]** O roteamento por PDV não é o comportamento padrão: precisa ser habilitado por uma flag específica chamada "Envio por PRODUTO x PDV", no menu "Configurações e cadastros" > "KDS - Kitchen Display System".

> _"Para habilitar essa configuração, acesse o menu "Configurações e cadastros" > "KDS - Kitchen Display System" e habilite as opção "Envio por PRODUTO x PDV"."_

**17. [supporting]** O modelo de dados de roteamento do Degust limita cada produto a no máximo 3 destinos de KDS simultâneos, expostos como campos fixos "TRP 1", "TRP 2" e "TRP 3" (TRP é a nomenclatura legada da Linx para o terminal/tela de produção, usada de forma intercambiável com KDS).

> _"Serão apresentadas as opções "TRP 1", "TRP 2" e "TRP 3", permitindo configurar até 3 KDSs para cada produto."_

**18. [tangential]** A configuração de roteamento de KDS no Degust é feita por navegação em árvore de menus numerada de aplicação desktop legada ("24 Relatórios, Impressoras e KDS" > "14 KDS por PDV"), com consulta filtrada por PDV e Grupo e gravação via tecla de função F5 — evidência do padrão de UX de retaguarda de PDV brasileiro consolidado.

> _"acesse "Configurações e cadastros" > "24 Relatórios, Impressoras e KDS" > "14 KDS por PDV". Selecione o PDV, o Grupo (caso necessário) e clique em "Consultar"."_

**19. [tangential]** A matriz de roteamento é configurada manualmente PDV a PDV, sem herança ou propagação automática entre terminais — cada PDV exige repetir todo o processo de configuração dos produtos.

> _"Agora basta repetir o processo para os outros PDVS, configurando a particularidade de cada um para os produtos."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: Repositório criado em 2026-05-07 (created_at 2026-05-07T07:51:42Z); último push em 2026-08-17T17:15:41Z — projeto com ~3 meses de vida na data da consulta (17/08/2026) · 5 claims

**20. [central]** FloCafe é um PDV para cafés/restaurantes licenciado sob MIT (permissiva, permite fork fechado e white-label), posicionado como offline-first e sem tiers pagos — ou seja, é uma base legalmente utilizável para quem quer construir o próprio sistema em vez de assinar um SaaS. Metadados do repositório confirmam: license MIT, linguagem TypeScript, 42 stars, 19 forks, 30 issues abertas.

> _"Free, open-source, offline-first point of sale for cafés, restaurants, and small kitchens."_

**21. [central]** A arquitetura de referência do FloCafe é um stack local-first concreto e replicável: Electron como runtime desktop, Express/TypeScript como API (porta 3001), Next.js/React/Tailwind/shadcn no front, SQLite via better-sqlite3 em modo WAL como banco, WebSocket para tempo real e ESC/POS via node-thermal-printer para impressão térmica (USB, rede e Bluetooth) — exatamente o conjunto de camadas exigido de um PDV de restaurante moderno.

> _"SQLite via better-sqlite3 in WAL mode"_

**22. [central]** O 'offline-first' do FloCafe é implementado como banco SQLite local único na máquina do estabelecimento com serviços LAN (API 3001 + servidor de KDS standalone 3002 via WebSocket), e não como replicação distribuída/CRDT entre terminais; a nuvem (Google Drive, WhatsApp, relatórios) é opcional e não bloqueia a operação. Isso demonstra que resiliência de caixa pode ser obtida sem motor de sync distribuído, mas também expõe o limite: multi-terminal com resolução de conflito não está resolvido nesse desenho.

> _"stays in a local SQLite database, so the counter keeps working when the internet does not."_

**23. [central]** As regras tributárias do FloCafe são entregues como pacotes de dados assinados e versionados (não hardcoded em código), mas os packs empacotados cobrem apenas Índia e Tailândia — apesar de o produto já ter localização em português do Brasil. Ou seja: não há emissão de documento fiscal brasileiro (NFC-e, SAT-CF-e, CF-e, MFE) nem certificado digital A1/A3, e toda a camada fiscal-BR teria de ser construída do zero sobre essa base.

> _"Country tax rules ship as signed, versioned data files, not code."_

**24. [supporting]** O FloCafe já cobre o núcleo operacional de restaurante fora da camada fiscal: tipos de pedido balcão/salão/retirada/delivery, gestão de mesas com pedidos em espera e divisão de conta, modificadores e adicionais, descontos, fidelidade, KDS com múltiplas estações e comandas de cozinha, importação/exportação de cardápio em CSV e backup/restore local — o que delimita quanto do escopo de um PDV próprio é commodity e quanto é diferenciação real.

> _"Kitchen display, kitchen stations, and kitchen order tickets."_

### Fonte — qualidade: `primary` · publicada: Repositório criado em 2024-05-23; última atualização registrada na API do GitHub em 2026-08-17 (README sem data de publicação explícita). Métricas na data da consulta (17/08/2026): 40 stars, 14 forks, 0 issues abertas, ~391 commits, branch padrão `master`, linguagem principal TypeScript. · 5 claims

**25. [central]** O POSR não é software livre no sentido OSI: apesar de se anunciar como "Open Source", ele é licenciado sob a POSR Source Available License (PSAL) v1.0, que permite usar/modificar para operação própria mas PROÍBE revender/redistribuir como produto e PROÍBE oferecê-lo como SaaS hospedado/multi-tenant — só liberado mediante licença comercial paga negociada com o autor (ahmedali5530@gmail.com). Isso o desqualifica como base para quem pretenda transformar o PDV em produto SaaS para terceiros, e o limita a uso interno de um único operador (como a QT Pizza Bar).

> _"POSR operates under the "POSR Source Available License (PSAL) v1.0." Users may view, modify, and run the software for their own operations. Prohibited activities include "selling, reselling, or redistributing the Software as a product" and "offering it as a hosted/multi-tenant SaaS." A "Commercial License" is available through ahmedali5530@gmail.com for white-labeling and enterprise needs."_

**26. [central]** O POSR implementa arquitetura offline-first de PDV com stack React.js no frontend, IndexedDB como banco local no navegador, SurrealDB como banco central e comunicação em tempo real por WebSockets — um padrão de referência concreto (local cache + realtime sync) para o modelo offline-first exigido de um PDV de restaurante, embora sem CRDT nem event sourcing declarados.

> _"The system utilizes "React.js (Frontend)" with "IndexedDB" for client-side storage and "SurrealDB" for the database layer, operating through a "Websockets Architecture." ... The platform features "offline-first architecture" ensuring operations continue during network disruptions."_

**27. [supporting]** A impressão é resolvida por um servidor de impressão Node.js independente do PDV, com suporte ESC/POS sobre USB, Serial, Rede (TCP/IP) e Bluetooth, e builders separados para comanda de cozinha, cupom do cliente, romaneio de delivery e relatório de vendas — padrão arquitetural de desacoplar a fila de impressão do processo de venda para que a impressora não bloqueie o caixa.

> _"The system provides "ESC/POS Printing Support" across "USB, Serial, Network (TCP/IP), or Bluetooth" interfaces. It includes specialized builders for kitchen tickets, customer receipts, delivery slips, and sales reports, with an "Independent Node.js print server" ensuring printing doesn't interrupt main POS operations."_

**28. [supporting]** O KDS do POSR é multi-estágio e configurável pelo lojista, com roteamento por estação (station-based routing) e processamento paralelo entre estações — demonstrando que roteamento de itens por praça/estação e estágios customizáveis de preparo (Recebido → Preparando → Pronto → Servido) são requisitos padrão de um KDS moderno, não recursos avançados opcionais.

> _"The KDS supports "Customizable Preparation Stages" allowing restaurants to "Create custom kitchen stages for complex workflows" with "Station-Based Routing" that automatically directs dishes to designated stations and enables "Parallel Processing" across multiple workstations."_

**29. [central]** O POSR não cobre nada do stack fiscal ou de pagamentos brasileiro: os gateways suportados são Stripe, PayPal, JazzCash, M-Pesa e Telebirr — nenhum TEF, Pix, Stone/Cielo/Rede/PagSeguro — e o README não menciona emissão de documento fiscal (NFC-e/SAT/CF-e). Adotá-lo como base no Brasil exigiria construir do zero toda a camada fiscal e de meios de pagamento locais.

> _"Supported gateways include "Stripe (Credit/Debit Cards)," "PayPal," and mobile solutions like "JazzCash / M-Pesa / Telebirr.""_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: 2023-11-30 · 5 claims

**30. [central]** PowerSync é uma camada de sincronização bidirecional Postgres⇄SQLite cujo objetivo declarado é permitir arquitetura local-first/offline-first, em que o código do app lê e escreve direto num banco SQLite embarcado no dispositivo e a sincronização com o backend ocorre em segundo plano — exatamente o padrão exigido por um PDV de restaurante que precisa continuar vendendo com a internet caída.

> _"The goal of PowerSync is to give developers significant leverage in implementing a local-first (or offline-first) architecture, where app code works directly with a client-side embedded database which automatically syncs with a backend database in the background."_

**31. [central]** As escritas locais no SQLite são aplicadas sobre o último checkpoint recebido do servidor e simultaneamente persistidas numa fila de upload; se o terminal estiver offline ou com rede instável, o SDK cliente reenvia automaticamente os itens da fila. Esse é o mecanismo que garante que comandas/pedidos abertos durante uma queda de link não se percam.

> _"Changes to the local SQLite database are applied on top of the last checkpoint received from the server, as well as being persisted into an upload queue. If the user is offline or network connectivity is unreliable, the client SDK will automatically retry uploading the changes in the queue."_

**32. [central]** A replicação é PARCIAL e declarativa: as Sync Rules definem quais dados vão para quais usuários, e o PowerSync Service faz um snapshot inicial e depois atualiza o cache de forma incremental via replicação lógica padrão do Postgres (consumindo um replication slot para captar INSERT/UPDATE/DELETE em nível de linha). Isso resolve o particionamento multi-tenant (cada loja/terminal só baixa o próprio recorte de dados) sem código de sincronização manual.

> _"The PowerSync Service initially takes a snapshot of data defined in the sync rules, and then incrementally updates its cache whenever the data changes, using standard Postgres logical replication."_

**33. [supporting]** No lançamento da v1.0 os SDKs cliente oficiais cobriam Flutter, React Native e web (JavaScript) com SQLite compilado em WebAssembly rodando no navegador — o que define, na prática, o leque de stacks viáveis para o front de caixa e o KDS de quem for construir sobre PowerSync.

> _"SDKs are available for Flutter, React Native and web (JavaScript) which uses Wasm SQLite to run in browsers."_

**34. [tangential]** A PowerSync afirma que o motor de sincronização não é novo: é spin-off de uma plataforma full-stack cuja mesma tecnologia central roda em produção há mais de uma década, com dezenas de milhares de usuários corporativos em setores como energia, manufatura e mineração, e alega zero incidentes de perda de dados desde o lançamento original. É alegação do próprio fornecedor, não verificada por terceiros, mas relevante para avaliar risco de adotar a camada de sync como dependência crítica de um PDV.

> _"PowerSync is a spin-off from a full-stack app platform product where the same core sync technology has been in production for more than a decade, and is in daily use around the world by tens of thousands of enterprise users at Fortune 500 companies in industries such as energy, manufacturing and mining ... there have been zero incidents of data loss since the original release."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: Sem data de publicação declarada (página institucional viva). Verificado em 17/08/2026; a página oficial do projeto no SourceForge indicava atualização do repositório havia minutos no momento do acesso, indicando manutenção ativa. Nota metodológica: projetoacbr.com.br está bloqueado pelo proxy de egresso deste ambiente; o conteúdo foi obtido do texto indexado das páginas oficiais (projetoacbr.com.br/ e /sobre/, docs ACBrLib) e da página oficial do projeto em sourceforge.net/projects/acbr/, que foi buscada diretamente. Nenhuma menção a CBS/IBS ou Reforma Tributária foi encontrada nas páginas acessadas — isso precisa ser verificado direto no fórum/changelog do ACBr antes de virar premissa de projeto. · 5 claims

**35. [central]** O Projeto ACBr é 100% open source sob licença LGPL (o SourceForge oficial registra "GNU Library or Lesser General Public License version 2.0 (LGPLv2)"), o que significa que um PDV proprietário pode linkar os componentes fiscais sem abrir o próprio código e sem pagar royalties de licença — base viável para o emissor fiscal de um sistema próprio a partir de 2027.

> _"GNU Library or Lesser General Public License version 2.0 (LGPLv2)"_

**36. [central]** O ACBr cobre todos os modelos de documentos fiscais eletrônicos brasileiros relevantes para restaurante (ECF, NF-e, NFC-e, SAT-CF-e, MFe do Ceará e NFS-e), e cobre o ciclo completo de geração, transmissão, recepção e impressão desses documentos — ou seja, resolve NFC-e + SAT + MFe em uma única stack, sem precisar de um emissor por UF.

> _"O Projeto ACBr permite que aplicações atendam a todos os modelos de Tributação de Documentos Fiscais Eletrônicos no Brasil, como ECF, NFe, NFCe, SAT, Mfe e NFSe, com componentes que cuidam de todas as etapas: Geração, transmissão, recepção e Impressão desses documentos."_

**37. [central]** Os componentes ACBr são nativamente Object Pascal (Delphi/Lazarus), mas a ACBrLib os expõe como bibliotecas compartilhadas — DLL no Windows e .SO no Linux, em 32 e 64 bits, com convenções de chamada StdCall e Cdecl — consumíveis por C#, Java, Python, PHP, NodeJS, C++, VB6, Visual FoxPro, xHarbour e COBOL, o que permite usar o ACBr como camada fiscal de um PDV escrito em stack moderna (Node/Python/.NET) sem escrever Pascal.

> _"ACBrLib é compilada em Windows (DLL) e Linux (SO), nas arquiteturas 32 e 64 bits, com convenções de chamada StdCall e Cdecl."_

**38. [central]** O ACBr inclui o componente ACBrPosPrinter (encapsulado como ACBrLibPosPrinter) para impressão ESC/POS, resolvendo a impressão não-fiscal de cupom/comanda/KDS-backup de um PDV de restaurante com a mesma biblioteca que emite o documento fiscal.

> _"Cada componente principal do ACBr foi encapsulado em uma biblioteca independente, como o componente ACBrPosPrinter (para impressão em EscPos) encapsulado na biblioteca ACBrLibPosPrinter."_

**39. [supporting]** Além das bibliotecas, o ACBr oferece o ACBrMonitor, um processo residente em systray que aceita comandos por troca de arquivos TXT ou por sockets TCP/IP — padrão de integração que permite isolar a camada fiscal em um serviço local desacoplado do PDV, útil para arquitetura offline-first com sincronização.

> _"O ACBr inclui o ACBrMonitor, uma aplicação que fica oculta no Systray e aceita comandos através de uma sintaxe simples via troca de arquivos TXT ou Sockets (TCP/IP), e o ACBrLib, um conjunto de Bibliotecas compartilhadas (DLLs) que mapeiam os métodos e propriedades dos principais Componentes do Projeto ACBr."_

### Fonte — qualidade: `primary` · publicada: 2026-06-03 · 5 claims

**40. [central]** Em 03/06/2026 a Receita Federal e o Comitê Gestor do IBS publicaram, via Ato Conjunto RFB/CGIBS nº 2/2026 (DOU de 03/06/2026), o Manual de Integração e o Swagger da Plataforma Pública do Split Payment, disponíveis publicamente e sem cadastro no Portal Nacional da Tributação de Bens e Serviços (consumo.tributos.gov.br, menu Manuais) — ou seja, já existe especificação técnica oficial e versionada (v1.0) que qualquer projeto de PDV iniciado em 2027 pode consultar hoje.

> _"[Conteúdo da página recuperado via WebSearch — fetch direto de www.gov.br bloqueado pelo proxy de egresso] "On June 3, 2026, the Brazilian Internal Revenue Service (RFB) and the IBS Management Committee (CGIBS) published Ato Conjunto RFB/CGIBS nº 2/2026 in the Official Gazette... The publication includes the Integration Manual and Swagger documentation of the technological solution... The documents are publicly available without registration at the National Portal for Taxation of Goods and Services (consumo.tributos.gov.br) and in the Official Gazette (DOU).""_

**41. [central]** A Plataforma Pública do Split Payment é um HUB de comunicação entre instituições operadoras de arranjo de pagamento / prestadores de serviços de pagamento eletrônico (PSPs) e o fisco (RFB e CGIBS) — a obrigação de segregar e recolher CBS e IBS na liquidação financeira recai sobre o adquirente/PSP, não sobre o software de PDV ou ERP do comerciante. Para quem vai construir o próprio PDV, isso significa que a integração com a Plataforma Pública NÃO é um requisito direto do PDV; o requisito do PDV é conciliar recebimento líquido e emitir o documento fiscal com os dados que o PSP usará.

> _"[Conteúdo da página recuperado via WebSearch — fetch direto bloqueado] "The Public Split Payment Platform functions as a communication HUB between payment system operators or electronic payment service providers and government entities – the Brazilian Internal Revenue Service and the IBS Management Committee." / "...electronic payment service providers and payment system operators, who will perform the segregation and collection of CBS and IBS values to the RFB and CGIBS in the financial settlement of consumption transactions.""_

**42. [central]** A primeira versão (v1.0) do Manual de Integração cobre seis arranjos de pagamento — boleto, Pix Dinâmico, Pix Automático, Pix Estático, TED e TEF — e NÃO inclui cartões de crédito/débito, que são o meio de pagamento dominante em restaurante. Cartões e vendas B2C entram em etapa posterior, com data a ser definida por ato conjunto RFB/CGIBS.

> _"[Recuperado via WebSearch, corroborado pelo Manual de Integração v1.0 em cgibs.gov.br] "This first version of the Manual covers six arrangements: boleto, Dynamic Pix, Automatic Pix, Static Pix, TED and TEF." / "Boleto, Pix, TED e TEF são os arranjos que entram na primeira fase, em 2027, enquanto cartões e vendas ao consumidor final (B2C) entram depois, em etapa com data ainda a ser definida por ato conjunto da RFB e do CGIBS.""_

**43. [supporting]** A API da Plataforma Pública opera sob arquitetura orientada a eventos e define dois ciclos de vida distintos conforme o meio de pagamento: ciclo completo (boleto, Pix Dinâmico, Pix Automático) e liquidação direta (Pix Estático, TED, TEF).

> _"[Recuperado via WebSearch a partir do Manual de Integração v1.0] "The API operates under an event-oriented architecture and monitors different life cycles according to the payment method used: Complete cycle applicable to longer or dynamic flows, such as Boleto, Pix Dinâmico and Pix Automático, and direct settlement applicable to instantaneous and direct transactions, such as Pix Estático, TED and TEF.""_

**44. [central]** No modelo de split payment, ao pagamento eletrônico do consumidor o valor de CBS e IBS é segregado e recolhido automaticamente ao fisco sem passar pelo caixa do fornecedor — o que altera o fluxo de caixa e exige que o PDV concilie valor bruto vendido contra valor líquido recebido, incluindo para optantes do Simples Nacional, que poderão ter IBS/CBS quitados automaticamente na liquidação financeira a partir de 2027.

> _"[Recuperado via WebSearch] "when a consumer makes an electronic payment, the value corresponding to consumption taxes CBS (Contribution on Goods and Services) and IBS (Tax on Goods and Services) is automatically segregated and collected directly by the government, without passing through the supplier's cash register." / "As empresas optantes pelo Simples Nacional poderão ter débitos do Imposto sobre Bens e Serviços (IBS) e da Contribuição sobre Bens e Serviços (CBS) recolhidos e quitados automaticamente no momento da liquidação financeira das transações, por meio do split payment, a partir de 2027.""_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: não informada na página (documentação viva, sem data de publicação exposta) · 5 claims

**45. [central]** O iFood exige que a integração faça polling do endpoint /polling a cada 30 segundos para não perder pedidos, e a loja (merchant) só permanece com status ONLINE enquanto esse polling ocorre — se o polling parar, o merchant perde o status online. Isso significa que um PDV próprio precisa de um serviço de sincronização sempre ativo (não pode depender só do terminal de caixa ligado), com resiliência a queda de internet.

> _"Receiving order events via polling or webhook, making requests to the /polling endpoint regularly every 30 seconds to not miss any orders. […] The merchant remains online while your integration performs event polling every 30 seconds; if polling stops, the merchant loses online status. […] For polling requests, there is a limitation of one request every 30 seconds."_

**46. [central]** É obrigatório enviar POST /events/acknowledgment para todos os eventos recebidos (status 200) imediatamente após o polling, com limite de até 2000 event IDs por requisição (dividindo em múltiplas requisições se necessário), e a aplicação precisa tratar eventos duplicados descartando-os. Ou seja, o PDV próprio precisa de idempotência e deduplicação por event ID no seu pipeline de pedidos.

> _"Send POST /events/acknowledgment for all received events (status 200) immediately after the polling request. Always send /acknowledgment when receiving new events to avoid receiving them again. […] limit up to 2000 event IDs per /acknowledgment request, dividing into multiple requests if necessary. […] handle duplicate events received in polling by discarding them if they've been delivered more than once."_

**47. [central]** A homologação do iFood só aceita solicitações feitas por conta Profissional (CNPJ) — cadastros de conta Pessoal/Estudante (CPF) são recusados — e o teste é feito sobre o aplicativo inteiro pronto, não apenas sobre as chamadas de API. Isso implica que construir um PDV próprio a partir de 2027 exige o app funcional completo antes de conseguir o acesso produtivo à API de Pedidos.

> _"To perform application homologation, the application must already be ready, and tests are conducted on the entire APP, not just on API calls. Homologation requests with Personal/Student account registrations (CPF) will not be accepted - only Professional accounts (CNPJ) are allowed."_

**48. [supporting]** Antes de cancelar um pedido, é obrigatório consultar os códigos/motivos válidos naquele momento via endpoint /cancellationReasons e expor essa lista na interface do PDV para o operador escolher, antes de chamar /requestCancellation. Isso é um requisito de UI do frente de caixa imposto pelo iFood, não apenas de backend.

> _"Before requesting a cancellation, it is mandatory to consult the codes/reasons available at the moment of the order through the /cancellationReasons endpoint, and this list of codes/reasons should be made available in the POS system for the POS user to choose which reason to use."_

**49. [supporting]** O endpoint /readyToPickup é obrigatório para pedidos TAKEOUT e DINE_IN, enquanto /dispatch é usado para início de entrega (e não deve ser usado em takeout) e /startPreparation é opcional mas recomendado (especialmente para pedidos agendados e para o evento RECOMMENDED_START_PREPARATION). O PDV próprio precisa implementar máquina de estados distinta por modalidade de pedido.

> _"The /readyToPickup endpoint is mandatory for TAKEOUT and DINE_IN orders. […] When the delivery starts, it's necessary to send the /dispatch request, which generates a notification for the user informing that their order is out for delivery. However, do not use /dispatch for takeout. […] This request [startPreparation] is optional but its use is recommended […] especially for scheduled orders and when using the RECOMMENDED_START_PREPARATION event."_

### Fonte — qualidade: `primary` · publicada: not stated on page (living API documentation; retrieved 2026-08-17) · 5 claims

**50. [central]** [RETRIEVAL CAVEAT: developer.ifood.com.br is blocked by this session's egress proxy — WebFetch, en-US mirror, r.jina.ai and web.archive.org all failed with 403. The content below came from WebSearch snippets of the page, NOT from verbatim page text. Treat all 'quotes' as paraphrases and re-verify before quoting in the final report.] iFood's Order module requires the integrator's system to poll the /polling endpoint every 30 seconds; if polling stops, the merchant is marked offline and stops receiving orders.

> _"[SEARCH-SNIPPET PARAPHRASE, NOT VERBATIM] 'Make requests to the /polling endpoint regularly every 30 seconds to not miss any orders. Without regular polling, the store can be marked as offline and stop receiving orders.' — snippet returned for developer.ifood.com.br/pt-BR/docs/guides/modules/order/workflow/"_

**51. [central]** [SAME RETRIEVAL CAVEAT] Every polling response must be followed by POST /acknowledgment for ALL received events (including event types the POS does not use), otherwise the same events are redelivered; each acknowledgment request accepts up to 2000 event IDs, and events disappear from polling after 8 hours.

> _"[SEARCH-SNIPPET PARAPHRASE, NOT VERBATIM] 'Always send /acknowledgment when receiving new events to avoid receiving them again... Send acknowledgment for each polling with events and for all events, even those not used by your system... Each request accepts up to 2000 IDs... Events disappear from polling after 8 hours.'"_

**52. [central]** [SAME RETRIEVAL CAVEAT] Order confirmation is asynchronous: POST https://merchant-api.ifood.com.br/order/v1.0/orders/{id}/confirm returns HTTP 202 Accepted, and the order is only effectively confirmed when a CONFIRMED (or CANCELLATION_REQUEST_FAILED) event later appears in polling; confirmation is mandatory within 8 minutes.

> _"[SEARCH-SNIPPET PARAPHRASE, NOT VERBATIM] 'Confirmation returns status 202 (asynchronous), and the order is only effectively confirmed when the confirmation event appears in polling... Obrigatório dentro de 8 minutos... Verify the result in the next polling — it will arrive as event CONFIRMED or CANCELLATION_REQUEST_FAILED.'"_

**53. [central]** [SAME RETRIEVAL CAVEAT] The iFood order lifecycle a POS must model consists of the events PLACED, CONFIRMED, SEPARATION_STARTED, SEPARATION_ENDED, READY_TO_PICKUP, DISPATCHED, CONCLUDED and CANCELLED, and the integrator must implement idempotency — a repeated PLACED event must be discarded rather than creating a duplicate order.

> _"[SEARCH-SNIPPET PARAPHRASE, NOT VERBATIM] 'The order events include: PLACED, CONFIRMED, SEPARATION_STARTED, SEPARATION_ENDED, READY_TO_PICKUP, DISPATCHED, CONCLUDED, and CANCELLED... If you receive a repeated PLACED event, discard it and do not create a new order... Persist events before sending acknowledgment.'"_

**54. [supporting]** [SAME RETRIEVAL CAVEAT — this item also draws on the sibling page /pt-BR/docs/guides/order/homologation/] Multi-store integrations filter events with the x-polling-merchants header, limited to roughly 100 merchants per request (up to ~500 stores split across requests), and iFood homologation is only granted to CNPJ (Professional) developer accounts — CPF/Personal/Student registrations are rejected.

> _"[SEARCH-SNIPPET PARAPHRASE, NOT VERBATIM] 'Use the x-polling-merchants header whenever you need to filter events from one or more merchants. For large networks, use the x-polling-merchants header to filter up to 500 stores at a time, separating requests of 100 each... Homologation requests with Personal/Student account registrations (CPF) will not be accepted. Only requests with Professional account registration (CNPJ).'"_

### Fonte — qualidade: `secondary` · 4 claims

**55. [central]** AVISO DE PROVENIÊNCIA: dev-portal.rappi.com está bloqueado pelo proxy de egress deste ambiente — a página-alvo NÃO foi lida diretamente. As afirmações abaixo vêm do índice secundário github.com/api-evangelist/rappi, que descreve a Rappi Partners REST API. Segundo essa fonte, a autenticação da API de parceiros da Rappi usa OAuth 2.0 client-credentials, com client_id/client_secret emitidos apenas após onboarding manual, troca de token no endpoint POST token/login/integrations, e reemissão do bearer token pelo menos semanalmente.

> _"partners receive a client_id and client_secret from Rappi after manual onboarding, exchange them at POST token/login/integrations for a bearer access token, and re-issue the token at least weekly."_

**56. [central]** [Fonte: índice api-evangelist/rappi no GitHub, não o portal oficial] O acesso à API da Rappi não é self-service: exige aprovação de um contato comercial da Rappi, após o que o parceiro recebe credenciais de ambiente de desenvolvimento e só então um caminho de promoção para produção — ou seja, existe processo de homologação obrigatório antes de um PDV próprio poder integrar.

> _"Access is not self-serve — a Rappi business contact must approve onboarding, after which partners receive development-environment credentials and an integration path to production."_

**57. [supporting]** [Fonte: índice api-evangelist/rappi no GitHub, não o portal oficial] A superfície de integração da Rappi é dirigida explicitamente a restaurantes, varejistas e provedores de middleware/PDV aprovados, cobrindo gestão de menu e catálogo, disponibilidade de produto e loja, aceite e progressão de pedidos, e reconciliação financeira.

> _"The integration surface used by approved restaurants, grocery and retail merchants, and middleware/POS providers to operate on the Rappi marketplace."_

**58. [supporting]** [Fonte: índice api-evangelist/rappi no GitHub, não o portal oficial] A Rappi opera um sistema de webhooks paralelo à API REST, entregando eventos de ciclo de vida de pedido e atualizações de loja em URLs de callback hospedadas pelo parceiro — o que implica que um PDV próprio precisa expor endpoint HTTP público e disponível para receber pedidos da Rappi.

> _"Webhook events deliver order lifecycle and store updates to partner-hosted callback URLs."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### Fonte — qualidade: `primary` · publicada: 2026-08-03 (Open Delivery v1.7.1, changelog date; repo commit 2026-08-05). Open Delivery v2.0.0-rc: julho de 2026; último commit do repo v2 em 2026-08-14. · 5 claims

**59. [central]** NOTA DE PROVENIÊNCIA: a URL pedida (developer.opendelivery.com.br/api-portal/content/open-delivery) foi bloqueada pelo proxy de egresso (403 de política, host não permitido; www.opendelivery.com.br, abrasel.com.br e developers.deliverydireto.com.br também bloqueados). O conteúdo foi obtido do material primário idêntico publicado pela própria Abrasel no GitHub: repositórios oficiais Abrasel-Nacional/opendelivery (branch gh-pages, que gera o portal V1, arquivos README.md, CHANGELOG.md e openapi.yaml) e Abrasel-Nacional/opendelivery-v2 (fonte de docs.opendelivery.com.br). CLAIM VERIFICÁVEL: o Open Delivery não é um produto nem um serviço hospedado — não existe servidor central nem baseURL, e cada empresa que adota o padrão precisa hospedar os próprios endpoints REST na sua infraestrutura; não há ambiente de produção mantido pelo padrão, apenas um sandbox de testes. Consequência para quem vai construir PDV próprio: aderir ao Open Delivery significa IMPLEMENTAR e OPERAR o servidor da API, não apenas consumir uma API de terceiro.

> _"Open Delivery does not have a server or baseURL. It is up to each company that implements the standard to use its infrastructure to host the endpoints. You can use the **[Sandbox Enviroment](#section/Sandbox)** to test your requests and responses, but there is no Production Enviroment. Once your system or platform is compliant to the standard, you will be able to integrate with other companies also compliant to the standard."_

**60. [central]** A versão v1.7.1 do Open Delivery, publicada em 03/08/2026, adicionou o campo opcional `billingAddress` ao objeto `takeout` do schema Order especificamente para cumprir o Ajuste SINIEF nº 9/2026, que passou a exigir endereço de cobrança em pedidos do tipo TAKEOUT para permitir a emissão de NFC-e. Isso demonstra que o padrão de integração de delivery brasileiro já carrega requisitos fiscais brasileiros embutidos no payload do pedido — um PDV próprio precisa capturar e persistir esse dado vindo do marketplace para emitir NFC-e de retirada.

> _"Added new optional field `billingAddress` to the `takeout` object within the Order schema. This is the customer's billing address, added to comply with fiscal regulation (Ajuste SINIEF nº 9/2026) that requires billing address information for TAKEOUT order types to enable NFC-e issuance."_

**61. [central]** Na V1 do Open Delivery a autenticação é OAuth2 client credentials com UM par clientId/clientSecret POR ESTABELECIMENTO — mesmo quando vários estabelecimentos usam o mesmo Software Service (PDV) — e existe um único escopo `od.all` para todos os endpoints; webhooks são exceção e não usam OAuth. Na V2 esse modelo passa a ser `client_credentials_merchant` (legado), sendo recomendado `client_credentials_application` (um par por aplicação) e escopos granulares por capability (`od.orders`, `od.menu`, `od.logistics`, `od.crm`, `od.all`). Para um PDV multi-tenant isso é diferença direta de custo operacional de provisionamento de credenciais.

> _"The **Ordering Application** or **Logistics Service** MUST provide one `clientId` and `clientSecret` credentials for each individual merchant it will work with, even if these merchants use the same **Software Service**. […] As of the time of this release only one scope will be used for all endpoints: `od.all`."_

**62. [central]** O Open Delivery v2.0.0-rc está em Release Candidate desde julho de 2026, em período de validação com o ecossistema (revisão e pilotos), e ainda NÃO é estável para produção; a V1 (referência estável 1.7.x) permanece a versão de produção até a promoção da V2 a Stable, com coexistência declarada via campo `supportedVersions` no documento well-known de Discovery. Para um projeto que começa a construir em 2027, isso significa alvo móvel: implementar V1 hoje e planejar migração, ou apostar no RC da V2.

> _"| `2.0.0-rc` | Release Candidate — em validação | Julho 2026 | […] Durante o RC, implementadores **PODEM** iniciar protótipos e pilotos, mas **NÃO DEVEM** assumir estabilidade de produção da V2. A **V1 permanece a referência em produção** até a promoção da V2 a estável."_

**63. [central]** No protocolo Open Delivery não existe endpoint `POST /orders` para criar pedido (nem na extensão Indoor de salão): o pedido nasce na Ordering Application, é anunciado por evento `CREATED` (polling `GET /events:polling` + `POST /events/acknowledgment`, e/ou webhook) e o PDV busca o snapshot via `GET /orders/{orderId}`, que é a fonte de verdade do `status`; eventos são fatos imutáveis, devem ser deduplicados por `eventId` e podem chegar fora de ordem. Além disso, a V2 exige que uma operação de ciclo de vida já aplicada (ex.: confirm em pedido já CONFIRMED) retorne `202`, não `409`/`422` — erro comum que quebra PDVs na V1.

> _"**Não há `POST /orders`.** Fluxo canônico: 1. A Ordering Application cria o pedido no **seu** sistema. 2. Emite evento **`CREATED`** (polling e/ou webhook). 3. O Software Service faz ACK (se polling) e chama **`GET /orders/{orderId}`**. […] Se a operação **já foi aplicada** (ex.: confirm com pedido já `CONFIRMED`), o host **retorna `202`** — não `409`/`422` só por duplicidade."_

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims

### ⛔ fonte descartada (`sourceQuality: unreliable`) — 0 claims
