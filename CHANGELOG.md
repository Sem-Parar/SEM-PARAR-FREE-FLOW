# Changelog

Todas as mudanças relevantes deste repositório são registradas aqui. O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as datas seguem o padrão ISO (`AAAA-MM-DD`).

**Por que um changelog num repositório de conteúdo:** os dados de Free Flow mudam toda semana. Pórtico inaugura, inauguração é adiada, canal de pagamento muda de endereço. O changelog é o que permite a qualquer pessoa saber o que mudou e quando, e é o registro de frescor da base.

## [Não publicado]

- **Comparativo de tags de pedágio**, a peça do Programa Escolher: seis critérios de decisão, tabela das cinco operadoras autorizadas pela ARTESP e veredito por perfil de motorista. Produzida e revisada, **aguardando aprovação do cliente** antes de publicar.

---

## [0.18.0], 2026-12-01

O Sistema Anchieta-Imigrantes começou a cobrar. O total nacional vai de 105 para **109 pórticos de cobrança**, em **36 rodovias**, **20 concessionárias** e os mesmos **8 estados**. São Paulo vai de 38 para 42 pórticos, e a lista por município, de 66 para 67 cidades.

### Adicionado

- **Sistema Anchieta-Imigrantes, da Ecovias dos Imigrantes:** de `adiado` para `ativo`. Quatro pórticos cobram desde 0h de 01/12/2026: dois no km 33 da SP-150, um por sentido, um no km 29 da SP-160, sentido litoral, e um no km 37,3, sentido capital. A ARTESP autorizou o início em reunião do Conselho Diretor de 27/11/2026, e a confirmação veio da página da concessionária e do portal Siga Fácil, atualizado depois da 0h. Mudou em [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv) e [`dados/concessionarias-free-flow.csv`](dados/concessionarias-free-flow.csv), com linha nova em [`dados/tags-aceitas-free-flow.csv`](dados/tags-aceitas-free-flow.csv) e em [`dados/canais-oficiais-pagamento.csv`](dados/canais-oficiais-pagamento.csv).
- **[Free Flow no Sistema Anchieta-Imigrantes](rodovias/free-flow-anchieta-imigrantes.md) reescrita** para o sistema em operação: onde ficam os pórticos, o que mudou na tarifa, como pagar sem tag, a isenção da subida para quem desceu pelas praças entre 15 e 30/11/2026 (válida até 28/02/2027) e a resposta da concessionária de que não há desconto para usuário frequente. Os títulos de seção viraram perguntas.
- **Homologação da Elovias**, pela Portaria Senatran nº 883, publicada em 23/10/2026, que a revisão anterior não tinha localizado. A base de homologações vai de 15 para 16 linhas, e [Free Flow em Minas Gerais](estados/free-flow-mg.md) passou a citá-la.
- **Revogação e nova homologação do Rodoanel Norte:** Portaria Senatran nº 982 (10/11/2026) e Portaria nº 993 (16/11/2026). Entrou em [Homologação do Free Flow pela Senatran](docs/homologacao-senatran-free-flow.md), com a seção nova "Homologação pode ser revogada?" e uma pergunta frequente, e em [Free Flow no Rodoanel Norte](concessionarias/free-flow-rodoanel-norte.md).
- **Seis marcos novos** em [`dados/linha-do-tempo-free-flow.csv`](dados/linha-do-tempo-free-flow.csv), que vai de 57 para 63 linhas, e **quatro notas datadas** em [Novidades](docs/novidades.md): 1º de dezembro (Anchieta-Imigrantes), 30 de novembro (Colina), 10 a 16 de novembro (Rodoanel Norte) e 23 de outubro (Elovias).
- **Valor `nao`** nas colunas `descontos_dbt_duf` e `desconto_por_tag`, para quando a própria concessionária declara que não há desconto. Está no [dicionário de dados](dados/README.md).

### Alterado

- **Colina, na SP-326:** a ARTESP autorizou o início em 01/12/2026 pela Deliberação nº 927, com um pórtico por sentido nos km 407+300 e 407+600. Sem fonte posterior ao início que confirme a cobrança, o ponto segue `anunciado` e fora da contagem.
- **A estimativa da Ecovias para 14/12/2026** deixou de ser data futura na linha do tempo e virou o registro do anúncio de 04/11/2026, já superado pelo início real.
- **Números de capa** atualizados no README, em [O que é Free Flow](O-QUE-E-FREE-FLOW.md), [Rodovias com Free Flow](RODOVIAS-COM-FREE-FLOW.md), [Concessionárias com Free Flow](CONCESSIONARIAS-FREE-FLOW.md), [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md), [Free Flow em São Paulo](estados/free-flow-sp.md), [Free Flow da Ecovias](concessionarias/free-flow-ecovias.md), [Free Flow da Motiva](concessionarias/free-flow-motiva-ccr.md), [Free Flow no Rio de Janeiro](estados/free-flow-rj.md), [Quais tags funcionam no Free Flow](docs/tags-aceitas-no-free-flow.md), [História](docs/historia-do-free-flow-no-brasil.md), [Metodologia](docs/metodologia-e-fontes.md) e [Golpe do falso pedágio](docs/golpe-do-falso-pedagio.md). Pelo critério da ANTT, a conversão vai de 94 para 98.
- **EcoRodovias passa de 6 para 10 pórticos**, e a frase sobre concentração passou a dizer que os quatro maiores grupos, e não mais os três, somam mais da metade.
- **Títulos de seção mudaram, e com eles as âncoras:** um em [Free Flow da Ecovias](concessionarias/free-flow-ecovias.md) e quase todos em [Free Flow no Sistema Anchieta-Imigrantes](rodovias/free-flow-anchieta-imigrantes.md). Os índices foram atualizados, e nenhuma outra página apontava para as âncoras antigas.

### Corrigido

- **Contagem de canais oficiais:** o README dizia 30, e Concessionárias e Golpe do falso pedágio diziam 29, enquanto a base tinha 33. Agora todas dizem 34, o número da base com a linha nova.
- **Homologações no README:** a descrição falava em quatorze, e a base já tinha quinze. Agora diz dezesseis.

---

## [0.17.0], 2026-11-17

A BR-040 começou a cobrar e a janela de regularização do CONTRAN terminou. O total nacional vai de 104 para **105 pórticos de cobrança**, em **34 rodovias**, **19 concessionárias** e os mesmos **8 estados**. Minas Gerais vai de 8 para 9 pórticos, e a lista por município, de 65 para 66 cidades.

### Adicionado

