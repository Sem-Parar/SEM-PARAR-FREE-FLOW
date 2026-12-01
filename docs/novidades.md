# Novidades do Free Flow no Brasil (atualização contínua)

**Esta é a linha do tempo do pedágio eletrônico brasileiro: cada mudança confirmada em pórtico, prazo ou regra entra aqui com data, resumo e fonte oficial linkada.** As notas ficam em ordem do mais recente para o mais antigo. Mudanças de status de rodovia entram em até 72 horas após o fato confirmado, e a base de dados é corrigida no mesmo movimento.

> Última verificação em 1º de dezembro de 2026.
> Parte do repositório [Free Flow e Tag de Pedágio, pelo Sem Parar](../README.md). Termos técnicos estão no [glossário](glossario.md), a cronologia consolidada em [História do Free Flow no Brasil](historia-do-free-flow-no-brasil.md) e o método de levantamento em [Metodologia e fontes](metodologia-e-fontes.md).

---

## O que está valendo agora, em três linhas

1. **109 pórticos de cobrança em operação**, em 36 rodovias, 20 concessionárias e 8 estados: GO, MG, MT, PR, RJ, RO, RS e SP. O mais novo é o Sistema Anchieta-Imigrantes, desde 1º de dezembro de 2026.
2. **A janela de regularização sem penalidade de trânsito terminou em 16 de novembro de 2026, sem prorrogação.** Desde 17 de novembro, tarifa não paga no prazo volta a gerar a infração do art. 209-A.
3. **O app CNH do Brasil já mostra passagens de Free Flow**, de rodovias federais, estaduais e municipais integradas.
4. **A Senatran começou a homologar os sistemas**, e sistema não homologado não gera a infração do art. 209-A. A lista está em [Homologação do Free Flow pela Senatran](homologacao-senatran-free-flow.md).

---

## 2026

### 1º de dezembro de 2026: o Sistema Anchieta-Imigrantes começa a cobrar

À 0h de 1º de dezembro de 2026, a **Ecovias dos Imigrantes** passou a cobrar em **quatro pórticos**: dois no **km 33 da Via Anchieta**, um por sentido, um no **km 29 da Rodovia dos Imigrantes**, sentido litoral, e um no **km 37,3**, sentido capital. As praças de **Riacho Grande** e **Piratininga** deixaram de cobrar e ficam no lugar, por enquanto, como apoio à Operação Comboio. O total nacional vai a **109 pórticos**, em **36 rodovias** e **20 concessionárias**, e São Paulo, a 42.

**O que muda para quem dirige.** A tarifa, antes cobrada só na descida, agora é dividida entre descida e subida. Segundo a concessionária, **não há desconto para usuário frequente**: os pórticos mantêm as condições das praças. Sem tag, o prazo é de 30 dias, por Pix ou cartão, a partir da página oficial da concessionária ou nos totens. Motos seguem isentas. E quem pagou a descida nas praças entre 15 e 30 de novembro **não paga a subida** até 28 de fevereiro de 2027, sem cadastro.

**Por que só agora entra na contagem.** A ARTESP autorizou o início em reunião do Conselho Diretor de 27 de novembro, e a ata saiu no Diário Oficial do Estado em 30 de novembro. A confirmação de que a cobrança começou veio da própria concessionária, que passou a listar os quatro pórticos como em operação, e do portal Siga Fácil, atualizado depois da 0h. Foram cinco meses de adiamentos desde a primeira data, 1º de julho.