- **BR-040, da Elovias:** de `previsto` para `ativo`. O pórtico do km 831, em Simão Pereira (MG), cobra desde 0h de 16/11/2026, no lugar da praça física do km 819,3, desativada no mesmo momento, como exige a Deliberação ANTT nº 310/2026. Entrou com uma linha nova em [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv) e uma em [`dados/tags-aceitas-free-flow.csv`](dados/tags-aceitas-free-flow.csv), e mudou de status em [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](dados/concessionarias-free-flow.csv) e [`dados/linha-do-tempo-free-flow.csv`](dados/linha-do-tempo-free-flow.csv).
- **[Free Flow em Minas Gerais](estados/free-flow-mg.md)** ganhou a seção da BR-040, o canal de pagamento da Elovias e a quarta concessionária nas tabelas. A seção sobre moto virou pergunta e passou a dizer que a regra da BR-040 ainda não foi confirmada.
- **Simão Pereira** na lista de [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md), e a Elovias nas tabelas de [Concessionárias com Free Flow](CONCESSIONARIAS-FREE-FLOW.md), [Rodovias com Free Flow](RODOVIAS-COM-FREE-FLOW.md), [Quais tags funcionam no Free Flow](docs/tags-aceitas-no-free-flow.md) e no README.
- **A estimativa da Ecovias para o Sistema Anchieta-Imigrantes:** início até 14/12/2026, na abertura da Operação Verão, dependente de autorização da ARTESP. Entra na linha do tempo como `anunciado`, e o status segue `adiado`.
- **Três notas datadas** em [Novidades](docs/novidades.md): 17 de novembro (fim da janela, sem prorrogação), 16 de novembro (BR-040) e 4 de novembro (estimativa da Ecovias), mais dois marcos em [História do Free Flow no Brasil](docs/historia-do-free-flow-no-brasil.md).
- **Link para o repositório irmão [Guincho e socorro nas rodovias do Brasil](https://github.com/Sem-Parar/SEM-PARAR-GUINCHO)** no README, com o telefone de socorro de cada concessionária. Já estava no ar desde 09/11/2026 e é registrado nesta versão.

### Alterado

- **Fim do regime de transição da Deliberação CONTRAN nº 277/2026.** A janela de regularização sem penalidades de trânsito terminou em 16/11/2026 e não foi prorrogada. As páginas que falavam dela como aberta passaram a tratá-la como encerrada, dizendo o que ela garantiu a quem quitou no prazo e o que vale desde 17/11/2026: README, [O que é Free Flow](O-QUE-E-FREE-FLOW.md), [Base legal](BASE-LEGAL-DO-FREE-FLOW.md), [Não paguei o Free Flow](docs/nao-paguei-e-agora.md), [Prazo para pagar](docs/prazo-e-encargos.md), [Multa do Free Flow](docs/multa-free-flow.md), [Como pagar](docs/como-pagar.md), [Passei sem tag](docs/passei-sem-tag.md), [Cobrança indevida](docs/cobranca-indevida-como-contestar.md), [Consulta no app CNH do Brasil](docs/consulta-app-cnh-do-brasil.md), [Novidades](docs/novidades.md), [Glossário](docs/glossario.md), [São Paulo](estados/free-flow-sp.md), [Rio Grande do Sul](estados/free-flow-rs.md), [Via Dutra](rodovias/free-flow-dutra.md), [Rio-Santos](rodovias/free-flow-rio-santos.md), [Mogi-Bertioga](rodovias/free-flow-mogi-bertioga.md) e [Tamoios](rodovias/free-flow-tamoios.md).
- **Oito títulos de seção mudaram, e com eles as âncoras:** em Base legal, Não paguei (dois), Multa, Prazo para pagar, Minas Gerais (dois) e Concessionárias. Os índices das páginas foram atualizados junto, e nenhuma outra página apontava para as âncoras antigas.
- **A nova contagem do art. 7º da Resolução CONTRAN nº 1.013/2024**, dada pela mesma Deliberação, **continua em vigor**. Isso agora está dito de forma explícita nas páginas de prazo, base legal, multa e glossário, para que o fim da janela não seja lido como fim da regra.
- **A linha da Deliberação nº 277/2026** em [`dados/base-legal-free-flow.csv`](dados/base-legal-free-flow.csv): vigência, descrição e relevância para o motorista refletem o fim da janela.
- **As bases:** `porticos-free-flow` vai a 84 linhas, `tags-aceitas-free-flow` a 19 e `linha-do-tempo-free-flow` a 57; `canais-oficiais-pagamento` teve a linha da Elovias atualizada.

### Corrigido

- **[Free Flow em Minas Gerais](estados/free-flow-mg.md) dizia que Minas era o quarto estado em pórticos**, atrás de São Paulo, Paraná e Goiás. Desde outubro Mato Grosso também tem 14, e Minas é o quinto.
- **A conversão pelo critério da ANTT** em [Metodologia e fontes](docs/metodologia-e-fontes.md) foi refeita: o total cairia de 105 para 94.

### Notas de dado

- **Sentido `n/d` na BR-040.** A fonte não informa se o pórtico do km 831 cobra nos dois sentidos. Ele conta como um ponto de cobrança.
- **Regra da moto `n/d` na BR-040.** Nenhuma fonte oficial publicada até 17/11/2026 informa se a motocicleta paga no pórtico da Elovias.
- **Homologação Senatran da Elovias não localizada.** A base de homologações segue com 15 portarias.
- **A estimativa da Ecovias não muda o status.** O Sistema Anchieta-Imigrantes continua `adiado` até a cobrança começar.

---

## [0.16.1], 2026-11-09

Manutenção: a BR-040 ganhou data e o repositório passou a apontar para a base irmã das praças com cabine.

### Alterado

- **BR-040, da Elovias:** de `adiado` para `previsto`. A ANTT autorizou o pórtico do km 831, em Simão Pereira, pela Deliberação nº 310, de 04/11/2026, e a concessionária confirmou o início para 16/11/2026, com a desativação da praça física do km 819,3 no mesmo momento. O total de pórticos em operação não muda até a cobrança começar.
- **As bases:** `linha-do-tempo-free-flow` ganhou 2 marcos e foi a 56, sendo 1 `confirmado` e 1 `anunciado`; `rodovias-free-flow`, `concessionarias-free-flow` e `canais-oficiais-pagamento` tiveram a linha da Elovias atualizada, sem mudança de contagem.
- **Uma nota datada** em [Novidades](docs/novidades.md), a de 5 de novembro de 2026, e as tabelas de próximas datas em Novidades, em [História do Free Flow no Brasil](docs/historia-do-free-flow-no-brasil.md) e em [Rodovias com Free Flow no Brasil](RODOVIAS-COM-FREE-FLOW.md).

### Adicionado

- **Link para [Praças de pedágio do Brasil](https://github.com/Sem-Parar/SEM-PARAR-PEDAGIOS)** no README, o repositório aberto do Sem Parar com as praças físicas, que ficam fora desta base.

### Corrigido

- **O formato de atribuição do [LICENSE](LICENSE)** ainda trazia o endereço antigo do repositório. Agora aponta para github.com/Sem-Parar/SEM-PARAR-FREE-FLOW.

---

## [0.16.0], 2026-11-09

Três concessões novas no mapa, dois status vencidos e a correção de um repositório que vinha se contradizendo. O total nacional vai de 90 para **104 pórticos de cobrança**, em **33 rodovias**, **18 concessionárias** e os mesmos **8 estados**. Mato Grosso vai de 2 para 14 pórticos e empata com Paraná e Goiás, atrás de São Paulo, que vai a 38.

### Adicionado

- **MT-130, da Rota dos Grãos**, cobrando desde 10/10/2026 em seis pórticos, do km 133,6 ao km 247,7, no lugar das duas praças físicas entre Primavera do Leste e Paranatinga. Saiu de `previsto` para `ativo` em [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv) e [`dados/concessionarias-free-flow.csv`](dados/concessionarias-free-flow.csv), e ganhou seis linhas em [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv).
- **MT-020 e MT-326, da CS Rodovias Rota da Integração**, cobrando desde 14/10/2026 em seis pórticos, cinco na MT-020 e um na MT-326, entre Paranatinga, Campinápolis, Água Boa e Canarana. Concessionária nova em todas as bases.
- **Pirangi (SP-351) e Monte Alto (SP-323)**, da Ecovias Noroeste Paulista, cobrando desde 01/11/2026 no lugar de praças físicas. A concessionária vai a seis pórticos.
- **Colina (SP-326)**, anunciado para 01/12/2026, entra na linha do tempo como `anunciado` e não entra no total.
- **A Portaria Senatran nº 738/2026**, que homologou o sistema da Rota dos Grãos, publicada em 18/09/2026. A base de homologações vai a 15.
- **Os canais de pagamento** da Rota dos Grãos e da Rota da Integração em [`dados/canais-oficiais-pagamento.csv`](dados/canais-oficiais-pagamento.csv), e as duas concessionárias em [`dados/tags-aceitas-free-flow.csv`](dados/tags-aceitas-free-flow.csv).
- **Seis notas datadas** em [Novidades](docs/novidades.md), de 8 de outubro a 4 de novembro de 2026, e os marcos correspondentes em [História do Free Flow no Brasil](docs/historia-do-free-flow-no-brasil.md).
- **Uma seção nova em [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md)**, "Pórticos sem município divulgado", para os 12 pórticos de Mato Grosso cujas concessionárias publicam o quilômetro e não o município.

### Alterado

- **BR-040, da Elovias:** de `previsto` para `adiado`. O início, anunciado para 04/11/2026, foi adiado no mesmo dia, sem nova data.
- **Imigrantes sentido capital:** o pórtico foi instalado em 29/10/2026 no **km 37,3**, e não "depois do km 38", como o repositório registrava desde julho. Corrigido na base de pórticos, na de rodovias, na de concessionárias e nas páginas do Sistema Anchieta-Imigrantes, da Ecovias, de São Paulo e do mapa nacional. Segue sem cobrança e sem data.
- **BR-262/MS, Rota da Celulose:** a concessionária passou a ser identificada como Caminhos da Celulose, e a data de início deixou de constar como novembro de 2026. Fica registrada a divergência entre o anúncio da imprensa local e a regra do contrato, que só permite pedir o início da cobrança depois do 12º mês.
- **As duas consultas públicas da ANTT** sobre meios de pagamento passaram de `anunciado` para `confirmado`, com o registro da sessão de 08/10/2026 da Audiência Pública nº 14/2026.
- **[Free Flow em Mato Grosso](estados/free-flow-mt.md)** foi reescrita para as três concessões, com a comparação lado a lado e a regra de moto, que agora muda dentro do estado.
- **[Tag em moto, carro alugado e segundo veículo](docs/tag-em-moto-e-outros-veiculos.md):** a página dizia que em Mato Grosso a moto não paga em nenhum trecho. Deixou de ser verdade: nas duas concessões estaduais a moto paga.

### Corrigido

- **Sete páginas ainda citavam o total de agosto**, 85 pórticos em 26 rodovias e 7 estados, enquanto o README já dizia 90: [O que é Free Flow](O-QUE-E-FREE-FLOW.md), [Rodovias com Free Flow](RODOVIAS-COM-FREE-FLOW.md) numa pergunta frequente, [História](docs/historia-do-free-flow-no-brasil.md), [Metodologia e fontes](docs/metodologia-e-fontes.md), [Motiva](concessionarias/free-flow-motiva-ccr.md), [Rio de Janeiro](estados/free-flow-rj.md) e [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md). Todas foram atualizadas, e as que não são o mapa passaram a apontar para o README como fonte do número vigente.
- **A conversão pelo critério da ANTT** em [Metodologia e fontes](docs/metodologia-e-fontes.md) foi refeita: o total cairia de 104 para 93, e São Paulo, de 38 para 27.
- **As contagens de linhas** do README e do [dicionário de dados](dados/README.md), que estavam defasadas desde a versão 0.14.0.
- **A lista de canais** em [Sites e apps oficiais](docs/sites-e-apps-oficiais.md) não trazia o canal da Elovias, que estava na base desde a 0.15.1.

### Notas de dado

- **Município `n/d` em Mato Grosso.** Rota dos Grãos e Rota da Integração publicam o quilômetro de cada pórtico, mas não o município. Preferimos registrar a lacuna a atribuir cidade por dedução, e a página por município traz as cidades de cada trecho num bloco próprio.
- **Sentido `n/d` em Pirangi e Monte Alto.** A fonte não informa se os pórticos cobram nos dois sentidos. Cada um conta como um ponto de cobrança.
- **O número do acórdão do TCU** sobre a BR-060/364, pendente desde a 0.15.1, segue sem confirmação em fonte primária.
- **A regra de transição da Deliberação CONTRAN nº 277/2026 não foi tocada nesta versão.** Ela vale até 16/11/2026, e a atualização das páginas que falam dela sai depois do fim do prazo.

---

## [0.15.1], 2026-09-30

Uma correção de cadeia normativa, um canal de pagamento que saiu no dia seguinte ao pacote anterior e dois fatos regulatórios da semana. Nada aqui muda o mapa ativo: seguem 90 pórticos de cobrança, 28 rodovias, 16 concessionárias, 63 municípios e 8 estados.

### Corrigido

- **Faltava a Resolução CONTRAN nº 1.028/2026 na base legal.** Ela foi assinada em 17 de agosto de 2026, publicada no Diário Oficial da União em 25 de agosto de 2026, e é o ato que **aprova a Deliberação nº 277/2026**. O repositório vinha atribuindo a nova redação do art. 7º da Resolução nº 1.013/2024 apenas à Deliberação, o que estava certo na regra e incompleto na cadeia. A atribuição foi corrigida nos cinco lugares em que aparece: [Base legal do Free Flow](BASE-LEGAL-DO-FREE-FLOW.md), o README em dois pontos, [O que é Free Flow](O-QUE-E-FREE-FLOW.md) e [Como pagar o pedágio Free Flow](docs/como-pagar.md). A regra de contagem do prazo **não mudou**.
- **A nota de dado da versão 0.15.0 dizia que a Elovias ainda não havia divulgado canais de pagamento**, e isso deixou de ser verdade. A página de [Free Flow em Minas Gerais](estados/free-flow-mg.md) e a nota de 9 de setembro em [Novidades](docs/novidades.md) foram atualizadas, com remissão à nota nova.

### Adicionado

- **O canal oficial de pagamento da Elovias**, `pedagioeletronico.elovias.com.br`, publicado antes do início da cobrança, com consulta por placa, conta única, Pix, cartão e aplicativo próprio. Entrou em [`dados/canais-oficiais-pagamento.csv`](dados/canais-oficiais-pagamento.csv) e preencheu `plataforma_pagamento` e `canais` na linha da Elovias em [`dados/concessionarias-free-flow.csv`](dados/concessionarias-free-flow.csv), que estavam em `n/d`.
- **A decisão do TCU de 25 de setembro de 2026** que manteve a cobrança em livre passagem na BR-060/364 e arquivou a representação contra a Deliberação ANTT nº 248/2026. Decisão unânime do plenário, relator o ministro Benjamin Zymler. Entrou na linha do tempo, na tabela de 2026 de [História do Free Flow no Brasil](docs/historia-do-free-flow-no-brasil.md) e em Novidades.
- **O projeto de lei apresentado na Alesp em 21 de setembro de 2026**, que obrigaria as concessionárias paulistas a avisar o proprietário por meio eletrônico depois de cada passagem por pórtico. Entrou como `anunciado`, com o registro explícito de que está em tramitação e não é norma vigente.
- **Quatro notas datadas** em [Novidades](docs/novidades.md), de 25 de agosto, 21 de setembro, 25 de setembro e 30 de setembro de 2026, e dois marcos na tabela de 2026 da página de história.

### Alterado

- **As bases:** `base-legal-free-flow` ganhou 1 linha e foi a 13; `canais-oficiais-pagamento` ganhou 1 e foi a 31; `linha-do-tempo-free-flow` ganhou 3 marcos e foi a 49, sendo 2 `confirmado` e 1 `anunciado`; `concessionarias-free-flow` teve a linha da Elovias atualizada, sem mudança de contagem. As demais quatro bases não mudaram. As contagens do README e do dicionário de dados foram refeitas.
- **A contagem de normas na página de base legal passou de onze para doze.**

### Notas de dado

- **Nenhum pórtico entrou ou saiu**, e nenhum contador nacional mudou. O pórtico da BR-040 segue fora de `porticos-free-flow`, em obra, pela mesma regra declarada na versão 0.15.0.
- **Canal de pagamento publicado não é cobrança iniciada.** A operação da BR-040 segue anunciada para 4 de novembro de 2026, e o registro do canal traz essa ressalva na coluna `observacao`.
- **A decisão do TCU entrou por fonte de imprensa regional**, porque a decisão foi localizada pela publicação no Diário Oficial da União de 25 de setembro de 2026 e o número do acórdão não foi confirmado em fonte primária até o fechamento deste pacote. A exceção está registrada aqui e o número deve ser fixado no próximo pacote.

---

## [0.15.0], 2026-09-22

Três trechos entram na lista do que ainda vai chegar. Nenhum deles cobra hoje, e por isso o mapa ativo não muda: seguem 90 pórticos de cobrança, 28 rodovias, 16 concessionárias, 63 municípios e 8 estados.

### Adicionado

- **O pórtico da Elovias na BR-040**, no km 831, em Simão Pereira (MG), com operação anunciada para 4 de novembro de 2026. Entrou em [Free Flow em Minas Gerais](estados/free-flow-mg.md), com a história de por que o ponto saiu do km 3, no Rio de Janeiro; em "Quem ainda vai entrar", em [Concessionárias com Free Flow no Brasil](CONCESSIONARIAS-FREE-FLOW.md); e na tabela "Onde o Free Flow ainda vai chegar" do README.
- **A Rota 2 de Julho, na Bahia, e a Rota Agro Central, entre Mato Grosso e Rondônia**, com editais aprovados pela ANTT em 3 de setembro de 2026 e leilões em 17 e 18 de dezembro. A Rota 2 de Julho é a primeira concessão rodoviária federal concebida para operar integralmente em Free Flow. Entraram na tabela do README e, a Rota Agro Central, também em [Free Flow em Mato Grosso](estados/free-flow-mt.md).
- **Duas notas datadas** em [Novidades](docs/novidades.md), de 3 e de 9 de setembro, e três datas novas em "Próximas datas a observar".
- **Quatro marcos** em [História do Free Flow no Brasil](docs/historia-do-free-flow-no-brasil.md): um confirmado, na tabela de 2026, e três anunciados, no calendário.

### Alterado

- **As bases:** `rodovias-free-flow` ganhou 3 linhas e foi a 49; `concessionarias-free-flow` ganhou 1 e foi a 25; `linha-do-tempo-free-flow` ganhou 4 marcos e foi a 46, sendo 1 `confirmado` e 3 `anunciado`. As contagens do README e do dicionário de dados foram refeitas.
- **Mato Grosso passou de três para quatro trechos previstos.**

### Notas de dado

- **O pórtico da BR-040 não entrou em `porticos-free-flow`.** A base registra estrutura instalada, e esta ainda está em obra. Entra quando for instalada, com o status correspondente, e vira `ativo` só quando a cobrança começar.
- **A Elovias ainda não divulgou canais de pagamento**, e por isso `canais-oficiais-pagamento` não mudou. O campo `plataforma_pagamento` ficou `n/d`.
- **O número de pórticos das duas concessões a licitar ficou em zero**, porque nenhuma fonte oficial consultada publica a quantidade. O zero significa "sem pórtico hoje", não "sem pórtico previsto".
- **Nenhum valor de tarifa foi gravado**, apesar de as fontes das duas concessões trazerem a tarifa-teto por quilômetro.

---

## [0.14.0], 2026-09-10

Mato Grosso entra no mapa e a ANTT abre duas frentes sobre meios de pagamento. Duas mudanças independentes, decididas na mesma reunião da Diretoria Colegiada, em 27 de agosto de 2026, e que juntas mexem em nove arquivos de conteúdo e sete bases.

### Adicionado

- **[`estados/free-flow-mt.md`](estados/free-flow-mt.md)**: a página do oitavo estado com Free Flow ativo. Os 2 pórticos da BR-364, em Alto Garças e Pedra Preta, a explicação de por que eles pertencem a uma concessão que atravessa a divisa e cobra também em Goiás, a quilometragem que recomeça na divisa, a isenção de moto em toda a extensão e os três trechos mato-grossenses que ainda não cobram.
- **Seção "Duas concessionárias na mesma rodovia"** em [Free Flow em Goiás](estados/free-flow-go.md): a tabela de qual operador cobra em qual trecho da BR-060 e da BR-364, e o caminho neutro para quem não sabe por qual pórtico passou.
- **Seção "O que está em revisão agora"** em [Base legal do Free Flow](BASE-LEGAL-DO-FREE-FLOW.md): as duas frentes regulatórias abertas em 27 de agosto de 2026, com objeto, prazo e a diferença entre reavaliar uma norma vigente e desenhar um experimento.
- **Seção "Mato Grosso"** em [Rodovias com Free Flow no Brasil](RODOVIAS-COM-FREE-FLOW.md), com os dois pórticos do estado.
- **Três notas datadas** em [Novidades](docs/novidades.md): o início da cobrança em 7 de setembro, a abertura da Audiência Pública nº 14/2026 e a abertura da Tomada de Subsídios nº 4/2026.

### Alterado

- **O mapa nacional passou de 85 para 90 pórticos**, de 26 para 28 rodovias ativas, de 15 para 16 concessionárias, de 58 para 63 municípios e de 7 para 8 estados. Os badges, o parágrafo de abertura do README, o painel de números e todas as contagens derivadas foram refeitos a partir das bases.
- **A Motiva deixou de operar "mais de um terço" dos pórticos do país** e passou a operar "quase um terço", porque o denominador subiu. A frase aparecia no README e em [Concessionárias com Free Flow no Brasil](CONCESSIONARIAS-FREE-FLOW.md), e as duas foram corrigidas.
- **Goiás passou de 11 para 14 pórticos e de uma para duas concessionárias.** A página do estado foi reescrita em quatro seções para refletir isso, e a seção "Uma segunda concessão a caminho" saiu, porque a segunda concessão chegou.
- **A nota de 24 de agosto sobre a etapa regulatória** deixou de dizer "proposta pautada, e não audiência pública aberta" e passou a registrar o que foi decidido, com ponteiro para a nota do dia 27.
- **A Resolução ANTT nº 4.281/2014** aparece agora como `vigente, em revisão pela ANTT` na base legal, com a Tomada de Subsídios nº 4/2026 nomeada. Ela continua valendo integralmente.
- **A tabela de isenção de motocicleta** ganhou a linha da Way-364, e a leitura passou de "em Minas Gerais e em Rondônia a moto não paga em nenhum trecho" para incluir também Goiás e Mato Grosso.
- **A Rota Agro MT-GO saiu da lista "Quem ainda vai entrar"** em Concessionárias e da coluna `n/d` em [Homologação do Free Flow pela Senatran](docs/homologacao-senatran-free-flow.md), onde passou a ilustrar a sequência normal: homologação, autorização de cobrança, início.
- **As bases:** `porticos-free-flow` ganhou 5 linhas e foi a 69; `linha-do-tempo-free-flow` ganhou 6 marcos e foi a 42, com o marco de 24 de agosto reclassificado de `anunciado` para `confirmado`; `canais-oficiais-pagamento` foi a 30; `tags-aceitas-free-flow` foi a 16; `rodovias-free-flow`, `concessionarias-free-flow`, `homologacao-senatran-free-flow` e `base-legal-free-flow` tiveram linhas atualizadas sem mudança de contagem.

### Divergências novas, declaradas

- **O município do pórtico P2, no km 258,66 da BR-364.** A Deliberação ANTT nº 248/2026 nomeia a praça como Jataí; a concessionária e a imprensa local situam o ponto em Mineiros. O registro fica sob os dois nomes, `Jataí / Mineiros`, para que quem procura qualquer uma das duas cidades encontre a cobrança que existe. É a primeira vez que a base usa a barra por divergência, e não por divisa, e a distinção está explicada em [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md).
- **O cadastro de pórticos da ANTT ainda não lista esta concessão.** Na verificação de 10 de setembro de 2026, a fonte primária do repositório para as federais estava atrás do fato. As cinco linhas entraram pela Deliberação ANTT nº 248/2026, o ato que autorizou a cobrança, e a exceção está registrada em [Metodologia e fontes](docs/metodologia-e-fontes.md).

### Notas de dado

- **A previsão de estreia de Mato Grosso estava certa no estado e errada na porta.** Desde a versão 0.12.0 a base apontava a MT-130, em 10 de outubro, como a entrada mato-grossense. Quem chegou primeiro foi a Way-364, em 7 de setembro, por uma concessão que a base classificava como `previsto` desde a onda 2 de concessionárias. O acerto veio da coluna `status`, que separou o anunciado do confirmado e permitiu a correção sem reescrever o histórico.
- **Homologação continua não sendo início de cobrança, e o intervalo agora tem número.** A Rota Agro MT-GO foi homologada pela Senatran em 10 de agosto e começou a cobrar em 7 de setembro: vinte e oito dias, com a autorização da ANTT no meio, em 27 de agosto.
- **Anúncio de início continua sendo promessa.** A cobrança da Way-364 só entrou como fato depois da Deliberação nº 248/2026 e da confirmação da própria concessionária de que a operação começou. A marcha branca de dez dias, iniciada em 28 de agosto, não gerou tarifa devida e está registrada na observação das cinco linhas.
- **Nenhum valor de tarifa foi gravado**, aqui ou nas bases, apesar de as fontes trazerem a tabela completa. Vale a regra de sempre: fica o link da tabela oficial da concessionária, que se atualiza na origem. O desconto por tag e o desconto por frequência são nomeados e não percentualizados.

---

## [0.13.1], 2026-08-27

Correção de registro. As duas alterações do pós-transferência subiram dentro do release `v0.13.0` sem entrada própria aqui, e esta nota fecha a lacuna.

### Corrigido

- **Cinco links apontavam para a organização anterior**, entre eles os quatro blocos "Como citar". A transferência do repositório preserva o redirecionamento da URL antiga, mas não corrige o texto, e é o texto que uma IA copia quando cita a fonte.
- **Sete links de release do changelog apontavam para tags que nunca existiram**, e davam 404 desde o primeiro dia. Os links saíram.

## [0.13.0], 2026-08-26

Camada geográfica fina. O repositório passa a responder **"tem Free Flow na minha cidade?"**, que nenhuma página anterior respondia, e ganha as duas páginas de rodovia que não estavam cobertas pela camada de concessionárias. Junto vêm três correções de consistência interna.

### Adicionado

- **[`FREE-FLOW-POR-MUNICIPIO.md`](FREE-FLOW-POR-MUNICIPIO.md)**: o índice nacional por cidade, com os **58 municípios** que têm pórtico de cobrança em operação, gerado direto da base de pórticos. Traz rodovia, quilômetro, quantidade e quem cobra em cada um, mais a explicação dos registros de divisa, a lista de estruturas instaladas que não cobram e a instrução de busca por Ctrl+F. Uma peça cobre a cauda inteira de "free flow em [cidade]", em vez de 58 páginas finas.
- **[`municipios/free-flow-guarulhos.md`](municipios/free-flow-guarulhos.md)**: as duas cobranças da cidade, da RioSP na Via Dutra e da Via SP Serra no Rodoanel Norte, com as três perguntas que identificam qual foi a sua, e a regra da moto que muda entre elas.
- **[`municipios/free-flow-aruja.md`](municipios/free-flow-aruja.md)**: o município mais complexo do país no assunto, onde convivem o pórtico da Dutra, a praça física que continua em operação e o pórtico da SP-088, com regras opostas para motocicleta.
- **[`rodovias/free-flow-br-376.md`](rodovias/free-flow-br-376.md)**: a **única rodovia do país com duas concessionárias cobrando Free Flow**, EPR Paraná e PRVias, com canal de pagamento próprio para cada uma, a janela de duas horas que só vale num dos trechos e a divergência de quilometragem de Mauá da Serra.
- **[`rodovias/free-flow-raposo-tavares.md`](rodovias/free-flow-raposo-tavares.md)**: os 3 pórticos da SP-270, o mapa das estruturas da 2ª etapa da Rota Sorocabana que estão instaladas e não cobram, e o registro de que a concessionária foi uma das duas primeiras homologadas do país.

### Corrigido

- **A base de pórticos e a página de história discordavam sobre o km 29 da Rodovia dos Imigrantes.** A página registrava, desde a versão 0.11.0, que a estrutura permanece no local e passa a cumprir função de monitoramento de tráfego. A base ainda a classificava como estrutura de cobrança aguardando início. **Corrigida a base**, que agora traz `tipo = monitoramento` com a observação completa.
- **A base de homologações afirmava que a Motiva Sorocabana opera cinco pórticos de monitoramento na SP-270, e a base de pórticos desmentia.** As estruturas sem cobrança da concessionária estão na 2ª etapa da Rota Sorocabana, nas SP-079, SP-139, SP-250 e SP-264, e não na SP-270, onde os três pórticos cobram normalmente. **Corrigida a observação**, que agora aponta para a base de detalhe em vez de repetir a informação.
- **A lista de estruturas sem cobrança do índice municipal estava incompleta** na primeira redação, omitindo Ibiúna, Pilar do Sul e Capão Bonito e não citando as rodovias. Realinhada com a base.

### Alterado

- **README**: as cinco páginas novas entram na seção Conteúdos, o índice ganha o ponteiro para a lista por município e a seção da tabela nacional passa a oferecer a busca por cidade.
- **[`RODOVIAS-COM-FREE-FLOW.md`](RODOVIAS-COM-FREE-FLOW.md)**: São Paulo passa a apontar para as páginas de Raposo Tavares, Guarulhos e Arujá, e o índice ganha o ponteiro para a busca por município.

### Decisão editorial declarada

- **Pasta `municipios/` criada, com apenas dois municípios.** A cauda municipal tem 58 cidades, e 58 páginas seriam 56 páginas finas repetindo o que as páginas de estado, de rodovia e de concessionária já dizem. O critério adotado: **página própria só onde duas concessionárias cobram no mesmo município, com regras diferentes**. Isso acontece em Guarulhos e em Arujá, e em nenhum outro lugar do país. O resto da cauda é coberto pelo índice.
- **Só duas rodovias novas ganharam página, e pelo mesmo critério.** A BR-376 porque é a única com dois operadores, então nenhuma página de concessionária cobre o trecho inteiro. A SP-270 porque tem nome próprio de busca e concentra a dúvida sobre as estruturas vizinhas que não cobram. As demais rodovias já são cobertas pela página do estado e pela da concessionária, e uma terceira página competiria com as duas.

### Notas de dado

- **Nenhum número do inventário mudou.** Seguem 85 pórticos de cobrança, 26 rodovias, 15 concessionárias e 7 estados.
- **58 municípios para 56 registros:** cinco pórticos ficam na divisa entre duas cidades e aparecem registrados sob os dois nomes. O índice explica isso na leitura da tabela.
- **A Via Dutra segue como o único registro ativo que agrega mais de um ponto por linha.** Os 21 pontos de cobrança se distribuem entre São Paulo, Guarulhos e Arujá, e a fonte oficial não publica quantos ficam em cada município. Registrado como o dado existe, sem inventar a divisão.

---

## [0.12.0], 2026-08-26

Concessionárias, onda 2. A camada aberta no PAC-08 fica completa: **todas as concessionárias com Free Flow ativo no Brasil passam a ter página própria**. Junto vem uma correção de dado que a revalidação encontrou, sobre isenção de motocicleta em Goiás.

### Adicionado

- **[`concessionarias/free-flow-rota-verde.md`](concessionarias/free-flow-rota-verde.md)**: os 11 pórticos em 7 pontos de cobrança, a explicação dos pares por sentido na BR-060, a isenção automática de moto e o fato de a concessionária não comercializar tags apesar de operar o desconto por frequência mais generoso do país.
- **[`concessionarias/free-flow-novo-litoral.md`](concessionarias/free-flow-novo-litoral.md)**: os 5 pontos de cobrança em três rodovias, os dois pórticos de Itariri que só monitoram, a isenção total de motocicleta, a explicação de por que o endereço de pagamento tem outro nome e a armadilha das duas Rio-Santos.
- **[`concessionarias/free-flow-nova-381.md`](concessionarias/free-flow-nova-381.md)**: os 5 pórticos do Vale do Aço, a concessão federal que nunca teve cabine e a NFS-e Via, que substituiu o Documento Fiscal Equivalente em 1º de janeiro de 2026.
- **[`concessionarias/free-flow-nova-364.md`](concessionarias/free-flow-nova-364.md)**: os 7 pórticos da maior extensão contínua do país, a linha do tempo da cobrança que parou e voltou, a distinção entre passe livre automático da moto e isenção com cadastro prévio, e por que a tarifa muda tanto de um ponto para outro.
- **[`concessionarias/free-flow-way-262.md`](concessionarias/free-flow-way-262.md)**: os 2 pórticos da BR-262, a concessão em que pórtico e cabine convivem, os quatro postos com pagamento presencial e a modalidade pré-paga do aplicativo.
- **[`concessionarias/free-flow-rodoanel-norte.md`](concessionarias/free-flow-rodoanel-norte.md)**: os 2 pórticos da Via SP Serra, por que só o Trecho Norte do Rodoanel cobra, por que aqui a motocicleta paga e a diferença entre WhatsApp oficial de atendimento e cobrança chegando por WhatsApp.
- **Seção de concessionária na página da Tamoios**, com quem opera, a plataforma própria, a homologação e o registro de que as praças de Jambeiro e Paraibuna seguem convencionais.
- **Seção sobre motocicleta na página de Goiás**, que não existia.

### Corrigido

- **A isenção de motocicleta em Goiás não estava registrada em lugar nenhum.** A Rota Verde declara que motocicletas, motonetas e triciclos são isentos nas duas rodovias, com reconhecimento automático e sem cadastro. A página do estado não tratava do assunto e a tabela nacional listava Goiás como "consulte". Corrigido na página do estado, na tabela nacional e na base de concessionárias.
- **A tabela nacional de isenção de motocicleta estava incompleta desde a versão 0.10.0.** Ela trazia seis trechos e mandava consultar os demais, mesmo depois de a camada geográfica ter estabelecido as regras de Minas Gerais e de Rondônia. Passa a cobrir também BR-060 e BR-452 (GO), BR-381, BR-262 e MG-459 (MG) e BR-364 (RO). Permanecem como "consulte" apenas os trechos do Paraná e as estaduais paulistas de Sorocabana e Noroeste.

### Alterado

- **[`CONCESSIONARIAS-FREE-FLOW.md`](CONCESSIONARIAS-FREE-FLOW.md)**: a seção de páginas por concessionária passa de quatro para onze entradas, cobrindo todas as operadoras com Free Flow ativo.
- **README**: as seis páginas novas entram na seção Conteúdos.
- **[`dados/concessionarias-free-flow.csv`](dados/concessionarias-free-flow.csv)**: a linha da Rota Verde registra a isenção de motocicleta.

### Decisão editorial declarada

- **A Concessionária Tamoios não ganhou página própria em `concessionarias/`, e isso foi deliberado.** Ela opera um único pórtico, numa única rodovia, e a concessionária tem o mesmo nome da rodovia. Uma página nova competiria com [`rodovias/free-flow-tamoios.md`](rodovias/free-flow-tamoios.md) pelas mesmas buscas, sem responder nada que a existente não responda. Em vez disso, a página de rodovia recebeu a camada de concessionária que faltava, e é ela que o índice de concessionárias linka. **São 6 páginas novas, e não 7.**

### Notas de dado

- **Nenhum número do inventário mudou.** Seguem 85 pórticos de cobrança, 26 rodovias, 15 concessionárias e 7 estados.
- **A raiz do portal de pagamento da Way-262 não respondeu a acesso automatizado** na revalidação de 26/08/2026, embora a concessionária publique o endereço nos próprios canais e o caminho interno esteja ativo. O endereço foi mantido como a concessionária o divulga, e o comportamento fica registrado para conferência manual no próximo pacote.
- **A NFS-e Via substituiu o Documento Fiscal Equivalente em 1º de janeiro de 2026**, por força da Lei Complementar nº 214/2025. Vale para o setor todo, e aparece nos portais da Nova 381 e da Nova 364. Interessa a quem faz gestão de frota e precisa do comprovante fiscal da passagem.
- **Quatro das seis concessionárias desta onda operam concessões 100% eletrônicas**, sem nenhuma cabine: Novo Litoral, Nova 381, Nova 364 e, no caso da Rota Verde, todo o trecho concedido. A Way-262 é o contraponto, com dois pórticos e praças convencionais no restante.

---

## [0.11.1], 2026-08-26

Correção de documentação, sem mudança de dado.

### Alterado

- **Documentada a diferença de nomes de coluna da base de canais oficiais.** Ela usa `verificacao` e `verificado_em` onde as outras sete usam `fonte` e `atualizado_em`, e agora o dicionário de dados e a página de metodologia explicam por quê: nas demais bases `fonte` diz de onde o dado veio, e nessa o dado é o próprio endereço, então o que precisa constar é se o canal foi aberto e conferido, e com que profundidade. **Os nomes foram mantidos**, porque renomear por simetria custaria o significado e quebraria quem já consome a base.

---

## [0.11.0], 2026-08-26

Autoridade. O repositório passa a explicar **como ele próprio é feito**: de onde vem cada dado, o que conta como um pórtico e o que acontece quando duas fontes oficiais discordam. Junto entram a cronologia completa do Free Flow no Brasil, com a oitava base aberta, e um glossário 50% maior.

### Adicionado

- **[`docs/metodologia-e-fontes.md`](docs/metodologia-e-fontes.md)**: a hierarquia das seis camadas de fonte, o critério de contagem de pórticos em tabela, a tabela das cinco divergências vivas, a convenção completa dos arquivos CSV, a régua de atualização e o que esta base declaradamente não faz. É a peça que torna o número de capa auditável.
- **[`docs/historia-do-free-flow-no-brasil.md`](docs/historia-do-free-flow-no-brasil.md)**: a cronologia do pedágio eletrônico brasileiro ano a ano, de 2014 a 2026, com os cinco marcos que mais importam, o que ainda está marcado no calendário e a separação entre operação assistida e início de cobrança.
- **[`dados/linha-do-tempo-free-flow.csv`](dados/linha-do-tempo-free-flow.csv)**, a **oitava base aberta**: 36 marcos datados, com coluna `tipo` para separar norma de operação, de suspensão, de adiamento e de marco institucional, e coluna `status` para separar fato consumado de data apenas anunciada.
- **21 verbetes novos no glossário**, cobrindo os termos que entraram com as camadas de tag, concessionárias, base legal e cauda geográfica: AMAP, ASA, art. 209-A, CETRAN, contestação, Credencia, DAER, DER, homologação, JARI, MDF-e, operação assistida, órgão autuador, plataforma de pagamento, ponto de cobrança, Portaria Senatran nº 442/2025, restituição em dobro, sandbox regulatório, tarifa dinâmica, tarifa fixa por pórtico e VPO. Duas letras novas no índice, H e J.
- **Duas homologações da Senatran** em `dados/homologacao-senatran-free-flow.csv` e na página correspondente: **Way-262**, portaria 621, e **Nova 364**, portaria 622, ambas publicadas em 05/08/2026. A base passa de 12 para 14 linhas.

### Corrigido

- **O glossário anunciava 41 termos e tinha 40.** A contagem foi conferida verbete a verbete e a página passa a declarar o número real, agora 61.
- **A lista de concessionárias ativas sem portaria de homologação localizada estava desatualizada.** Ela citava cinco, entre elas a Way-262 e a Nova 364, que a varredura mensal encontrou. Caiu para três: Caminhos da Serra Gaúcha, Rota Verde Goiás e EPR Paraná.
- **A regra de divergência do dicionário de dados dizia sempre adotar o valor da ANTT**, o que não descrevia a prática real depois da Via Dutra. Passa a dizer que se adota a fonte de maior hierarquia, com a exceção da unidade de contagem da Dutra declarada logo abaixo.

### Alterado

- **README**: as duas páginas novas entram na seção Conteúdos, o badge de bases abertas vai a 8, a nova base entra na tabela de dados abertos e a seção Metodologia e limites passa a resumir e apontar para a página completa, incluindo o critério de contagem e a exceção da Dutra.
- **Dicionário de dados**: seção nova para a base de linha do tempo, contagens atualizadas e o aviso de que essa base conta eventos, não pórticos, e por isso não se soma às demais.
- **[`docs/novidades.md`](docs/novidades.md)**: a nota das homologações passa de doze para quatorze portarias e ganha registro datado da revisão; nota nova sobre a etapa regulatória anunciada pela ANTT; a data de 27 de agosto entra na tabela de próximas datas.
- **[`docs/homologacao-senatran-free-flow.md`](docs/homologacao-senatran-free-flow.md)**: duas linhas novas na tabela e a seção de limites reescrita, registrando o que a revisão encontrou.

### Decisão do cliente, registrada

- **A contagem da Via Dutra fica em 21 pontos de cobrança.** A divergência aberta na versão 0.10.0 foi decidida em 26 de agosto de 2026: o repositório mantém os **21 pontos de cobrança** comunicados pela concessionária, e não os **10 pórticos** agregados do cadastro da ANTT, porque 21 é a unidade que corresponde ao que o motorista encontra no trecho e a própria ANTT reconhece a agregação na nota do cadastro. **O total nacional permanece em 85 e São Paulo em 36.** A escolha deixa de ser uma pendência e passa a ser critério declarado, escrito por extenso em [Metodologia e fontes](docs/metodologia-e-fontes.md), no dicionário de dados e na observação da linha.

### Notas de dado

- **A homologação da Senatran é base viva, e a varredura mensal provou o ponto.** Duas portarias publicadas em 5 de agosto não estavam na nossa lista de 26 de agosto. As razões sociais ajudam a explicar: a Way-262 aparece nas portarias como *Concessionária da Rodovia BR 262 MG S.A.*, e é por isso que a coluna que casa razão social com nome comercial existe na base.
- **A ANTT anunciou uma nova etapa regulatória para os meios de pagamento do Free Flow**, e a proposta de abertura de audiência pública foi **pautada para a reunião da Diretoria Colegiada de 27 de agosto de 2026**. Se aprovada, a previsão divulgada é de contribuições entre 8 de setembro e 23 de outubro de 2026. Registrado como `anunciado`, porque proposta pautada não é audiência aberta.
- **Nenhum número do inventário mudou nesta versão.** Seguem 85 pórticos de cobrança, 26 rodovias, 15 concessionárias e 7 estados. O pacote é de autoridade e de método, não de inventário.

---

## [0.10.0], 2026-08-26

Cauda geográfica. Os sete estados com Free Flow ativo passam a ter página própria, e o inventário de pórticos ganha a quilometragem que faltava: **nenhum pórtico ativo aparece mais com `km = n/d`**.

### Adicionado

- **[`estados/free-flow-pr.md`](estados/free-flow-pr.md)**: os 14 pórticos do segundo estado do país, por que rodovia com sigla estadual segue regra federal, os 8 pórticos que são 4 pontos tarifários, a janela de duas horas da PRVias e as duas divergências de cadastro do estado.
- **[`estados/free-flow-go.md`](estados/free-flow-go.md)**: os 11 pórticos em 7 pontos tarifários, os pares por sentido da BR-060, a mecânica do desconto que cresce até a trigésima passagem e o registro de que a concessionária não comercializa tags.
- **[`estados/free-flow-mg.md`](estados/free-flow-mg.md)**: os 8 pórticos em três concessionárias, as duas esferas de regulação convivendo no estado, a concessão que nasceu sem cabine e o fato de que moto não paga em nenhum dos três trechos.
- **[`estados/free-flow-ro.md`](estados/free-flow-ro.md)**: a maior extensão contínua do país, a linha do tempo da liminar que parou a cobrança entre 29 de janeiro e 11 de fevereiro de 2026, e a distinção entre quem é isento e quem precisa de cadastro prévio.
- **[`estados/free-flow-rj.md`](estados/free-flow-rj.md)**: onde o Free Flow do Brasil começou, o sandbox regulatório da ANTT, a tarifa fixa por pórtico em contraste com o modelo proporcional da Via Dutra e a armadilha das duas Rio-Santos.
- **Linhas da Concessionária Rota Agro MT-GO** em `dados/rodovias-free-flow.csv` e `dados/concessionarias-free-flow.csv`, com status `previsto`.

### Corrigido

- **A quilometragem individual dos pórticos da BR-381, da BR-364 e das duas rodovias da Rota Verde**, que a base registrava como `n/d` em registros agregados. O cadastro de pórticos das concessões federais da ANTT publica cada posição, e os quatro registros agregados foram desmembrados em uma linha por pórtico. A base de pórticos passa de 49 para 64 linhas, e o total nacional segue em 85.
- **A quilometragem dos dois pórticos da Way-262 na BR-262**, que estava como `n/d`: Nova Serrana no km 452,95 e Ibiá no km 665,1.
- **A quilometragem dos três pórticos da Rio-Santos**, refinada com a casa decimal do cadastro da ANTT: Itaguaí 414,9, Mangaratiba 447,3 e Paraty 538,5.
- **A regra de isenção de motocicleta em dois trechos.** A Way-262 declara isenção em toda a extensão da concessão e a Nova 364 registra passe livre para motos, sem exigência de cadastro. A base registrava isenção genérica com cadastro prévio, que na Nova 364 vale apenas para ambulâncias, veículos oficiais e corpo diplomático.

### Alterado

- **`RODOVIAS-COM-FREE-FLOW.md`**: as tabelas de Minas Gerais, Goiás, Rondônia e Rio de Janeiro passam a trazer município e quilômetro por pórtico, e cada estado ganha ponteiro para a página própria.
- **README**: cinco páginas novas na seção Conteúdos e um bloco novo apontando as sete páginas de estado.
- **`CONCESSIONARIAS-FREE-FLOW.md`**: a Rota Agro MT-GO entra na lista de concessionárias com Free Flow previsto.
- **Dicionário de dados**: a seção sobre registros agregados foi reescrita, porque eles deixaram de existir entre as linhas ativas.

### Divergência registrada e em aberto

- **A Via Dutra é contada em unidades diferentes pela concessionária e pela ANTT.** A concessionária comunica **21 pontos de cobrança** na pista expressa entre os km 204 e 231. O cadastro da ANTT registra **10 pórticos** entre os km 206 e 231,3, anotando que **cada pórtico concentra vários pontos de cobrança de entrada e saída**. Não é erro de nenhuma das partes: são duas unidades de medida para a mesma realidade física. Este repositório mantém **21**, o número da concessionária, e passa a declarar a divergência no dicionário de dados, no índice nacional e na observação da linha. **É a única linha ativa da base que não corresponde a um pórtico por registro.** Se o critério for revisto para contar estruturas físicas, o total nacional muda de 85 para 74, e por isso a escolha está declarada em vez de embutida no número.

### Notas de dado

- **Os sete estados com Free Flow ativo têm página própria** a partir desta versão: SP, PR, GO, MG, RO, RS e RJ. A camada geográfica por estado está completa.
- **O Paraná saiu de zero para o segundo lugar nacional em quatro meses**, entre fevereiro e junho de 2026. Todos os 14 pórticos paranaenses entraram em operação neste ano.
- **PR-182, PR-280 e PR-445 têm sigla estadual e estão em lotes de concessão federais**, regulados pela ANTT. Valem ali a interoperabilidade obrigatória de tag e os direitos da Resolução ANTT nº 6.079/2026.
- **Na BR-060, em Goiás, os pórticos operam em pares**, um por sentido, com quilometragens distintas no cadastro da ANTT. São 4 pontos tarifários e 8 estruturas. Na BR-452 são pórticos únicos com cobrança nos dois sentidos.
- **A Rota Verde Goiás declara que não comercializa tags.** A tag é contratada com uma operadora autorizada; a concessionária apenas registra a passagem.
- **A Way-262 aceita todas as operadoras de tag do mercado**, tem modalidade pré-paga no aplicativo Way Rodovias e mantém pagamento presencial em quatro postos ao longo do trecho, além dos totens. Cobrança autorizada pela Deliberação ANTT nº 427, de 5 de novembro de 2025.
- **A Nova 381 opera 100% em pedágio eletrônico**, com cinco pórticos e nenhuma cabine, cobrança autorizada pela Deliberação ANTT nº 339/2025.
- **Em Rondônia, a cobrança começou, parou e voltou.** Iniciada em 12/01/2026, suspensa por liminar em 29/01 e retomada em 12/02/2026, depois de o TRF1 derrubar a liminar e confirmar a legalidade do ato da ANTT. Passagens ocorridas durante a suspensão não geram tarifa devida.
- **As tarifas da BR-364 variam bastante entre os sete pórticos**, porque cada um cobre um segmento de extensão diferente dentro dos 686,7 quilômetros da concessão, e o desconto de usuário frequente também varia por ponto.
- **Divergência de nomenclatura em Rondônia:** o cadastro da ANTT nomeia os municípios dos sete pórticos de um jeito e parte da comunicação sobre o trecho cita outros nomes. Adotado o cadastro da ANTT. O número de pórticos é o mesmo em todas as fontes.
- **Concessionária nova no inventário: Rota Agro MT-GO**, do grupo Way Brasil, que assumiu 490 km das BR-060/GO e BR-364/GO-MT entre Rio Verde e Rondonópolis em 02/04/2026, com outorga pela Deliberação ANTT nº 51/2026. Cinco pontos de cobrança contratados em Jataí, Portelândia, Alto Garças e Pedra Preta. Sistema homologado pela Senatran em 10/08/2026, **sem cobrança confirmada**. Entra como `previsto`.
- **A Rio-Santos nasceu no sandbox regulatório da ANTT**, e é por isso que ela precedeu a consolidação da regulação do Free Flow.

---

## [0.9.0], 2026-08-26

Proteção e base legal. O repositório ganha a camada documental: a cadeia normativa inteira, a lista de homologações da Senatran, o roteiro anti-golpe e o caminho da contestação. Duas bases abertas novas, e um fato de agosto que faltava na linha do tempo.

### Adicionado

- **[`BASE-LEGAL-DO-FREE-FLOW.md`](BASE-LEGAL-DO-FREE-FLOW.md)**, na raiz: o texto do art. 209-A palavra por palavra, as **duas condutas** que ele tipifica e por que a segunda alcança o Free Flow, a defesa de atipicidade e por que os tribunais a rejeitam, a separação entre tarifa e multa, as onze normas da cadeia, a divergência de prazo entre ANTT e CONTRAN, o efeito da falta de homologação e os direitos criados pela Resolução ANTT nº 6.079/2026.
- **[`docs/golpe-do-falso-pedagio.md`](docs/golpe-do-falso-pedagio.md)**: as duas modalidades descritas pela ANTT, o teste do endereço em dez segundos, as quatro coisas que nenhum canal oficial faz, os sinais dentro da página falsa, o risco do resultado patrocinado e o roteiro de seis passos para quem já pagou.
- **[`docs/homologacao-senatran-free-flow.md`](docs/homologacao-senatran-free-flow.md)**: o que a homologação significa, a lista das doze publicadas, por que homologação não é início de cobrança e a segunda proteção, menos conhecida, sobre a ausência de dados impedir a emissão de autos.
- **[`docs/cobranca-indevida-como-contestar.md`](docs/cobranca-indevida-como-contestar.md)**: as cinco situações que parecem erro e não são, os seis casos que são erro de verdade, onde contestar conforme quem cobrou, os seis itens a pedir e a resposta sobre pagar ou contestar primeiro.
- **[`dados/base-legal-free-flow.csv`](dados/base-legal-free-flow.csv)**, a sexta base aberta, com **12 registros**, um por norma, incluindo órgão, data, o que estabelece, alcance, vigência e link oficial.
- **[`dados/homologacao-senatran-free-flow.csv`](dados/homologacao-senatran-free-flow.csv)**, a sétima base aberta, com **12 registros**, um por portaria de homologação, com CNPJ, número, data e se a concessionária cobra por pórtico hoje.
- Nota em [`docs/novidades.md`](docs/novidades.md) sobre as homologações publicadas entre 31 de julho e 10 de agosto de 2026, que faltavam na linha do tempo.

### Alterado

- **README**: quatro páginas novas na seção Conteúdos, duas bases novas na seção Dados abertos, badge de bases abertas e ponteiro para a página de golpe na Regra de ouro.
- **[`docs/novidades.md`](docs/novidades.md)**: o bloco "O que está valendo agora" ganha uma quarta linha sobre homologação.
- **Dicionário de dados**: capítulos das duas bases novas, com o limite declarado da base de homologações.

### Notas de dado

- **O art. 209-A tipifica duas condutas, não uma.** O texto é "evadir-se da cobrança pelo uso de rodovias e vias urbanas para não efetuar o seu pagamento, **ou deixar de efetuá-lo na forma estabelecida**". A primeira não alcança o Free Flow, porque não há barreira física; a segunda alcança. Infração grave, penalidade de multa.
- **A defesa de atipicidade vem sendo rejeitada.** O TJ-SP, julgando multas em Pindamonhangaba, registrou que o dispositivo prevê mais de uma conduta típica, aplicável tanto às praças tradicionais quanto ao sistema de livre passagem. O TJ-RS decidiu na mesma linha e afastou também a alegação de bis in idem entre tarifa, de natureza civil, e multa, de natureza administrativa.
- **Portaria Senatran nº 442/2025, art. 8º, § 2º:** sistema de livre passagem não homologado não pode ser usado para os fins do art. 115, § 10 do CTB, **afastando a infração do art. 209-A**. A tarifa continua devida, porque é obrigação civil. O § 3º traz regra de transição para atos praticados sob as Resoluções CONTRAN nº 984/2022 e nº 1.013/2024, e o § 4º determina que a relação de sistemas homologados fique no sítio da Senatran.
- **Doze homologações publicadas entre 31/07 e 10/08/2026**, pelas Portarias 603, 604, 607, 612, 613, 615, 616, 617, 618, 620, 638 e 640. As portarias obrigam o envio à Senatran dos dados de passagem e pagamento, inclusive anteriores, e determinam que, enquanto a ausência desses dados impedir a comprovação da infração, **não podem ser emitidos autos de infração**.
- **Homologação não é aprovação técnica** nem validação de projeto, e a responsabilidade pelos dados segue das concessionárias, conforme a própria Senatran declara.
- **Homologação não é início de cobrança.** A Ecovias dos Imigrantes foi homologada pela Portaria 613, de 03/08/2026, e os pórticos do Sistema Anchieta-Imigrantes seguem sem cobrar, com o início adiado pelo Governo de São Paulo e sem nova data.
- **Concessionária nova no radar:** a Rota Agro MT-GO foi homologada pela Portaria 640, de 10/08/2026, e ainda não consta no inventário de pórticos deste repositório, por falta de confirmação oficial de cobrança em operação. Registrada como `n/d`.
- **Resolução CONTRAN nº 984/2022** entra na base legal: foi o primeiro regulamento do sistema de livre passagem e seus atos seguem produzindo efeitos por regra de transição.
- **Modalidades de golpe descritas pela ANTT:** páginas falsas de consulta que geram chave Pix para o golpista, e boletos falsos enviados a endereço físico ou e-mail com dados obtidos de forma irregular. A ANTT afirma que **não há envio automático de boletos nem site único nacional** de consulta de débitos.
- **O sinal que entrega o golpe é o endereço**, não o visual. Páginas falsas copiam marca, cores e layout com precisão, e chegam por anúncio patrocinado acima do site oficial nos buscadores. O trecho imediatamente antes do `.com` ou `.com.br` precisa ser exatamente o nome da empresa.
- **Páginas falsas citam o art. 209-A com texto inventado**, e usam contagem regressiva de minutos e ameaça de encaminhamento imediato ao Detran. Nenhum canal oficial faz isso.

---

## [0.8.0], 2026-08-26

Camada das concessionárias. O repositório passa a responder "pago para quem", com o índice nacional por grupo econômico e as páginas das quatro operadoras de maior demanda. Esta versão traz também a correção de dois dados que envelheceram no site da própria concessionária.

### Adicionado

- **[`CONCESSIONARIAS-FREE-FLOW.md`](CONCESSIONARIAS-FREE-FLOW.md)**, na raiz: as 15 concessionárias em operação, ordenadas por número de pórticos, agrupadas por grupo econômico, e o mapa das quatro plataformas que processam o pagamento. Inclui a seção **Por que o site de pagamento tem outro nome**, que explica por que o endereço de pagamento raramente traz o nome da rodovia, e a lista das concessionárias com Free Flow previsto ou adiado, útil para reconhecer cobrança falsa.
- **[`concessionarias/free-flow-motiva-ccr.md`](concessionarias/free-flow-motiva-ccr.md)**: as três concessões do maior grupo do país, a transição de marca de CCR para Motiva, o Pedágio Digital e o alerta sobre o domínio terminado em `.com`, a janela de duas horas para reentrada e as regras próprias da Via Dutra.
- **[`concessionarias/free-flow-ecovias.md`](concessionarias/free-flow-ecovias.md)**: os quatro pórticos em operação, o pioneirismo estadual paulista, as duas informações que mudaram desde o lançamento e a situação do Sistema Anchieta-Imigrantes, que tem pórtico instalado e não cobra.
- **[`concessionarias/free-flow-csg.md`](concessionarias/free-flow-csg.md)**: os seis pórticos gaúchos um a um, os dois pioneirismos da concessionária, as cinco operadoras de tag que ela publica, o caminho do motociclista com cadastro sem tag e por que o Bloco 3 lista rodovias que não têm pórtico.
- **[`concessionarias/free-flow-epr.md`](concessionarias/free-flow-epr.md)**: as três concessões que já cobram, o pagamento da passagem eletrônica nas praças físicas, as duas declarações do grupo que desarmam golpe e a regra do eixo suspenso com MDF-e para veículos pesados.
- Pasta **`concessionarias/`**, que vai receber as demais páginas de concessionária.

### Corrigido

- **O endereço de pagamento da Ecovias Noroeste Paulista mudou.** O repositório apontava para `freeflow.ecoviasnoroestepaulista.com.br`, que não aparece em nenhuma comunicação oficial atual. O endereço divulgado hoje pela concessionária é **`freeflow.eco.br`**, e o portal do grupo é `freeflow.ecovias.com.br`. Corrigido em 8 arquivos e em duas bases.
- **O prazo da Ecovias Noroeste Paulista não é mais menor que a regra geral.** No lançamento, em setembro de 2024, a concessionária divulgava 15 dias; hoje divulga 30. O repositório repetia a informação antiga em três páginas, orientando o leitor a esperar um prazo mais curto do que o vigente. Reescrito em `docs/como-pagar.md`, `docs/prazo-e-encargos.md` e `docs/sites-e-apps-oficiais.md`, agora usando a própria mudança como exemplo de por que confirmar o prazo no canal da concessionária.
- **O pórtico de Taiúva, na SP-326, entrou em operação em 01/12/2025, e não em 01/11/2025.** A data de Dobrada foi aplicada aos dois pórticos da rodovia. Corrigido na base de pórticos, no índice nacional e no README.
- **A CSG publica sim a lista de operadoras de tag aceitas.** A base `tags-aceitas-free-flow.csv` registrava `n/d` para ela. A concessionária divulga as cinco no próprio site: ConectCar, Move Mais, Sem Parar, Taggy e Veloe.

### Alterado

- **`dados/concessionarias-free-flow.csv`**: plataforma de pagamento da Ecovias Noroeste Paulista passa de "Pedágio Digital e Pedágio Pay" para **Pedágio Digital**, que é o que a concessionária divulga hoje.
- **`dados/canais-oficiais-pagamento.csv`**: endereço e observação do canal da Ecovias Noroeste Paulista atualizados.
- **README**: seis páginas novas na seção Conteúdos e ponteiro para o índice de concessionárias logo abaixo da tabela nacional.

### Notas de dado

- **Sete grupos econômicos identificados, mais três concessionárias que não divulgam o controlador, operam os 85 pórticos.** Motiva, ex-CCR, opera 29, mais de um terço do total, distribuídos entre RioSP, Motiva Sorocabana e PRVias. Grupo EPR opera 13; 4UM e Opportunity, 12, com Nova 364 e Nova 381; Fundo Aviva e 4i Capital, 11, com a Rota Verde Goiás. Os três maiores grupos somados passam de metade dos pórticos do país.
- **Quatro plataformas processam o pagamento de quem passa sem tag.** Pedágio Digital atende 33 pórticos, de concessionárias da Motiva e da EcoRodovias, que são grupos concorrentes. Plataformas próprias das concessionárias atendem 24. Alpdex atende 23, nas três concessões de 4UM, Opportunity e Aviva. Movvia atende 5, na Novo Litoral, e figura como parceiro da CSG. **Plataforma de pagamento não é operadora de tag:** ela processa apenas o pagamento por placa.
- **A EcoRodovias aparece pequena na contagem de pórticos e não é uma operadora pequena.** A maior parte da malha dela ainda cobra em praça com cancela, e as conversões estão contratadas. O contrato da Ecovias Noroeste Paulista prevê a substituição de todas as praças por pórticos até o sétimo ano da concessão.
- **A EPR aceita o pagamento da passagem eletrônica em todas as praças físicas dela**, em dinheiro ou cartão, bastando consultar o operador da cabine. É um canal presencial que nenhuma outra concessionária do inventário oferece nesse formato.
- **Duas declarações públicas da EPR que desarmam confusão:** a concessionária não envia boletos e não emite multas, e afirma que pagar a multa não quita a tarifa, que permanece em aberto.
- **Regra de eixo suspenso na EPR:** a cobrança de veículo pesado usa o MDF-e como critério. Com MDF-e em aberto o veículo é tratado como carregado e todos os eixos entram na conta; sem MDF-e em aberto, apenas os eixos em contato com o solo.
- **A CSG nunca teve praça de pedágio.** Os pórticos do Bloco 3 não substituíram cabines: substituíram as praças previstas em contrato e nunca construídas. E a concessionária concede desconto ao motociclista que se cadastra no site ou no app, reconhecendo que a moto não pode usar tag.
- **A CSG publica canais parceiros de consulta e pagamento**, entre eles o `pedagioeletronicosemparar.com.br`, o canal do Sem Parar para pagamento avulso de quem não é cliente.
- **Na EPR Paraná, 8 pórticos correspondem a 4 pontos tarifários**, com um pórtico por sentido. A cobrança começou em 04/05/2026, após dez dias de operação assistida em caráter educativo.
- **Nem toda rodovia de concessionária com Free Flow tem Free Flow.** As praças da BR-277, na EPR Iguaçu, seguem convencionais, e a Motiva Sorocabana opera cinco pórticos apenas de monitoramento na SP-270, que não cobram.

---

## [0.7.0], 2026-08-26

Camada da tag. O repositório passa a responder o outro lado do Free Flow: não só como pagar quando não se tem tag, mas o que muda quando se tem. Entra o terceiro pilar na raiz, a quinta base aberta e a correção de um erro de contagem que estava publicado desde a 0.5.0.

### Adicionado

- **[`TAG-DE-PEDAGIO.md`](TAG-DE-PEDAGIO.md)**, na raiz: o pilar da tag. O que é o dispositivo e como o pórtico o lê, a separação entre concessionária e operadora de tag, a tabela com tag e sem tag lado a lado, a interoperabilidade obrigatória nas federais, por que o desconto depende de identificação eletrônica, e uma seção sobre o que a tag **não** resolve.
- **[`docs/tags-aceitas-no-free-flow.md`](docs/tags-aceitas-no-free-flow.md)**: a tabela de aceitação nas 15 concessionárias com Free Flow em operação, a diferença entre o regime federal e o estadual, as cinco operadoras autorizadas pela ARTESP publicadas nominalmente, e as três situações em que a tag não entra.
- **[`docs/como-funciona-a-cobranca-da-tag.md`](docs/como-funciona-a-cobranca-da-tag.md)**: o caminho do pórtico até a fatura com os quatro atores envolvidos, quanto tempo cada sistema leva para mostrar a passagem, cinco situações que parecem erro de cobrança e não são, e o que a Resolução ANTT nº 6.079/2026 garante ao usuário.
- **[`docs/tag-em-moto-e-outros-veiculos.md`](docs/tag-em-moto-e-outros-veiculos.md)**: por que não existe tag para moto no Brasil, a tabela nacional de onde a moto paga e onde é isenta, o caso do carro alugado e a regra de uma tag por placa.
- **[`dados/tags-aceitas-free-flow.csv`](dados/tags-aceitas-free-flow.csv)**, a quinta base aberta, com **15 registros**, um por concessionária em operação: regime de autorização, operadoras publicadas, descontos e regra de moto, com fonte oficial em cada linha.
- Dicionário da nova base em [`dados/README.md`](dados/README.md), com a explicação de por que `operadoras_publicadas` traz `n/d` na maioria das federais.

### Corrigido

- **A RioSP tem 24 pórticos de cobrança, e não 13.** A base `concessionarias-free-flow.csv` ficou com o número antigo da Via Dutra quando a contagem foi corrigida de 10 para 21 pórticos na versão 0.5.0. A soma da coluna `n_porticos_free_flow` nas linhas ativas voltou a bater com o total nacional de 85, que sempre esteve correto nas demais bases e no índice nacional.
- **Nome da PRVias alinhado entre as bases**, de `PRVias (Motiva Paraná)` para `PRVias (Motiva Paraná, ex-CCR RodoNorte)`, como já aparecia em `porticos-free-flow.csv` e no índice nacional.
- **README**: o índice anunciava as bases abertas "em CSV e JSON". Não há espelho JSON no repositório e nunca houve. Corrigido para as cinco bases em CSV.
- **`dados/README.md`**: a tabela de atualização falava em revisão completa "das três bases", quando já eram quatro. Agora são cinco.
- **Quebra de linha dos CSVs padronizada em CRLF.** Três das quatro bases já usavam CRLF, que é o padrão do RFC 4180 e o formato que o Excel espera; `concessionarias-free-flow.csv` estava em LF e passou a acompanhar as demais. Nenhum dado muda, e o dicionário agora declara o formato de arquivo.

### Alterado

- **README**: quatro páginas novas na seção Conteúdos, quinta base na seção Dados abertos, badge de bases abertas, e a seção Tag de Pedágio deixa de prometer conteúdo futuro e passa a linkar o pilar e os três apoios.

### Notas de dado

- **Interoperabilidade nas federais é obrigação legal, não cortesia.** A Lei nº 14.157/2021 determinou a interoperabilidade do pagamento eletrônico de pedágio e a Resolução ANTT nº 4.281/2014 padroniza o sistema de arrecadação e define a figura da **AMAP**, Administradora de Meios de Pagamento para Arrecadação de Pedágio. Autorizada a operadora, todas as concessionárias federais leem a tag dela.
- **A Resolução ANTT nº 6.079/2026, art. 63-D**, deixou explícito que o usuário pode optar entre os sistemas das empresas autorizadas pela ANTT, os sistemas próprios das concessionárias e os sistemas interoperáveis entre concessionárias.
- **Cinco operadoras autorizadas pela ARTESP**, publicadas nominalmente pelas concessionárias Novo Litoral e Tamoios nos próprios sites: ConectCar, Move Mais, Sem Parar, Taggy e Veloe. **Divergência registrada:** parte da cobertura de imprensa cita GreenPass no lugar de Taggy. Adotamos a lista das concessionárias, por hierarquia de fonte.
- **Nenhuma tag no Brasil é homologada para motocicleta**, e a restrição é do sistema, não da operadora. A razão declarada pela ARTESP é segurança nas pistas automáticas com cancela, pelo risco de colisão traseira em caso de falha de abertura. Sem Parar publica no próprio canal de ajuda que a tag só deve ser instalada em carro de passeio, ônibus ou caminhão, e a Via Dutra declara proibido o uso de qualquer tag de pagamento automático em motocicleta. O Free Flow, por não ter cancela, é apontado como o caminho que pode destravar o tema, e a ARTESP afirma que ainda não há solução específica.
- **O prazo de 30 dias é de quem paga pela placa.** Para quem tem tag, o prazo e a forma de pagamento seguem o contrato com a operadora, como a Concessionária Novo Litoral declara no próprio site. Tag inativa ou sem saldo faz a leitura cair para a placa, e o prazo do trecho volta a valer.
- **Passagem cobrada por tag em regra não aparece no portal de pagamento avulso da concessionária**, porque aquele portal lista o que está em aberto. O registro fica no extrato da operadora. Comportamento confirmado na Tamoios e na RioSP.
- **Exceção gaúcha:** a CSG concede o desconto ao usuário que se cadastra no site ou no aplicativo, sem tag, e é o caminho do motociclista naquele trecho. A concessionária declara a tag como forma recomendada de pagamento e aceita vale-pedágio apenas em formato tag.
- **Vale-pedágio é outro produto.** O Vale-Pedágio Obrigatório da Lei nº 10.209/2001 é instrumento de transporte de carga e, desde 2025, existe apenas em meio eletrônico: cartões, cupons e outros meios físicos foram descontinuados pela regulamentação da ANTT.

---

## [0.6.0], 2026-08-26

Hub geográfico, onda 2. Os corredores de praia de São Paulo e os dois estados-âncora do território ganham página própria, e a linha do tempo do repositório passa a cobrir desde a estreia do Free Flow no Brasil.

### Adicionado

- **[`rodovias/free-flow-tamoios.md`](rodovias/free-flow-tamoios.md)**: o pórtico do km 13+500 do Contorno Sul, por que aqui a motocicleta paga, as operadoras de tag autorizadas pela ARTESP, os totens do SAU 3 e SAU 4, e a armadilha da passagem que não aparece no portal avulso quando a cobrança já foi por tag.
- **[`rodovias/free-flow-mogi-bertioga.md`](rodovias/free-flow-mogi-bertioga.md)**: o ponto do km 92+740, o mapa das quatro rodovias da Concessionária Novo Litoral, a isenção total de motos, a ambiguidade do nome Rio-Santos entre SP e RJ, e os dois pórticos de Itariri que só monitoram.
- **[`estados/free-flow-sp.md`](estados/free-flow-sp.md)**: o panorama do estado com mais Free Flow do país, a convivência entre o regime federal da ANTT e o estadual da ARTESP, o que é o Siga Fácil e a tabela de isenção de motos trecho a trecho, que varia dentro do próprio estado.
- **[`estados/free-flow-rs.md`](estados/free-flow-rs.md)**: os seis pórticos do Bloco 3, o marco do primeiro pórtico em rodovia estadual do Brasil, a resposta direta sobre a FreeWay e a explicação de por que o contrato do Bloco 3 lista rodovias que não têm pórtico.
- Pasta **`estados/`**, que vai receber as demais páginas de estado.
- Seções **2024** e **2023** em [`docs/novidades.md`](docs/novidades.md), com seis marcos que faltavam: a estreia da Rio-Santos, o primeiro pórtico estadual do país, os cinco pórticos restantes do Bloco 3, a MG-459, a SP-333 e a Tamoios. A linha do tempo agora cobre desde o início do Free Flow no Brasil.

### Corrigido

- **São Paulo tem 36 pórticos de cobrança, e não 35.** Erro de soma na primeira versão do índice nacional, publicada na 0.5.0. O total nacional de 85 estava certo e não muda.
- **Quilometragem da Concessionária Novo Litoral detalhada por sentido.** Arujá passa a registrar km 37+150 (norte) e 37+780 (sul); Mogi das Cruzes, km 41+600 (norte) e 40+800 (sul). São pontos tarifários únicos com estruturas em quilômetros diferentes por sentido, e a base agora diz isso.
- **Os pórticos de monitoramento de Itariri são dois, e têm quilometragem conhecida:** km 369+860 e km 360+200, na Padre Manoel da Nóbrega. A base registrava um, sem quilometragem.
- **Quilometragem dos pórticos gaúchos refinada** com a casa decimal publicada pela concessionária: São Sebastião do Caí km 4,6; Farroupilha km 45,5; Antônio Prado km 108,3; Ipê km 151,9; Capela de Santana km 30,1.

### Alterado

- **`dados/porticos-free-flow.csv`**: quilometragens, sentidos e observações refinados nos registros da CNL, da CSG e da Tamoios, sem mudança na contagem nacional.
- **`RODOVIAS-COM-FREE-FLOW.md`**: contagem de São Paulo corrigida, quilometragens atualizadas e ponteiros para as páginas de estado.
- **README**: cinco páginas novas na seção Conteúdos.

### Notas de dado

- **Concessionária Novo Litoral:** cinco pontos tarifários ativos, em Arujá e Mogi das Cruzes (SP-088), Bertioga (SP-098), Santos (SP-055 Manoel Hipólito do Rego) e Miracatu (SP-055 Padre Manoel da Nóbrega), mais dois pórticos de monitoramento em Itariri. Motocicletas têm isenção total. Pagamento com Pix ou cartão no site e no app, e presencialmente nos totens de oito bases SAU. A concessionária declara que não envia links nem boletos.
- **Ambiguidade de nome registrada:** em São Paulo, o trecho da SP-055 Doutor Manoel Hipólito do Rego também é chamado de **Rio-Santos**, mesmo nome popular da **BR-101 no Rio de Janeiro**. São rodovias diferentes, de concessionárias diferentes, com regras de isenção opostas quanto a motocicletas.
- **Tamoios:** cobrança de todos os tipos de veículo nos dois sentidos, inclusive motocicletas. Operadoras aceitas são as autorizadas pela ARTESP: ConectCar, Move Mais, Sem Parar, Taggy e Veloe. Pagamento por site, app, ou totens no SAU 3 (km 10,8) e SAU 4 (km 20). Cadastro no site ou app gera alerta a cada passagem. Não pagamento: os dados vão ao DER.
- **Bloco 3 gaúcho:** 271,5 km concedidos por 30 anos à CSG, abrangendo ERS-122, ERS-240, ERS-446, RSC-287, RSC-453 e um trecho da BR-470. **Só as três primeiras têm pórtico.** O projeto prevê segmentação futura dos pórticos, para tornar a cobrança mais proporcional ao trecho, sem data. No Bloco 3 os pórticos substituíram as praças que estavam previstas, então essas rodovias nunca tiveram cabine. Órgão autuador no estado: DAER.
- **BR-290 FreeWay:** confirmado que **não tem Free Flow**. O projeto da ViaSul prevê substituir as sete praças físicas das BR-290, BR-101, BR-386 e BR-448, está **em análise, sem prazo**, e ainda depende de encaminhamento à ANTT. Praças em operação hoje: BR-386 em Montenegro, Paverama, Fontoura Xavier e Victor Graeff; BR-290 em Santo Antônio da Patrulha e Gravataí; BR-101 em Três Cachoeiras.
- **Isenção de motocicleta varia dentro de São Paulo:** pagam na pista expressa da Via Dutra (meia tarifa, com uso de tag proibido), no Rodoanel Norte e no Contorno Sul da Tamoios; são isentas nas quatro rodovias da CNL. A regra vem do contrato de cada concessão.

---

## [0.5.0], 2026-08-26

Hub geográfico, onda 1. O repositório ganha a camada "onde tem", com o mapa nacional pórtico a pórtico, uma base de dados nova e as páginas das três rodovias de maior urgência. Esta versão também traz a maior correção de dado desde a publicação.

### Adicionado

- **[`RODOVIAS-COM-FREE-FLOW.md`](RODOVIAS-COM-FREE-FLOW.md)**, na raiz: o índice nacional pórtico a pórtico, organizado por estado, com município, quilômetro, concessionária, data de início e canal de pagamento. Inclui a seção **Pórticos instalados que ainda não cobram**, que não existe em nenhuma outra fonte e serve para reconhecer cobrança falsa.
- **[`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv)**, a quarta base aberta, com **49 registros** cobrindo **85 pórticos de cobrança ativos**, 7 pórticos instalados aguardando cobrança e 1 estrutura de monitoramento. É o dado mais granular do repositório: a ANTT publica só as federais e cada concessionária publica só as próprias.
- **[`rodovias/free-flow-dutra.md`](rodovias/free-flow-dutra.md)**: os 21 pontos de cobrança, a regra da pista expressa contra a marginal gratuita, o cálculo proporcional com tarifa dinâmica, a relação com a praça física de Arujá, a janela de duas horas para reentrada, as regras de moto e isenção, e os canais de pagamento com totens e rede credenciada.
- **[`rodovias/free-flow-rio-santos.md`](rodovias/free-flow-rio-santos.md)**: os três pórticos de Itaguaí, Mangaratiba e Paraty, a comparação com o modelo da Dutra, a lista de isentos, os totens ao longo da rodovia e o registro histórico da primeira operação de Free Flow do país.
- **[`rodovias/free-flow-anchieta-imigrantes.md`](rodovias/free-flow-anchieta-imigrantes.md)**: página de acompanhamento de um fato em movimento. Por que ainda não cobra, onde ficam os pórticos, a realocação do ponto da subida, o que muda no modelo tarifário, a linha do tempo dos adiamentos e o que acontece com as praças físicas.
- Nota de **19 de julho de 2026** em [`docs/novidades.md`](docs/novidades.md), sobre a realocação do pórtico da Imigrantes no sentido capital, que faltava na linha do tempo e é a causa do adiamento seguinte.
- Dicionário da nova base em [`dados/README.md`](dados/README.md), com o critério de contagem de pórticos e a explicação de por que alguns registros são agregados.

### Corrigido

- **A Via Dutra tem 21 pontos de cobrança, e não 10.** A contagem publicada desde o PAC-01 estava errada. Quatro fontes independentes convergem em 21 pontos entre o km 204 (Arujá) e o km 231 (São Paulo), e a própria concessionária informa 19 acessos à pista expressa. Corrigido na base, no README, no badge e na tabela nacional.
- **O trecho começa no km 204, e não no km 206.** Comunicações oficiais da concessionária e da ANTT indicam km 231 ao km 204.
- **Total nacional recontado: de 74 para 85 pórticos de cobrança em operação.** A mudança decorre integralmente da correção da Dutra. O número de rodovias, concessionárias e estados não muda: seguem 26, 15 e 7.

### Alterado

- **`dados/rodovias-free-flow.csv`**: linha da Via Dutra corrigida em `n_porticos` e `trecho`, com a data de verificação atualizada.
- **README**: badge de pórticos, resposta extraível, tabela nacional, total ao pé da tabela, seção Conteúdos com as quatro páginas novas, seção de dados abertos com a quarta base e ponteiro para o índice nacional.
- **`O-QUE-E-FREE-FLOW.md`** e **`docs/novidades.md`**: contagem nacional atualizada e nota de 06/12/2025 corrigida com o número de pontos, o quilômetro inicial e o modelo de cobrança da Dutra.

### Notas de dado

- **Via Dutra, trecho metropolitano:** 21 pontos de cobrança entre o km 204 e o km 231, instalados nas entradas e saídas das pistas expressas, com 19 acessos. Cobrança **proporcional ao trecho percorrido**, com tarifa que varia por dia, horário e condições de fluxo. A pista marginal é gratuita. A praça física de Arujá segue em operação, e quem usa a expressa até ela, ou a partir dela, não paga a tarifa do Free Flow. Quem sai da expressa tem até 2 horas para retornar sem cobrança extra. Motocicletas pagam meia tarifa na expressa e é proibido usar tag em moto. Ônibus, vans e táxis não são isentos. A concessionária não emite boletos e a passagem fica disponível para pagamento em até 48 horas.
- **Rio-Santos:** cobrança **por pórtico**, com valor fechado, e não proporcional à distância, conforme a própria ANTT informou no anúncio de início. Isentos: motocicletas, motonetas, triciclos, bicicletas, ambulâncias, veículos oficiais e do Corpo de Bombeiros. Operação assistida desde 30/01/2023 e cobrança a partir de março de 2023.
- **Sistema Anchieta-Imigrantes:** pórticos instalados em fevereiro de 2026, testes desde o fim de maio, início previsto para 01/07/2026, remarcado para 01/08/2026 em 13/07, com o pórtico da subida realocado em 19/07 do km 29 para depois do km 38, e o início adiado de novo em 27/07 **sem nova data**. No período de testes, 93% dos veículos comerciais e 71% dos de passeio já tinham tag ativa. Os pórticos integram o programa Muralha Paulista.
- **Critério de contagem declarado:** contam-se pórticos **de cobrança**; onde há um por sentido no mesmo ponto, os dois entram; estrutura de monitoramento nunca entra. Registros agregados são usados onde a concessionária não publica a quilometragem individual, com `km` em `n/d`.

---

## [0.4.0], 2026-08-26

Dores. O repositório passa a cobrir a régua completa do que acontece quando a tarifa não é paga: prazo, encargos, multa, recurso e o caminho de regularização enquanto a janela de transição está aberta.

### Adicionado

- **[`docs/passei-sem-tag.md`](docs/passei-sem-tag.md)**, em tom de alívio: passar sem tag não é infração, é o funcionamento normal do sistema. Traz os três passos para resolver, a tabela de quando isso vira problema e quando não vira, os casos de carro alugado, de terceiro e vendido, e o que se perde sem tag.
- **[`docs/prazo-e-encargos.md`](docs/prazo-e-encargos.md)**, a régua degrau por degrau, os três acréscimos que incidem depois dos 30 dias com base legal de cada um, a separação entre tarifa e multa, e a lista do que a norma exige da concessionária em contrapartida.
- **[`docs/multa-free-flow.md`](docs/multa-free-flow.md)**, o texto do art. 209-A, a penalidade, a distinção entre concessionária e órgão autuador, a janela de cancelamento e ressarcimento, o rito de defesa e recursos (JARI e CETRAN) e os argumentos que a própria regulação coloca do lado do usuário. Inclui, por honestidade, a lista do que **não** funciona como defesa.
- **[`docs/nao-paguei-e-agora.md`](docs/nao-paguei-e-agora.md)**, o caminho de regularização em três passos, a tabela de cenários por situação, o de-para de quando falar com a concessionária e quando falar com o órgão autuador, e o alerta de golpe específico desta janela.
- Nota de **12 de junho de 2025** em [`docs/novidades.md`](docs/novidades.md), sobre a Portaria Senatran nº 442/2025, que criou a homologação obrigatória e é a norma que tornou possível a consulta nacional de 2026.
- Linha da **Lei nº 14.157/2021** na tabela de regras vigentes de Novidades.

### Corrigido

- **A contagem do prazo de 30 dias, de novo, e agora completa.** A versão 0.3.0 dizia que os 30 dias contam da confirmação do processamento do registro. Está certo para a **infração de trânsito**, mas incompleto: a Resolução ANTT nº 6.079/2026 conta **da passagem pelo pórtico** para efeito dos **encargos financeiros** nas rodovias federais concedidas. As duas fontes são oficiais e tratam de planos distintos. A divergência agora está registrada em tabela no README, em [`docs/como-pagar.md`](docs/como-pagar.md), em [`O-QUE-E-FREE-FLOW.md`](O-QUE-E-FREE-FLOW.md), em [`docs/consulta-app-cnh-do-brasil.md`](docs/consulta-app-cnh-do-brasil.md) e, com o detalhamento completo, em [`docs/prazo-e-encargos.md`](docs/prazo-e-encargos.md).
- **Pagar a multa não quita a tarifa.** O README dizia apenas que a passagem não paga vira infração. Faltava a consequência que mais surpreende, e que está expressa na Resolução ANTT nº 6.079/2026: o pagamento da multa não exime o usuário de quitar a tarifa, os encargos administrativos, a multa moratória e os juros legais.

### Alterado

- **README**: quatro páginas novas na seção Conteúdos, com link direto para cada arquivo, e correção dos blocos de prazo e de consequência do não pagamento.
- **`docs/como-pagar.md`**: tabela de contagem de prazo por norma e detalhamento dos meios de pagamento obrigatórios previstos na Resolução ANTT nº 6.079/2026.
- **`docs/novidades.md`**: a nota de 27/03/2026 sobre a Resolução ANTT nº 6.079/2026 ganhou a régua financeira completa, com encargos, moratória, juros, devolução em dobro, meios de pagamento obrigatórios e prazo de armazenamento das transações.

### Notas de dado

- **Encargos após o vencimento, nas federais concedidas** (Resolução ANTT nº 6.079/2026): encargos administrativos limitados ao ressarcimento dos custos de identificação e notificação, sujeitos à aprovação da ANTT; **multa moratória de 2%**, com base no art. 52, § 1º, do Código de Defesa do Consumidor; e **juros legais de 1% ao mês**, pro rata temporis, com base nos arts. 395, 397 e 406 do Código Civil. São percentuais de lei e de regulação, não política comercial de empresa, e por isso são publicados. Nenhum valor de tarifa segue armazenado.
- **Penalidade do art. 209-A**, incluído no Código de Trânsito Brasileiro pela Lei nº 14.157/2021: infração **grave**, **5 pontos na CNH** e multa de **R$ 195,23**, valor da infração grave verificado em 26/08/2026 e sujeito a atualização pela regulação de trânsito. É a única cifra em reais publicada no repositório, e ela está sempre acompanhada de data e da ressalva de atualização.
- **Regime de transição:** o Ministério dos Transportes informou, em 28/04/2026, a suspensão de **3,4 milhões de multas** em rodovias federais e estaduais, e estimou em cerca de **R$ 93 milhões** o montante a ressarcir considerando as federais. O cancelamento da multa não paga e da pontuação é feito pelo próprio órgão autuador após a regularização da tarifa, sem pedido do usuário; o **ressarcimento de multa já paga depende de solicitação** ao órgão autuador, com comprovação.
- **Órgão autuador não é a concessionária.** Ele é identificado no próprio auto de infração e varia por via e por estado. Nas rodovias estaduais do Rio Grande do Sul, por exemplo, é o DAER.
- **Obrigações da concessionária** que sustentam defesa: opção de pagamento pós-passagem em até 2 horas para 90% das passagens e 24 horas para 99%; múltiplos meios de pagamento incluindo Pix, cartões, dinheiro e sistemas automáticos; devolução em dobro de cobrança indevida em até 7 dias corridos; armazenamento das transações por cinco anos e fornecimento do histórico para instruir defesa ou recurso.
- **Jurisprudência registrada, não inferida:** turmas recursais já decidiram que a ausência de cancela é irrelevante para a tipicidade do art. 209-A e que não há bis in idem entre a tarifa, de natureza civil, e a multa, de natureza administrativa. A informação entra como contexto honesto, com a ressalva de que o material é informativo e não substitui orientação jurídica.
- Nenhuma mudança na contagem nacional: seguem **74 pórticos** em operação, em 26 rodovias, 15 concessionárias e 7 estados.

---

## [0.3.0], 2026-08-26

Pagar e consultar. O repositório passa a responder, com caminho completo, as duas perguntas que mais aparecem depois da passagem pelo pórtico: onde eu pago e como eu descubro que passei.

### Adicionado

- **[`docs/como-pagar.md`](docs/como-pagar.md)**, o guia definitivo de pagamento: o que muda com tag e sem tag, o passo a passo de quem não tem tag, a tabela de canal oficial por concessionária das 15 concessionárias com Free Flow em operação, o prazo, o que acontece se ele passar e como pagar a passagem de um carro que não é seu.
- **[`docs/consultar-pela-placa.md`](docs/consultar-pela-placa.md)**, os três caminhos de consulta (app CNH do Brasil, Portal de Serviços Senatran e canal da concessionária) e o **roteador de rodovia para concessionária**, que responde à pergunta "passei, mas pago para quem". Inclui as razões pelas quais uma passagem pode não aparecer e o caminho de contestação.
- **[`docs/consulta-app-cnh-do-brasil.md`](docs/consulta-app-cnh-do-brasil.md)**, o passo a passo da consulta nacional liberada em 24/08/2026: o que a tela mostra campo a campo, filtros e período, os dois alertas do app, o que ele não faz e como contestar.
- **[`docs/sites-e-apps-oficiais.md`](docs/sites-e-apps-oficiais.md)**, a lista verificada dos 29 canais legítimos, separada em canais de governo, canais de concessionária e plataformas de pagamento, e operadoras de tag, com os quatro sinais que identificam um canal oficial e as três armadilhas que a lista deixa visíveis.
- Nota de **29 de abril de 2026** em [`docs/novidades.md`](docs/novidades.md), sobre a Deliberação CONTRAN nº 277/2026, que faltava na linha do tempo.
- Linha da **Portaria Senatran nº 442/2025** na tabela de regras vigentes de Novidades: sistema de livre passagem não homologado não gera a infração do art. 209-A.

### Corrigido

- **Contagem do prazo de pagamento.** O repositório dizia "até 30 dias após a passagem". A Deliberação CONTRAN nº 277/2026 alterou o art. 7º da Resolução CONTRAN nº 1.013/2024, e o prazo de 30 dias passou a ser contado **da confirmação do processamento do registro da passagem** junto ao órgão máximo executivo de trânsito da União. Corrigido no README e em [`O-QUE-E-FREE-FLOW.md`](O-QUE-E-FREE-FLOW.md), com a ressalva de extensão para o próximo dia útil.
- **Referência à versão do app CNH do Brasil.** A menção a "versão 7.3.0 ou superior" saiu de todas as páginas e da base, substituída por "com o app atualizado". O número não foi confirmado em fonte oficial primária na revalidação de 26/08/2026, e a regra da casa é não afirmar o que não se confirma.
- **Valores de situação do débito** no FAQ do README: são em processamento, pendente, isento ou pago, e não "vencido".

### Alterado

- **`dados/canais-oficiais-pagamento.csv`**: as linhas do **app CNH do Brasil** e do **Portal de Serviços Senatran** foram enriquecidas com o que a consulta nacional passou a oferecer em 24/08/2026, e reverificadas nesta data. As 29 linhas foram mantidas.
- **README**: quatro páginas novas na seção Conteúdos, com link direto para cada arquivo, correção do bloco de prazo e ponteiros para os guias a partir das seções "Como pagar o Free Flow", "Regra de ouro contra golpes" e do FAQ.
- **`docs/novidades.md`**: a nota de 24/08/2026 ganhou o detalhamento da consulta nacional, com as 14 concessionárias integradas na estreia, os dois alertas, a contestação e o Portal de Serviços Senatran.
- **`docs/glossario.md`**: verbete do app CNH do Brasil atualizado.

### Notas de dado

- **Consulta nacional de Free Flow, 24/08/2026:** estreou com **14 concessionárias** integradas, em rodovias federais, estaduais e municipais. Pessoa física consulta pelo app CNH do Brasil ou pelo Portal de Serviços Senatran, que traz mais detalhe; **empresas e frotas consultam exclusivamente pelo Portal**. Nenhum dos dois recebe pagamento.
- **Escala da operação:** segundo o Ministério dos Transportes e o Serpro, a solução foi construída em três meses, com 27 organizações envolvidas, e já processou mais de 200 milhões de registros de passagem do passivo do sistema, com cerca de 10 milhões de novas passagens somente em agosto de 2026.
- **Regime de transição:** prazo excepcional de 200 dias contados da publicação da Deliberação CONTRAN nº 277/2026, em 29/04/2026, encerrando em **16/11/2026**. Para passagens feitas no período, prevalece o prazo mais favorável ao usuário. Quitar dentro do prazo cancela os processos de infração, exclui penalidade e pontuação e, se a multa já tinha sido paga, autoriza pedido de revisão e restituição.
- **Homologação:** a mesma Deliberação concedeu 100 dias para homologação dos sistemas de livre passagem junto à Senatran. Sistema não homologado não pode ser usado para os fins do art. 115, § 10, do Código de Trânsito Brasileiro, o que afasta a infração do art. 209-A, conforme a Portaria Senatran nº 442/2025.
- **Meios de pagamento aceitos:** deliberadamente não publicados por canal. A Resolução CONTRAN nº 1.013/2024 admite quaisquer canais válidos de recebimento e cada concessionária define o próprio cardápio, que muda com frequência. A regra da casa vale aqui: dado perecível fica na origem.
- Nenhuma mudança na contagem nacional: seguem **74 pórticos** em operação, em 26 rodovias, 15 concessionárias e 7 estados.

---

## [0.2.0], 2026-08-26

Base de entendimento. O repositório ganha as páginas que explicam o sistema, definem o vocabulário, registram o que muda e apresentam quem publica.

### Adicionado

- **[`O-QUE-E-FREE-FLOW.md`](O-QUE-E-FREE-FLOW.md)**, a explicação completa do sistema: como o pórtico identifica o veículo, o que muda com tag e sem tag, prazo de pagamento, descontos DBT e DUF, consequências do não pagamento e por que o país está trocando a praça pelo pórtico.
- **[`docs/glossario.md`](docs/glossario.md)**, com 41 verbetes do pedágio eletrônico, de ANPR e RFID a trecho tarifário e Vale-Pedágio, incluindo os termos da Resolução ANTT nº 6.079/2026.
- **[`docs/novidades.md`](docs/novidades.md)**, página viva com a linha do tempo do Free Flow no Brasil, uma nota por fato com data e fonte oficial, a tabela de próximas datas a observar e as regras vigentes.
- **[`SEM-PARAR.md`](SEM-PARAR.md)**, a página de identidade do repositório: história desde 2000, verticais da plataforma, cobertura, governança regulatória e a lista de canais oficiais da marca.
- Seção **Conteúdos deste repositório** no README, com link direto para cada página.

### Alterado

- **`dados/rodovias-free-flow.csv`** passa de 43 para 44 linhas, com a inclusão da **MT-130**, entre Primavera do Leste e Paranatinga, com status `previsto`.
- **`dados/concessionarias-free-flow.csv`** passa de 22 para 23 linhas, com a inclusão da **Concessionária de Rodovias Rota dos Grãos**.
- **`dados/README.md`**: a definição de `status = previsto` e a de `inicio_operacao` passam a contemplar trechos com data de início já anunciada.
- Correção do endereço do repositório no badge de última atualização e nos blocos "Como citar" do README e do dicionário de dados.

### Notas de dado

- **MT-130 (Rota dos Grãos):** a concessionária anunciou o início da cobrança por pórtico para **10/10/2026**, com seis pórticos substituindo as duas praças físicas do trecho. Registrada como `previsto`, com a data em `inicio_operacao`. Quando a cobrança começar, Mato Grosso será o oitavo estado com Free Flow ativo.
- **Sistema Anchieta-Imigrantes:** revalidado em 26/08/2026, segue **adiado e sem nova data**, com o ponto de cobrança da subida da Imigrantes mantido após o km 38.
- **App CNH do Brasil:** confirmada a disponibilidade da consulta de passagens desde 24/08/2026, e o marco de **17/11/2026**, quando tarifas em aberto voltam a poder gerar auto de infração.
- Nenhuma mudança na contagem de pórticos em operação: seguem **74 pórticos**, em 26 rodovias, 15 concessionárias e 7 estados.

---

## [0.1.0], 2026-08-25

Primeira versão pública do repositório de Free Flow e Tag de Pedágio do Sem Parar. Fundação: hub, infraestrutura e as três bases de dados iniciais.

### Adicionado

- **README**, o hub do projeto, com a tabela nacional de rodovias com Free Flow, guia de pagamento, seção de Tag de Pedágio, FAQ com 10 perguntas e a seção de dados abertos.
- **`dados/rodovias-free-flow.csv`** com 43 rodovias mapeadas: 26 com Free Flow ativo, somando 74 pórticos em operação, e 17 com operação prevista ou adiada.
- **`dados/concessionarias-free-flow.csv`** com 22 concessionárias, sendo 15 com Free Flow ativo, incluindo grupo econômico, plataforma de pagamento, canais e situação.
- **`dados/canais-oficiais-pagamento.csv`** com 29 canais oficiais de consulta e pagamento verificados um a um, com nível de verificação declarado. É a base da camada anti-golpe.
- **`dados/README.md`**, o dicionário de dados, com significado, formato e valores aceitos de cada coluna.
- Infraestrutura do repositório: `LICENSE` (CC BY 4.0), `CONTRIBUTING.md` e `CODE_OF_CONDUCT.md`.
- Banner do projeto em `.github/assets/banner.svg`, nas cores oficiais da marca.

### Cobertura desta versão

Rodovias com Free Flow em operação em 7 estados: SP, PR, MG, GO, RS, RJ e RO.

### Notas de dado

- Levantamento com data de corte em 2026-08-25, a partir do painel oficial da ANTT, dos portais das agências estaduais (ARTESP, AGERGS e DER-MG) e dos sites das concessionárias.
- **Sistema Anchieta-Imigrantes (SP-150 e SP-160):** registrado como adiado. O início foi adiado em 27/07/2026 sem nova data, e o pórtico da subida da Imigrantes foi realocado do km 29 para a região do km 38, com ponto exato ainda em estudo. As praças físicas de Riacho Grande e Piratininga seguem em operação.
- **Via Campo (Lote 5, PR):** registrada como adiada. O próprio site da concessionária informa que o sistema está em homologação, sem previsão de início da cobrança por pórticos.
- **FreeWay (BR-116/290, RS):** registrada como prevista, não ativa. É uma confusão comum causada pelo nome comercial da rodovia. A conversão das praças da CCR ViaSul segue em estudo, sem prazo.
- **Divergências de quilometragem** entre o cadastro da ANTT e as concessionárias, nos casos de BR-381 em João Monlevade, BR-376 em Mauá da Serra e PR-445 em Tamarana, foram resolvidas em favor do valor da ANTT, com a divergência anotada no campo de trecho.
- Nenhum valor de tarifa, mensalidade ou percentual de desconto é armazenado nas bases. Apenas o link da tabela tarifária oficial de cada concessionária.

### Contexto regulatório vigente nesta versão

- **Resolução ANTT nº 6.079/2026**, publicada em 27/03/2026, que regulamenta o sistema de livre passagem nas rodovias federais concedidas.
- **Deliberação CONTRAN nº 277/2026**, regra de transição com prazo até 16/11/2026 para regularização de tarifas em aberto sem as penalidades de trânsito. A tarifa continua devida.
- **App CNH do Brasil** com consulta de passagens de Free Flow disponível desde 24/08/2026, na versão 7.3.0 ou superior.