Fonte: [Ecovias Imigrantes, Free Flow](https://freeflow.ecovias.com.br/onde-tem-pedagio-eletronico-no-sistema-ecovias/ecovias-imigrantes/), [Ecovias, dúvidas do Free Flow](https://freeflow.ecovias.com.br/duvidas/), [Siga Fácil](https://www.sigafacil.sp.gov.br), [Atlas Público, sobre a ata da ARTESP](https://atlaspublico.com.br/estados/sp/noticias/artesp-autoriza-free-flow-no-sistema-anchieta-imigrantes-em-106260) e [Metrópoles](https://www.metropoles.com/sao-paulo/free-flow-comeca-a-operar-no-sistema-anchieta-imigrantes-nesta-terca-feira). Afeta: [Free Flow no Sistema Anchieta-Imigrantes](../rodovias/free-flow-anchieta-imigrantes.md), [Free Flow em São Paulo](../estados/free-flow-sp.md), [Free Flow da Ecovias](../concessionarias/free-flow-ecovias.md), [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv) e [`dados/tags-aceitas-free-flow.csv`](../dados/tags-aceitas-free-flow.csv).

### 30 de novembro de 2026: a ARTESP autoriza o pórtico de Colina, ainda sem confirmação do início

A **Deliberação ARTESP nº 927**, aprovada na reunião do Conselho Diretor de 30 de novembro, autorizou a **Ecovias Noroeste Paulista** a começar a cobrar em **Colina**, na **SP-326**, em 1º de dezembro de 2026, com um pórtico por sentido, nos km 407+300 e 407+600, no lugar da praça física.

**Autorização ainda não é cobrança confirmada.** Até a revisão de 1º de dezembro, nenhuma fonte posterior ao início confirmava que o pórtico estava cobrando, e o portal Siga Fácil não listava Colina em operação. Por isso o ponto segue fora da contagem, como `anunciado` na linha do tempo, e entra assim que houver confirmação.

Fonte: [Atlas Público, sobre a ata da ARTESP](https://atlaspublico.com.br/estados/sp/noticias/artesp-autoriza-cobranca-free-flow-em-colina-a-partir-de-1-106261). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [Free Flow da Ecovias](../concessionarias/free-flow-ecovias.md).

### 10 a 16 de novembro de 2026: o Rodoanel Norte perde e recupera a homologação

A **Portaria Senatran nº 982**, publicada em 10 de novembro de 2026, **revogou a homologação** do sistema de Free Flow da Concessionária Rodoanel Norte SPE S.A., a **Via SP Serra**. A **Portaria nº 993**, publicada em 16 de novembro, **homologou o sistema de novo**. A portaria de revogação não declara o motivo.

**O que isso muda.** A tarifa do Rodoanel Norte continuou devida. O que a homologação decide é se o registro da passagem serve para a infração do art. 209-A, e a nova portaria diz que o envio do histórico de passagens não convalida, por si, autos de infração. É o primeiro caso de homologação revogada desde que a Senatran começou a publicá-las.

Fonte: [Portaria Senatran nº 982/2026](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/portarias/2026/portaria9822026.pdf) e [Portaria Senatran nº 993/2026](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/portarias/2026/portaria9932026.pdf). Afeta: [Homologação do Free Flow pela Senatran](homologacao-senatran-free-flow.md), [Free Flow no Rodoanel Norte](../concessionarias/free-flow-rodoanel-norte.md), [`dados/homologacao-senatran-free-flow.csv`](../dados/homologacao-senatran-free-flow.csv) e [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv).

### 23 de outubro de 2026: a Senatran homologa o sistema da Elovias

A **Portaria Senatran nº 883**, de 14 de outubro de 2026, publicada em edição extra do Diário Oficial de 23 de outubro, homologou o sistema de Free Flow da **Elovias**, que começaria a cobrar no km 831 da BR-040, em Simão Pereira (MG), em 16 de novembro. A portaria não constava da revisão anterior deste repositório e foi localizada na varredura de 1º de dezembro. É a décima sexta homologação da base.

Fonte: [Portaria Senatran nº 883/2026](https://www.gov.br/transportes/pt-br/assuntos/transito/arquivos-senatran/portarias/2026/portaria8832026.pdf). Afeta: [Homologação do Free Flow pela Senatran](homologacao-senatran-free-flow.md), [Free Flow em Minas Gerais](../estados/free-flow-mg.md) e [`dados/homologacao-senatran-free-flow.csv`](../dados/homologacao-senatran-free-flow.csv).

### 17 de novembro de 2026: a janela de regularização termina sem prorrogação

O prazo aberto pela **Deliberação CONTRAN nº 277/2026** terminou em **16 de novembro de 2026**, e nenhum ato do CONTRAN ou do Ministério dos Transportes o prorrogou. Desde **17 de novembro de 2026** vale a regra ordinária: a tarifa não paga dentro do prazo volta a poder gerar a infração do **art. 209-A** do Código de Trânsito Brasileiro, grave, com 5 pontos na CNH.

**O que segue valendo.** A tarifa em aberto continua devida e pagá-la continua sendo o primeiro passo. Quem passou por um pórtico há menos de 30 dias ainda está dentro do prazo normal. E a nova contagem do art. 7º da Resolução CONTRAN nº 1.013/2024, que conta os 30 dias da confirmação do processamento do registro, não acabou com a janela: ela segue em vigor.

Fonte: [SBT News](https://sbtnews.sbt.com.br/noticia/brasil/free-flow-motoristas-tem-ate-hoje-para-cancelar-multas) e [InfoMoney](https://www.infomoney.com.br/brasil/free-flow-prazo-quitar-pedagios-atrasados-sem-multa/). Afeta: [`dados/base-legal-free-flow.csv`](../dados/base-legal-free-flow.csv), [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv), [Não paguei o Free Flow](nao-paguei-e-agora.md), [Multa do Free Flow](multa-free-flow.md), [Prazo para pagar o Free Flow](prazo-e-encargos.md) e [Base legal do Free Flow](../BASE-LEGAL-DO-FREE-FLOW.md).

### 16 de novembro de 2026: a BR-040 começa a cobrar em Simão Pereira

O pórtico da **Elovias** no **km 831 da BR-040, em Simão Pereira (MG)**, começou a cobrar à 0h de 16 de novembro de 2026, no lugar da praça física do km 819,3, no mesmo município. É o primeiro Free Flow da BR-040 e da Zona da Mata mineira. O total nacional vai a **105 pórticos de cobrança**, em **34 rodovias** e **19 concessionárias**, e Minas Gerais, a **nove pórticos**.

**Como pagar.** Com tag, a cobrança é automática. Sem tag, em até 30 dias, no [pedagioeletronico.elovias.com.br](https://pedagioeletronico.elovias.com.br), no aplicativo da Elovias ou nos totens de quatro bases de atendimento da concessionária. A regra da moto nesse pórtico ainda não foi confirmada em fonte oficial.

Fonte: [Metrópoles](https://www.metropoles.com/minas-gerais/pedagio-free-flow-comeca-a-funcionar-na-br-040-em-mg-veja-como-pagar). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv), [`dados/tags-aceitas-free-flow.csv`](../dados/tags-aceitas-free-flow.csv), [Free Flow em Minas Gerais](../estados/free-flow-mg.md) e [Free Flow por município](../FREE-FLOW-POR-MUNICIPIO.md).

### 5 de novembro de 2026: a ANTT autoriza o Free Flow da BR-040, e a Elovias marca o início para 16 de novembro

A **ANTT** autorizou, pela **Deliberação nº 310, de 4 de novembro de 2026**, publicada no dia seguinte, a cobrança por Free Flow no ponto **P3A, no km 831 da BR-040, em Simão Pereira (MG)**. O início fica para até dez dias depois do ato e depende do relatório da comissão que confere as obras iniciais. A **Elovias** confirmou o começo para **0h de 16 de novembro de 2026**.

**A praça sai no mesmo momento em que o pórtico entra.** A autorização veda a operação simultânea dos dois pontos: a praça física P3, do km 819,3, é desativada quando o pórtico começa a cobrar. Até lá ela segue cobrando do jeito tradicional, e **não existe cobrança por pórtico na BR-040**. O canal oficial, [pedagioeletronico.elovias.com.br](https://pedagioeletronico.elovias.com.br), já aceita cadastro do veículo.

**Por que o status é `previsto`, e não `ativo`.** O mesmo início já foi adiado uma vez, no próprio dia 4 de novembro. Este repositório muda o status quando a cobrança começa, e não quando ela é anunciada.

Fonte: [Diário do Transporte](https://diariodotransporte.com.br/2026/11/06/antt-libera-novo-pedagio-eletronico-na-br-040-formaliza-concessao-de-502-km-a-116-sertoes-e-avanca-em-leilao-de-rodovia-com-r-108-bilhoes-previstos/) e [Mobilidade BH](https://mobilidadebh.com.br/br-040-pedagio-free-flow-comeca-operar-16-novembro/). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv), [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv), [`dados/canais-oficiais-pagamento.csv`](../dados/canais-oficiais-pagamento.csv) e [Free Flow em Minas Gerais](../estados/free-flow-mg.md).

### 4 de novembro de 2026: a Ecovias estima começar a Anchieta-Imigrantes até 14 de dezembro

A **Ecovias dos Imigrantes** passou a estimar o início do Free Flow no **Sistema Anchieta-Imigrantes** para **até 14 de dezembro de 2026**, data de abertura da Operação Verão. A cobrança, hoje concentrada na praça do sentido litoral, passa a ser dividida entre descida e subida.

**É estimativa, não data confirmada.** O início depende de testes, homologação e autorização da ARTESP. Até lá as praças físicas seguem cobrando, o status continua `adiado`, e qualquer cobrança de Free Flow nessas rodovias é motivo de desconfiança.

Fonte: [Canaltech](https://canaltech.com.br/carros/agora-vai-ecovias-tem-nova-data-para-estreia-do-pedagio-sem-cancela-na-imigrantes/) e [Estradas](https://estradas.com.br/pedagio-free-flow-no-sistema-anchieta-imigrantes-deve-comecar-em-dezembro/). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [Free Flow no Sistema Anchieta-Imigrantes](../rodovias/free-flow-anchieta-imigrantes.md).

### 4 de novembro de 2026: o Free Flow da BR-040 é adiado no dia em que começaria

A **Elovias** adiou o início do pórtico do **km 831, em Simão Pereira (MG)**, que estava anunciado para 4 de novembro de 2026. Segundo a concessionária, o sistema está na fase final de implantação e depende de trâmites administrativos. Naquele dia não havia nova data. A autorização da ANTT e a data de 16 de novembro estão na nota de 5 de novembro.

**O que muda para quem dirige, por enquanto nada.** A praça física do km 819,3 segue cobrando do jeito tradicional, e **não existe cobrança por pórtico na BR-040**. O canal oficial, [pedagioeletronico.elovias.com.br](https://pedagioeletronico.elovias.com.br), já aceita cadastro do veículo. É o segundo caso no ano de inauguração adiada às vésperas, depois do Sistema Anchieta-Imigrantes, e a razão de este repositório tratar anúncio como promessa até a cobrança começar.

Fonte: [Itatiaia](https://www.itatiaia.com.br/juizdefora/br-040-adiado-funcionamento-do-sistema-flee-flow-na-zona-da-mata/). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv), [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [Free Flow em Minas Gerais](../estados/free-flow-mg.md).

### 1º de novembro de 2026: Pirangi e Monte Alto trocam a praça pelo pórtico

A **Ecovias Noroeste Paulista** passou a cobrar por pórtico em dois pontos que antes tinham praça física: **Pirangi**, na **SP-351** (km 184+281), e **Monte Alto**, na **SP-323** (km 19+081). Os pórticos substituem as praças, sem criar ponto novo de cobrança. A concessionária vai a **seis pórticos**, e São Paulo, a **38**.

O próximo já tem data anunciada: **Colina**, na **SP-326** (km 407+479), em **1º de dezembro de 2026**. Até lá não há cobrança por pórtico nesse ponto. Sem tag, o prazo é de 30 dias corridos, no mesmo canal das outras rodovias da concessionária.

Fonte: [ACidade ON](https://www.acidadeon.com/campinas/cotidiano/pedagio-free-flow-comeca-a-cobrar-em-2-cidades-no-interior-de-sp-a-partir-de-hoje-veja-pontos/). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [Free Flow da Ecovias](../concessionarias/free-flow-ecovias.md), [Free Flow em São Paulo](../estados/free-flow-sp.md) e [Free Flow por município](../FREE-FLOW-POR-MUNICIPIO.md).

### 29 de outubro de 2026: o pórtico da Imigrantes sentido capital é instalado no km 37,3

A **Ecovias dos Imigrantes** instalou o pórtico da **Imigrantes no sentido capital**, no **km 37,3**. É o ponto que substitui o km 29, abandonado em julho para preservar os deslocamentos locais do Pós-Balsa, em São Bernardo do Campo; a estrutura do km 29 segue no local, apenas monitorando o tráfego.

**Instalação não é cobrança.** O Sistema Anchieta-Imigrantes segue **sem data**. A concessionária mira o começo da Operação Verão, mas o início depende de testes e de autorização da ARTESP. Até lá as praças físicas continuam cobrando, e qualquer cobrança de Free Flow nessas rodovias é motivo de desconfiança.

Fonte: [Brasil em Folhas](https://brasilemfolhas.com.br/2026/11/rodovias-anchieta-e-imigrantes-terao-pedagio-free-flow-ate-dezembro/). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv) e [Free Flow no Sistema Anchieta-Imigrantes](../rodovias/free-flow-anchieta-imigrantes.md).

### 14 de outubro de 2026: a Rota da Integração começa a cobrar nas MT-020 e MT-326

A **CS Rodovias Rota da Integração** começou a cobrar à zero hora de 14 de outubro de 2026 em **seis pórticos**: cinco na **MT-020** (km 403, 464, 516, 597 e 640) e um na **MT-326** (km 190), no trecho de 308,4 quilômetros entre **Paranatinga, Campinápolis, Água Boa e Canarana**. A concessionária não publica o município de cada pórtico.

**Aqui a moto paga**, ao contrário da BR-364 no mesmo estado. Sem tag, o prazo é de **30 dias corridos**, pelo site, pelo app ou nos totens das SAU dos km 472 e 638 da MT-020.

Fonte: [CS Rodovias Rota da Integração](https://csrodoviasrotadaintegracao.com.br/). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv) e [Free Flow em Mato Grosso](../estados/free-flow-mt.md).

### 10 de outubro de 2026: a MT-130 começa a cobrar em seis pórticos

A **Rota dos Grãos** começou a cobrar em **seis pórticos** na **MT-130**, entre **Primavera do Leste e Paranatinga**, do km 133,6 ao km 247,7, no lugar das duas praças físicas. É a primeira concessão estadual de Mato Grosso com Free Flow, e o anúncio de 24 de agosto se cumpriu na data marcada. O sistema foi homologado pela Senatran na **Portaria nº 738/2026**, publicada em 18 de setembro.

Como na Rota da Integração, **a moto paga**: a tabela de tarifas traz valor para motocicleta em cada pórtico. Sem tag, o prazo é de 30 dias.

Fonte: [Rota dos Grãos, tarifas](https://rotadosgraos130.com.br/tarifas/) e [Brasil em Folhas](https://www.brasilemfolhas.com.br/2026/10/mt-130-inicia-pedagio-eletronico-free-flow-com-seis-porticos/). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/homologacao-senatran-free-flow.csv`](../dados/homologacao-senatran-free-flow.csv), [Free Flow em Mato Grosso](../estados/free-flow-mt.md) e [Homologação do Free Flow pela Senatran](homologacao-senatran-free-flow.md).

### 8 de outubro de 2026: a ANTT apresenta o portal de pagamento em audiência pública

Na sessão da **Audiência Pública nº 14/2026**, a ANTT apresentou o desenho de um **portal para direcionar os pagamentos de Free Flow**, a ser escolhido em edital entre soluções das concessionárias, desenvolvido e testado por cerca de 22 meses. Se der certo, a própria agência passa a operá-lo. O edital é publicado depois da audiência.

**O que muda para quem dirige, nada por enquanto.** Até haver portal, o pagamento continua no canal de cada concessionária, e não existe site único nacional para pagar Free Flow.

Fonte: [Agência iNFRA](https://agenciainfra.com/blog/?p=48718). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv).

### 30 de setembro de 2026: a Elovias publica o canal de pagamento do Free Flow da BR-040

A **Elovias** colocou no ar o canal oficial de pagamento do pórtico do **km 831, em Simão Pereira (MG)**, em [pedagioeletronico.elovias.com.br](https://pedagioeletronico.elovias.com.br), antes do início da cobrança. A página traz consulta por placa, conta única para acompanhar pendências e adicionar crédito, pagamento por Pix e por cartão e um aplicativo próprio da concessionária.

**Canal publicado não é cobrança iniciada.** A operação segue **anunciada para 4 de novembro de 2026**, e até lá a praça física do km 819,3 continua cobrando do jeito tradicional. Concessionária abrir o canal semanas antes da estreia é o comportamento esperado, porque o motorista precisa encontrar o endereço certo antes de precisar dele. O que não é esperado é cobrança lançada antes da data anunciada.

Esta nota corrige a de 9 de setembro de 2026, que registrava que os canais ainda não haviam sido divulgados.

Fonte: [Pedágio Eletrônico Elovias](https://pedagioeletronico.elovias.com.br). Afeta: [`dados/canais-oficiais-pagamento.csv`](../dados/canais-oficiais-pagamento.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv) e [Free Flow em Minas Gerais](../estados/free-flow-mg.md).

### 25 de setembro de 2026: o TCU mantém a cobrança na BR-060/364 e arquiva a representação

O **Tribunal de Contas da União** negou, por unanimidade do plenário e sob relatoria do ministro Benjamin Zymler, o pedido para suspender a cobrança em livre passagem nas **BR-060 e BR-364**, entre Goiás e Mato Grosso. A decisão foi publicada no Diário Oficial da União em **25 de setembro de 2026**, e o processo foi arquivado.

A representação era do deputado federal Rodrigo da Zaeli (PL-MT) contra a **Deliberação ANTT nº 248/2026**, o ato que autorizou o início da cobrança nos cinco pórticos da **Concessionária Rota Agro MT-GO**, a Way-364. O tribunal não encontrou indício de irregularidade e registrou que acolher a cautelar significaria, na prática, submeter a eficácia do ato regulatório a uma chancela prévia do controle externo, o que considerou incompatível com as competências do controle externo.

**O que muda para quem dirige, nada.** A cobrança começou em 7 de setembro de 2026 e segue valendo nos mesmos cinco pontos. O que muda é o risco: o único questionamento judicial ou de controle conhecido sobre o trecho mais novo do país foi encerrado.

Fonte: [Fatos de Mato Grosso](https://www.fatosdematogrosso.com.br/geral/tcu-rejeita-pedido-de-deputado-de-mt-e-mantem-pedagio-eletronico-na-br-364/16564). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv), [História do Free Flow no Brasil](historia-do-free-flow-no-brasil.md), [Free Flow em Goiás](../estados/free-flow-go.md) e [Free Flow em Mato Grosso](../estados/free-flow-mt.md).

### 21 de setembro de 2026: projeto de lei na Alesp propõe aviso a cada passagem por pórtico

Um projeto de lei apresentado na **Assembleia Legislativa de São Paulo** em 21 de setembro de 2026, de autoria do deputado estadual Rogério Nogueira (PSD), obrigaria as concessionárias de rodovias estaduais paulistas a comunicar o proprietário do veículo por meio eletrônico depois de cada passagem validada por pórtico, com ou sem tag. A mensagem traria placa, data, hora, rodovia, pórtico, sentido, valor da tarifa, se houve pagamento automático e, havendo débito, o prazo e os canais oficiais.

**Está em tramitação e não é norma.** Depende de aprovação na Casa e de sanção ou veto. Entra aqui porque, se avançar, mexe no ponto que mais gera reclamação no modelo: o motorista sem tag que só descobre a passagem quando procura. Hoje o dever de comunicar já existe na Resolução CONTRAN nº 1.013/2024, em termos mais gerais.

Fonte: [Correio da Manhã](https://www.correiodamanha.com.br/nacional/sao-paulo/estado-de-sao-paulo/2026/09/320828-projeto-de-lei-preve-aviso-a-motorista-sobre-cobranca-de-pedagio-free-flow.html). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [Base legal do Free Flow](../BASE-LEGAL-DO-FREE-FLOW.md).

### 9 de setembro de 2026: a Elovias começa a obra do primeiro Free Flow da BR-040

A **Elovias**, que administra 218,9 quilômetros da BR-040/495 entre Juiz de Fora e o Rio de Janeiro desde novembro de 2025, começou a instalar um pórtico de Free Flow no **km 831, em Simão Pereira (MG)**. A operação está **anunciada para 4 de novembro de 2026**, e o pórtico substitui a praça física do km 819,3, no mesmo município.

**Por que o pórtico não ficou onde o contrato mandava.** O ponto previsto era o km 3, em Comendador Levy Gasparian, no Rio de Janeiro. A prefeitura fluminense apontou impacto sobre cerca de dois mil moradores, e as duas cidades fecharam acordo numa audiência de conciliação do Ministério Público Federal, com a ANTT e a concessionária, levando a estrutura para o km 831, ainda em Minas.

**O que muda para quem dirige, por enquanto nada.** Até a data anunciada a praça do km 819,3 segue cobrando do jeito tradicional, e **não existe cobrança por pórtico na BR-040**. A Elovias publicou o canal oficial de pagamento em 30 de setembro de 2026, e a nota daquele dia traz o endereço. Mensagem pedindo pagamento de Free Flow na BR-040 antes do início da operação é motivo de desconfiança.

Fonte: [Elovias](https://elovias.com.br/noticias/elovias-inicia-obras-para-implantacao-do-free-flow-na-br-040-operacao-do-novo-sistema-comeca-em-novembro). Afeta: [Free Flow em Minas Gerais](../estados/free-flow-mg.md), [Concessionárias com Free Flow no Brasil](../CONCESSIONARIAS-FREE-FLOW.md), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv), [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv) e [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv).

### 7 de setembro de 2026: Mato Grosso entra no mapa, e Goiás ganha a segunda concessão

À **zero hora de 7 de setembro de 2026**, a **Concessionária Rota Agro MT-GO**, a Way-364, começou a cobrar em **cinco pórticos** ao longo dos 490,06 quilômetros das **BR-060 e BR-364** entre Rio Verde, em Goiás, e Rondonópolis, em Mato Grosso. Três pórticos ficam em solo goiano e dois em mato-grossense, o que faz de **Mato Grosso o oitavo estado** com Free Flow ativo no país, um mês antes do previsto pela MT-130.

A cobrança foi autorizada pela **Deliberação ANTT nº 248/2026**, aprovada na 1.040ª Reunião de Diretoria Pública de 27 de agosto e publicada no DOU de 31 de agosto, depois de vistoria presencial da Agência nos trechos concedidos. A autorização determinou o início em dez dias, e a concessionária rodou **marcha branca desde 28 de agosto**, com os veículos passando pelos pórticos sem cobrança.

**O que muda para quem dirige.** A concessão é **100% eletrônica**, sem nenhuma praça com cancela. **Motocicletas são isentas em todo o trecho.** O prazo sem tag é de **30 dias**, e os canais são o site da concessionária, o app WayRodovias, os totens das bases SAU e três postos credenciados, em Rio Verde, Mineiros e Pedra Preta. Quem faz a viagem inteira cruza os cinco pontos e paga cinco tarifas.

**A atenção que este trecho exige.** A BR-060 passou a ter **dois operadores de Free Flow em Goiás**, a Rota Verde no trecho de Goiânia a Rio Verde e a Way-364 de Rio Verde a Jataí, com canais de pagamento diferentes. O que separa as duas é o quilômetro, não a rodovia.

**Uma divergência registrada.** A Deliberação nº 248/2026 nomeia como Jataí a praça P2, no km 258,66 da BR-364, e a concessionária e a imprensa local situam o ponto em Mineiros. Enquanto as fontes não convergem, o registro fica sob os dois nomes.

Fonte: [Deliberação ANTT nº 248/2026](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&tipo=DLB&numeroAto=00000248&seqAto=000&valorAno=2026&orgao=DG%2FANTT%2FMT&cod_modulo=623&cod_menu=9230) e [Way-364](https://way364.com.br). Afeta: [Free Flow em Mato Grosso](../estados/free-flow-mt.md), [Free Flow em Goiás](../estados/free-flow-go.md), [Free Flow por município](../FREE-FLOW-POR-MUNICIPIO.md), [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv) e [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv).

### 3 de setembro de 2026: a ANTT aprova dois editais de concessão com Free Flow

Na 102ª Reunião Extraordinária de Diretoria, a ANTT aprovou por unanimidade os editais de duas concessões federais novas. A **Rota 2 de Julho**, pela **Deliberação ANTT nº 262/2026**, reúne 653,3 quilômetros da BR-324, de Salvador a Feira de Santana, e da BR-116, de Feira de Santana à divisa com Minas Gerais, e é a **primeira concessão rodoviária federal concebida para operar integralmente em Free Flow**. A **Rota Agro Central**, pela **Deliberação ANTT nº 263/2026**, soma 887,6 quilômetros da BR-070, da BR-174 e da BR-364, entre Cuiabá e Vilhena, e o edital fixa diretrizes para a implantação do sistema.

**Os leilões** estão marcados para 17 de dezembro de 2026, a Rota Agro Central, e 18 de dezembro de 2026, a Rota 2 de Julho, ambos na B3.

**Edital aprovado não é cobrança.** Nenhum dos dois trechos tem pórtico hoje, e o Free Flow só começa depois do leilão, da assinatura do contrato e do cronograma que ele fixar. A notícia confirma a tendência que as concessões recentes já mostravam: o pedágio eletrônico deixou de ser conversão de praça antiga e virou desenho de origem das concessões novas.

Fonte: [ANTT, edital da Rota 2 de Julho](https://www.gov.br/antt/pt-br/assuntos/noticias-defeso-eleitoral/antt-aprova-edital-da-rota-2-de-julho-para-concessao-de-653-3-quilometros-de-rodovias-na-bahia), [Deliberação ANTT nº 263/2026](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&tipo=DLB&numeroAto=00000263&seqAto=000&valorAno=2026&orgao=DG%2FANTT%2FMT&cod_modulo=623&cod_menu=9230) e [pauta da 102ª Reunião Extraordinária](https://portal.antt.gov.br/reuniao/-/asset_publisher/9NmL6MbUt7f1/content/id/7220203/102-reuniao-extraordinaria-de-diretoria). Afeta: [Onde o Free Flow ainda vai chegar](../README.md#onde-o-free-flow-ainda-vai-chegar), [Free Flow em Mato Grosso](../estados/free-flow-mt.md), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv) e [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv).

### 27 de agosto de 2026: a ANTT abre a audiência pública dos meios de pagamento

A Diretoria Colegiada da ANTT **aprovou**, na 1.040ª Reunião de Diretoria Pública, a abertura da audiência pública que havia anunciado três dias antes. Ela virou a **Audiência Pública nº 14/2026**, criada pela **Deliberação ANTT nº 247/2026** e divulgada no DOU de 31 de agosto.

**O que está em discussão.** A minuta de **Edital de Sandbox Regulatório de Interoperabilidade do Sistema de Livre Passagem**, e seus anexos. O experimento quer testar um portal em que o motorista consulte as passagens de concessionárias diferentes num canal só e escolha como pagar, sem ficar preso ao canal individual de cada concessão. A ANTT vai selecionar uma concessionária e a solução tecnológica proposta por ela para operar o portal, e outras concessionárias e empresas de meios de pagamento poderão aderir como parceiras. Cada concessionária continua titular da tarifa das próprias rodovias, e o portal **não faz custódia dos recursos**.

**As datas.** Contribuições de **8 de setembro até as 23h59 de 23 de outubro de 2026**, horário de Brasília. Sessão pública híbrida em **8 de outubro de 2026**, às 14h, no Auditório Eliseu Resende, em Brasília, com transmissão pelo canal da ANTT no YouTube. A documentação está no ParticipANTT desde 31 de agosto. Dúvidas pelo e-mail `ap014_2026@antt.gov.br`.

**Nada muda hoje para quem dirige.** Prazos, canais e regras de pagamento seguem os de sempre, e estão em [Como pagar o pedágio Free Flow](como-pagar.md). O que está em jogo é o desenho de um teste, e nem o teste começou.

Fonte: [Deliberação ANTT nº 247/2026](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&tipo=DLB&numeroAto=00000247&seqAto=000&valorAno=2026&orgao=DG%2FANTT%2FMT&cod_modulo=623&cod_menu=9230) e [Aviso de Audiência Pública nº 14/2026](https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&tipo=AUD&numeroAto=00000014&seqAto=000&valorAno=2026&orgao=DG%2FANTT%2FMT&cod_modulo=623&cod_menu=9230). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [História do Free Flow no Brasil](historia-do-free-flow-no-brasil.md).

### 27 de agosto de 2026: a ANTT abre tomada de subsídios para revisar a norma da tag

No mesmo dia, e por um caminho diferente, a ANTT publicou no DOU o **Aviso de Tomada de Subsídios nº 4/2026**, para colher contribuições em complemento ao Relatório de Avaliação do Resultado Regulatório do projeto de **revisão da Resolução ANTT nº 4.281/2014**, na Agenda Regulatória 2025-2026.

**Por que ela importa mais do que parece.** A Resolução nº 4.281/2014 é a norma que padroniza a arrecadação eletrônica e cria a figura da AMAP, a Administradora de Meios de Pagamento para Arrecadação de Pedágio. **É ela que garante que uma tag autorizada seja lida em qualquer pórtico federal.** Rever essa resolução é mexer na base da interoperabilidade das tags, e não num experimento.

**As datas.** Contribuições das **9h de 3 de setembro às 18h de 2 de outubro de 2026**, pelo ParticipANTT.

**São dois processos distintos rodando em paralelo**, com números, prazos e objetos próprios. A Audiência Pública nº 14/2026 desenha um experimento de interoperabilidade de pagamento; a Tomada de Subsídios nº 4/2026 reavalia a regra geral que já está em vigor. Quem acompanha o tema precisa dos dois.

Fonte: [ParticipANTT](https://participantt.antt.gov.br) e [ANTTlegis](https://anttlegis.antt.gov.br/). Afeta: [Base legal do Free Flow](../BASE-LEGAL-DO-FREE-FLOW.md), [`dados/base-legal-free-flow.csv`](../dados/base-legal-free-flow.csv) e [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv).

### 25 de agosto de 2026: a Resolução CONTRAN nº 1.028/2026 aprova o regime de transição

O **CONTRAN** publicou no Diário Oficial da União, em 25 de agosto de 2026, a **Resolução nº 1.028/2026**, assinada em 17 de agosto, que **aprova a Deliberação nº 277/2026** e consolida em resolução o regime de transição do Free Flow.

**O que ela confirma.** Que o prazo de 30 dias para pagar a tarifa, para efeito da infração de trânsito, conta da **confirmação do processamento do registro de passagem** junto ao órgão máximo executivo de trânsito da União, e não da passagem em si. E que o prazo de **cem dias** para as concessionárias homologarem seus sistemas conta da publicação da Deliberação nº 277/2026.

**Por que ela importa mesmo sem mudar a regra.** A janela de regularização até 16 de novembro de 2026 e a nova contagem do prazo nasceram numa deliberação, e esta resolução é o ato que lhes deu força de resolução do CONTRAN. Quem cita a norma do prazo cita a Resolução nº 1.013/2024 com a redação da Deliberação nº 277/2026, aprovada por esta.

Fonte: [Resolução CONTRAN nº 1.028/2026](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/resolucoes/resolucao10282026.pdf). Afeta: [`dados/base-legal-free-flow.csv`](../dados/base-legal-free-flow.csv), [Base legal do Free Flow](../BASE-LEGAL-DO-FREE-FLOW.md), [O que é Free Flow](../O-QUE-E-FREE-FLOW.md), [Como pagar o pedágio Free Flow](como-pagar.md) e [História do Free Flow no Brasil](historia-do-free-flow-no-brasil.md).

### 24 de agosto de 2026: o app CNH do Brasil passa a mostrar passagens de Free Flow

O Ministério dos Transportes liberou no app **CNH do Brasil** a consulta integrada das passagens de Free Flow registradas para o veículo, em rodovias federais, estaduais e municipais integradas ao sistema. O caminho no app é Veículos, depois o veículo, depois Pedágio eletrônico. A consulta estreou com **14 concessionárias integradas**, mostra placa, data e local, valor, concessionária, prazo e situação, permite **contestar** uma passagem e envia dois alertas, um em até 24 horas após a passagem e outro cinco dias antes do vencimento. O histórico alcança os últimos cinco anos. O app **não recebe pagamento**: ele identifica a concessionária responsável e encaminha ao canal dela. Pessoas físicas também podem consultar pelo **Portal de Serviços Senatran**, com mais detalhe, e frotas e empresas consultam **exclusivamente** por ele.

A escala ajuda a entender as lacunas: segundo o Ministério e o Serpro, a solução foi construída em três meses, com 27 organizações envolvidas, e já processou mais de 200 milhões de registros de passagem do passivo do sistema, com cerca de 10 milhões de novas passagens só em agosto de 2026.

Na mesma comunicação, o Ministério confirmou o marco de **17 de novembro de 2026**: a partir dessa data, tarifas não quitadas dentro do prazo regulamentar voltam a poder gerar auto de infração, com os processos administrativos seguindo o curso regular previsto no Código de Trânsito Brasileiro.

Fonte: [Ministério dos Transportes](https://www.gov.br/transportes/pt-br/assuntos/noticias-/2026/08/app-cnh-do-brasil-oferece-consulta-ao-free-flow-a-partir-desta-segunda-24) e [Serpro](https://www.serpro.gov.br/menu/noticias/noticias-2026/free-flow). Afeta: [Como consultar o Free Flow no app CNH do Brasil](consulta-app-cnh-do-brasil.md), [Como consultar pela placa](consultar-pela-placa.md) e [`dados/canais-oficiais-pagamento.csv`](../dados/canais-oficiais-pagamento.csv).

### 24 de agosto de 2026: a ANTT anuncia nova etapa regulatória para os meios de pagamento

No mesmo evento de lançamento da consulta pela CNH do Brasil, a **ANTT** apresentou os avanços da agenda do pedágio eletrônico e anunciou a próxima etapa: uma discussão regulatória voltada especificamente às **formas de pagamento** oferecidas ao usuário do Free Flow.

**O que aconteceu depois.** A proposta foi **aprovada pela Diretoria Colegiada em 27 de agosto de 2026** e virou a Audiência Pública nº 14/2026, com contribuições de 8 de setembro a 23 de outubro, exatamente como a Agência havia divulgado. O registro do que foi decidido está na nota de [27 de agosto](#27-de-agosto-de-2026-a-antt-abre-a-audiência-pública-dos-meios-de-pagamento).

Depois da consulta, a Agência pretende avançar para um processo que permita às concessionárias apresentar projetos de meios de pagamento compatíveis com requisitos de confiabilidade, consistência e interoperabilidade. Na mesma apresentação, a ANTT listou como avanços já consolidados a regulamentação definitiva do Free Flow federal, a ampliação do prazo de pagamento de 15 para 30 dias e a criação de um grupo de trabalho de interoperabilidade.

**Nada muda hoje para quem dirige.** Prazos, canais e regras de pagamento seguem os de sempre, e estão em [Como pagar o pedágio Free Flow](como-pagar.md).

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/linha-do-tempo-free-flow.csv`](../dados/linha-do-tempo-free-flow.csv) e [História do Free Flow no Brasil](historia-do-free-flow-no-brasil.md).

### 24 de agosto de 2026: MT-130 anuncia início do Free Flow para 10 de outubro

A concessionária **Rota dos Grãos** anunciou o início da cobrança eletrônica na **MT-130, entre Primavera do Leste e Paranatinga**, para **10 de outubro de 2026**. O projeto substitui as duas praças físicas do trecho por **seis pórticos** distribuídos ao longo dos cerca de 140 quilômetros da rodovia, com cobrança proporcional ao trecho efetivamente percorrido. Até lá não há cobrança por pórtico na MT-130, e o portal oficial de consulta e pagamento da concessionária já está no ar.

A rodovia entra na base com status `previsto`. **Mato Grosso, no entanto, não esperou por ela:** o estado virou o oitavo com Free Flow ativo em 7 de setembro de 2026, pela concessão da Way-364 na BR-364. Quando a MT-130 começar, o estado passa a ter duas concessões cobrando por pórtico.

Fonte: [Rota dos Grãos, portal de pedágio eletrônico](https://pedagioeletronico.rotadosgraos130.com.br). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv) e [`dados/concessionarias-free-flow.csv`](../dados/concessionarias-free-flow.csv).

### 31 de julho a 10 de agosto de 2026: a Senatran começa a homologar os sistemas de Free Flow

Em onze dias, a **Secretaria Nacional de Trânsito publicou quatorze portarias de homologação** de sistemas de livre passagem, cumprindo o procedimento criado pela Portaria Senatran nº 442/2025. Entre as homologadas estão RioSP, PRVias, Motiva Sorocabana, Ecovias Noroeste Paulista, Ecovias dos Imigrantes, Via SP Serra, EPR Sul de Minas, EPR Iguaçu, Tamoios, Nova 381, Way-262, Nova 364 e Novo Litoral.

**Atualizado em 26 de agosto de 2026:** a varredura mensal da página de portarias localizou mais duas homologações que não constavam aqui, a da **Way-262** (portaria 621) e a da **Nova 364** (portaria 622), ambas publicadas em 5 de agosto de 2026. A contagem passou de doze para quatorze e a lista de concessionárias ativas ainda sem portaria localizada caiu para três: Caminhos da Serra Gaúcha, Rota Verde Goiás e EPR Paraná.

**Por que isso importa para quem dirige:** pelo art. 8º, § 2º da Portaria nº 442/2025, sistema não homologado não pode ser usado para os fins do art. 115, § 10 do CTB, o que **afasta a infração do art. 209-A**. A tarifa continua devida em qualquer cenário, porque é obrigação civil. As portarias determinam ainda que, enquanto a falta de dados impedir a comprovação da infração, **não podem ser emitidos autos de infração** para aquelas passagens.

**Duas leituras que evitam engano.** A Senatran declara que a homologação autoriza a operação, mas **não é aprovação técnica** nem validação dos projetos. E homologação **não é início de cobrança**: a Ecovias dos Imigrantes foi homologada em 3 de agosto e os pórticos do Sistema Anchieta-Imigrantes continuam sem cobrar.

Fonte: [Senatran, portarias de 2026](https://www.gov.br/transportes/pt-br/assuntos/transito/senatran/portarias-2026). Afeta: [Homologação do Free Flow pela Senatran](homologacao-senatran-free-flow.md) e [`dados/homologacao-senatran-free-flow.csv`](../dados/homologacao-senatran-free-flow.csv).

### 27 de julho de 2026: Sistema Anchieta-Imigrantes adiado, sem nova data

O Governo de São Paulo adiou o início da operação do Free Flow no **Sistema Anchieta-Imigrantes**, que estava previsto para 1º de agosto de 2026, e não divulgou nova data. A reprogramação decorre da determinação de que o ponto de cobrança no sentido Capital da Rodovia dos Imigrantes fique **depois do km 38**, e não no km 29, para preservar deslocamentos locais. As praças físicas seguem em operação normal enquanto isso.

Este é hoje o adiamento mais relevante do país, porque envolve o corredor de acesso à Baixada Santista. Enquanto não houver nova data, **não existe cobrança por pórtico na Anchieta nem na Imigrantes**, e qualquer cobrança que se apresente como tal merece desconfiança.

Fonte: [G1 Santos e Região](https://g1.globo.com/sp/santos-regiao/noticia/2026/07/27/governo-de-sp-adia-inicio-do-pedagio-eletronico-no-sistema-anchieta-imigrantes-entenda.ghtml) e [Siga Fácil](https://www.sigafacil.sp.gov.br). Afeta: [Free Flow no Sistema Anchieta-Imigrantes](../rodovias/free-flow-anchieta-imigrantes.md), [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv) e [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

### 19 de julho de 2026: o pórtico da Imigrantes sentido capital é realocado

A Secretaria de Parcerias em Investimentos do Estado de São Paulo e a **ARTESP** anunciaram a realocação do pórtico da **Rodovia dos Imigrantes no sentido capital**, do km 29 para um ponto mais próximo do trecho de serra, **depois do km 38**. A decisão veio após manifestação de moradores da região do Pós-Balsa, em São Bernardo do Campo, que apontaram que deslocamentos curtos e cotidianos entre bairros gerariam cobrança repetida ao longo do dia.

É essa redefinição que motivou o adiamento anunciado oito dias depois. O ponto exato segue em definição.

Fonte: [Siga Fácil](https://www.sigafacil.sp.gov.br). Afeta: [Free Flow no Sistema Anchieta-Imigrantes](../rodovias/free-flow-anchieta-imigrantes.md) e [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

### 1º de junho de 2026: PRVias inicia cobrança na Rodovia do Café e na PR-445

A **PRVias**, do grupo Motiva, começou a cobrar por pórtico na **BR-376, Rodovia do Café, em Mauá da Serra**, e na **PR-445, em Tamarana**. São dois pórticos de cobrança, com pagamento pela plataforma Pedágio Digital. O cadastro da ANTT e a comunicação da concessionária divergem na quilometragem do pórtico da BR-376, e a divergência está anotada na base.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 27 de maio de 2026: Rota Verde inicia o maior trecho contínuo de Goiás

A **Rota Verde Goiás** iniciou a cobrança eletrônica na **BR-060 e na BR-452**, do Anel Viário de Goiânia ao Contorno de Rio Verde e de Rio Verde a Itumbiara, somando **11 pórticos** em 7 pontos de cobrança e mais de 400 quilômetros de rodovia. É a maior operação de Free Flow do Centro-Oeste.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 4 de maio de 2026: EPR Paraná ativa oito pórticos no norte e noroeste

A **EPR Paraná** iniciou a cobrança na **BR-369**, em Jataizinho e Rolândia, e na **BR-376**, em Mandaguaçu e Marialva, com oito pórticos no total. O pagamento é feito no portal de pedágio eletrônico da família EPR.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 29 de abril de 2026: a Deliberação CONTRAN nº 277 muda a contagem do prazo e abre a regularização

Publicada no Diário Oficial da União em 29 de abril de 2026, a **Deliberação CONTRAN nº 277, de 26 de março de 2026**, fez três coisas ao mesmo tempo, e a segunda passou despercebida na cobertura de imprensa.

1. **Abriu um prazo excepcional de 200 dias**, até **16 de novembro de 2026**, para regularizar tarifas de Free Flow **sem as penalidades de trânsito**. No período não se configura a infração do art. 209-A do Código de Trânsito Brasileiro pelo não pagamento. Quitar dentro do prazo cancela os processos de infração correspondentes e exclui penalidade e pontuação, e quem já tinha pago a multa pode pedir revisão e restituição.
2. **Alterou o art. 7º da Resolução CONTRAN nº 1.013/2024.** O prazo de 30 dias, que era contado da data da passagem, passou a ser contado **da confirmação do processamento do registro da passagem** junto ao órgão máximo executivo de trânsito da União. Para as passagens feitas durante o regime de transição, prevalece o prazo mais favorável ao usuário entre os dois.
3. **Deu 100 dias para a homologação dos sistemas** de livre passagem junto à Senatran. Sistema não homologado não pode ser usado para os fins do art. 115, § 10, do Código de Trânsito Brasileiro, o que afasta a infração do art. 209-A, conforme a Portaria Senatran nº 442/2025.

A tarifa continua devida em qualquer cenário. A partir de **17 de novembro de 2026** a regra ordinária volta a valer integralmente.

Fonte: [Deliberação CONTRAN nº 277/2026](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/deliberacoes/Deliberacao2772026.pdf) e [Resolução CONTRAN nº 1.013/2024](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/resolucoes/Resolucao10132024.pdf). Afeta: [Como pagar](como-pagar.md#quanto-tempo-eu-tenho-para-pagar) e [O que é Free Flow](../O-QUE-E-FREE-FLOW.md#quanto-tempo-tenho-para-pagar).

### 27 de março de 2026: publicada a Resolução ANTT nº 6.079/2026

A ANTT publicou a resolução que **regulamenta o sistema de livre passagem** nas rodovias federais concedidas, com entrada em vigor prevista para até 120 dias após a publicação. Ela alterou as quatro normas do Regulamento das Concessões Rodoviárias e trouxe a régua financeira completa do Free Flow federal:

- **Prazo de 30 dias**, contados da passagem pelo pórtico, sem incidência de encargos, multas ou juros.
- **Depois dos 30 dias**, incidem encargos administrativos (limitados ao ressarcimento dos custos de identificação e notificação, sujeitos à aprovação da ANTT), **multa moratória de 2%**, com base no art. 52, § 1º, do Código de Defesa do Consumidor, e **juros legais de 1% ao mês** pro rata temporis, com base nos arts. 395, 397 e 406 do Código Civil, além da penalidade do art. 209-A do Código de Trânsito Brasileiro.
- **Pagar a multa não exime** de quitar a tarifa, os encargos, a moratória e os juros.
- **Cobrança indevida se devolve em dobro**, em até 7 dias corridos.
- **Múltiplos meios de pagamento obrigatórios**, incluindo Pix, cartões, dinheiro e sistemas automáticos, com opção de pagamento pós-passagem disponível em até 2 horas para 90% das passagens e em até 24 horas para 99%.
- **Transações armazenadas por cinco anos**, com obrigação de fornecer o histórico para instruir defesa ou recurso.

Fonte: [ANTT Legis](https://anttlegis.antt.gov.br/) e [ANTT, nota sobre a regulamentação](https://www.gov.br/antt/pt-br/assuntos/ultimas-noticias/antt-consolida-regulamentacao-do-pedagio-sem-cancela-com-foco-na-protecao-ao-usuario-e-na-seguranca-do-sistema). Afeta: [Prazo e encargos](prazo-e-encargos.md), [O que é Free Flow](../O-QUE-E-FREE-FLOW.md#quanto-tempo-tenho-para-pagar) e o [glossário](glossario.md#r).

### 23 de fevereiro de 2026: EPR Iguaçu começa a cobrar no oeste e sudoeste do Paraná

A **EPR Iguaçu** iniciou a cobrança na **BR-163**, em Santa Lúcia, na **PR-182**, em Ampére, e na **PR-280**, em Vitorino, com quatro pórticos.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 12 de janeiro de 2026: Nova 364 leva o Free Flow a Rondônia

A **Nova 364** iniciou a cobrança na **BR-364**, entre Porto Velho e a divisa com Mato Grosso, com **sete pórticos** ao longo de 686,7 quilômetros. É a operação de Free Flow com maior extensão contínua do país.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

---

## 2025

### 23 de dezembro de 2025: Rodoanel Norte passa a cobrar por pórtico

A **Via SP Serra** iniciou a cobrança no **Trecho Norte do Rodoanel Mário Covas**, em Guarulhos, com um pórtico por sentido no km 135. É uma das primeiras operações do programa Siga Fácil, do Governo de São Paulo.

Fonte: [Siga Fácil](https://www.sigafacil.sp.gov.br). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 6 de dezembro de 2025: Via Dutra ativa o trecho metropolitano

A **RioSP**, do grupo Motiva, iniciou a cobrança eletrônica na **BR-116, Via Dutra**, entre o **km 204**, em Arujá, e o km 231, em São Paulo, passando por Guarulhos, com **21 pontos de cobrança** nas entradas e saídas das pistas expressas. A marginal segue gratuita e a praça física de Arujá continua em operação. É o trecho com Free Flow de maior demanda de busca do país, e a cobrança aqui é proporcional ao trecho percorrido, com tarifa que varia por dia e horário.

Fonte: [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow). Afeta: [`dados/rodovias-free-flow.csv`](../dados/rodovias-free-flow.csv).

### 12 de junho de 2025: Portaria Senatran nº 442 cria a homologação obrigatória

A Senatran publicou a portaria que estabelece os **procedimentos de homologação** dos sistemas de livre passagem e de **interoperabilidade** dos dados de passagem e de pagamento com os sistemas nacionais. É a norma que, um ano depois, tornaria possível a consulta nacional no app CNH do Brasil.

Duas consequências diretas para o motorista:

- **Sistema não homologado não gera infração.** Sistemas de livre passagem não homologados junto à Senatran não podem ser usados para os fins do art. 115, § 10, do Código de Trânsito Brasileiro, o que afasta a infração do art. 209-A. A relação dos sistemas homologados fica no site da Senatran.
- **Falha técnica exige nova tentativa de cobrança.** Quando há falha na confirmação do pagamento automático, o operador deve realizar ao menos mais uma tentativa até o prazo máximo de pagamento, para mitigar autuação indevida de quem tem tag ativa.

Fonte: [Ministério dos Transportes, normas de trânsito](https://www.gov.br/transportes/pt-br/assuntos/transito). Afeta: [Multa do Free Flow](multa-free-flow.md) e [Prazo e encargos](prazo-e-encargos.md).

---

## 2024

### 18 de novembro de 2024: Tamoios liga o pórtico do Contorno Sul

A **Concessionária Tamoios** iniciou a cobrança no **km 13+500 do Contorno Sul da SP-099**, em Caraguatatuba, na via que liga Caraguatatuba a São Sebastião. É o único pórtico da rodovia e cobra de todos os tipos de veículo, inclusive motocicletas, nos dois sentidos.

Fonte: [Free Flow Tamoios](https://freeflowtamoios.com.br). Afeta: [Free Flow na Tamoios](../rodovias/free-flow-tamoios.md) e [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

### 4 de setembro de 2024: Ecovias Noroeste Paulista estreia na SP-333

Primeira cobrança por pórtico da concessionária, em **Itápolis (km 179)** e **Jaboticabal (km 110)**. A concessionária divulga prazo de pagamento próprio, menor que a regra geral, o que faz deste um dos trechos em que conferir o prazo no canal oficial não é formalidade.

Fonte: [Ecovias Noroeste Paulista](https://freeflow.eco.br). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

### 4 de junho de 2024: EPR Sul de Minas ativa a MG-459

Cobrança iniciada em **Monte Sião, no km 12,7 da MG-459**. O trecho tem modalidade pré-paga, incomum no país.

Fonte: [Pedágio sem Cancela](https://www.pedagiosemcancela.com.br). Afeta: [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

### 30 de março de 2024: os outros cinco pórticos do Bloco 3 entram em operação

A **Caminhos da Serra Gaúcha** ligou os pórticos de **São Sebastião do Caí (ERS-122, km 4,6)**, **Farroupilha (ERS-122, km 45,5)**, **Ipê (ERS-122, km 151,9)**, **Capela de Santana (ERS-240, km 30,1)** e **Carlos Barbosa (ERS-446, km 6)**, completando os seis pórticos do Bloco 3 gaúcho.

Fonte: [RS Parcerias, Free Flow](https://parcerias.rs.gov.br/free-flow). Afeta: [Free Flow no Rio Grande do Sul](../estados/free-flow-rs.md) e [`dados/porticos-free-flow.csv`](../dados/porticos-free-flow.csv).

---

## 2023

### 15 de dezembro de 2023: o primeiro pórtico em rodovia estadual do Brasil

A **Caminhos da Serra Gaúcha** ligou o pórtico da **ERS-122, entre Antônio Prado e Flores da Cunha**, no km 108,3. É o **primeiro pórtico de Free Flow em rodovia estadual do país**. No Bloco 3 os pórticos substituíram as praças físicas que estavam previstas, e por isso essas rodovias nunca tiveram cabine.

Fonte: [RS Parcerias, Free Flow](https://parcerias.rs.gov.br/free-flow). Afeta: [Free Flow no Rio Grande do Sul](../estados/free-flow-rs.md).

### Março de 2023: começa a cobrança na Rio-Santos, a primeira do país

Depois de um mês de operação assistida iniciada em **30 de janeiro de 2023**, sem cobrança, a **RioSP** passou a cobrar nos três pórticos do trecho fluminense da **BR-101**: **Itaguaí (km 414)**, **Mangaratiba (km 447)** e **Paraty (km 538)**. Foi a estreia do Free Flow no Brasil.

Fonte: [ANTT](https://www.gov.br/antt/pt-br/assuntos/ultimas-noticias/free-flow-tem-inicio-na-rio-santos-br-101). Afeta: [Free Flow na Rio-Santos](../rodovias/free-flow-rio-santos.md).

---

## Próximas datas a observar

| Quando | O que acontece | Onde |
|---|---|---|
| 1º de dezembro de 2026 | Início do pórtico de Colina, na SP-326, autorizado pela ARTESP; entra na contagem quando a cobrança for confirmada | SP, Ecovias Noroeste Paulista |
| Dezembro de 2026 | Free Flow previsto em contrato na BR-116 e BR-251, norte de Minas | MG, Ecovias das Gerais |
| 17 de dezembro de 2026 | Leilão da Rota Agro Central, na B3 | MT e RO, ANTT |
| 18 de dezembro de 2026 | Leilão da Rota 2 de Julho, na B3 | BA, ANTT |
| Sem data | 14 pórticos previstos na Rota da Celulose; a imprensa local anunciou novembro de 2026, e o contrato só permite pedir a cobrança depois do 12º mês | MS, Caminhos da Celulose |

Trechos com status `previsto` ou `adiado` **não cobram tarifa por pórtico hoje**. A lista completa está na seção [Onde o Free Flow ainda vai chegar](../README.md#onde-o-free-flow-ainda-vai-chegar).

---

## Regras que valem hoje

| Regra | O que define |
|---|---|
| Resolução ANTT nº 6.079/2026 | Sistema de livre passagem nas rodovias federais concedidas, publicada em 27/03/2026 |
| Resolução ANTT nº 4.281/2014 | Arrecadação eletrônica e figura da AMAP; é o que garante a leitura da tag em qualquer pórtico federal. Continua em vigor, e está em revisão pela ANTT |
| Resolução CONTRAN nº 1.013/2024 | Prazo geral de 30 dias para pagamento da tarifa, ressalvado o contrato de cada concessão |
| Deliberação CONTRAN nº 277/2026 | Conta os 30 dias da confirmação do processamento do registro da passagem, e não da passagem; a janela de regularização sem penalidades de trânsito terminou em 16/11/2026, sem prorrogação |
| Portaria Senatran nº 442/2025 | Homologação e interoperabilidade dos sistemas de livre passagem; sistema não homologado não gera a infração do art. 209-A |
| Lei nº 14.157/2021 | Incluiu o art. 209-A no Código de Trânsito Brasileiro e o § 10 do art. 115 |
| Art. 209-A do Código de Trânsito Brasileiro | Infração grave, com 5 pontos na CNH, para a passagem não paga |

---

## Como esta página é mantida

| Evento | Prazo de atualização |
|---|---|
| Inauguração, adiamento ou realocação de pórtico | até 72 horas após o fato confirmado |
| Mudança de regra ou de prazo por norma publicada | até 72 horas após a publicação |
| Revisão completa das notas e das bases | mensal |

Toda nota nasce de **fonte oficial**, seja a ANTT, uma agência estadual ou a concessionária responsável. Anúncio de imprensa entra com a fonte identificada e só vira mudança de status na base quando a concessionária ou o regulador confirma.

Viu um pórtico novo, uma data que mudou ou um link que quebrou? [Abra uma issue](../../../issues/new) contando o que viu, com a fonte. As regras estão em [CONTRIBUTING.md](../CONTRIBUTING.md), e o histórico de versões da base em [CHANGELOG.md](../CHANGELOG.md).

---

### Enquanto as regras mudam, a tag resolve

Com uma tag ativa, a tarifa do Free Flow é debitada automaticamente, entra nos descontos do trecho e nenhum prazo depende da sua memória.

**[Peça sua tag em semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=novidades&utm_campaign=sem-parar-free-flow)**, o canal mais indicado. Se preferir, a contratação também pode ser feita pelo SuperApp Sem Parar.

Passou num Free Flow e não é cliente? Dá para quitar só aquela passagem, pela placa, em [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=novidades&utm_campaign=sem-parar-free-flow).

<sub>Página viva mantida pelo <strong>Sem Parar</strong> sob <a href="../LICENSE">CC BY 4.0</a>. Em caso de divergência, as fontes oficiais linkadas em cada nota prevalecem sobre o que está aqui.</sub>
