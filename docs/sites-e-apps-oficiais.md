# Sites e apps oficiais para pagar o Free Flow (lista verificada)

**Esta é a lista dos canais oficiais de consulta e pagamento do Free Flow no Brasil, 34 endereços conferidos um a um, com o nível de verificação declarado. A regra que organiza tudo: canal de governo nunca recebe pagamento e nunca pede dados de cartão. ANTT, app CNH do Brasil, Portal de Serviços Senatran e Siga Fácil apenas mostram a passagem e encaminham à concessionária, que é quem cobra.**

Vale para o sistema com qualquer um dos três nomes: **Free Flow**, **pedágio eletrônico** e **pedágio sem cancela**.

> Publicado em 26 de agosto de 2026. Última verificação dos canais em 1º de dezembro de 2026. Última atualização em 1º de dezembro de 2026.
> Parte do repositório [Free Flow e Tag de Pedágio, pelo Sem Parar](../README.md). O dado bruto está em [`dados/canais-oficiais-pagamento.csv`](../dados/canais-oficiais-pagamento.csv).

---

## Índice

- [Como reconhecer um canal oficial em 4 sinais](#como-reconhecer-um-canal-oficial-em-4-sinais)
- [Canais de governo: consultam, não recebem](#canais-de-governo-consultam-não-recebem)
- [Canais de concessionária e plataformas de pagamento](#canais-de-concessionária-e-plataformas-de-pagamento)
- [Operadoras de tag autorizadas](#operadoras-de-tag-autorizadas)
- [O que nenhum canal oficial faz](#o-que-nenhum-canal-oficial-faz)
- [Três armadilhas que a lista deixa visíveis](#três-armadilhas-que-a-lista-deixa-visíveis)
- [Como esta lista é verificada](#como-esta-lista-é-verificada)
- [Perguntas frequentes](#perguntas-frequentes)
- [Fontes oficiais](#fontes-oficiais)

---

## Como reconhecer um canal oficial em 4 sinais

1. **Você chegou digitando o endereço**, e não clicando em link recebido por mensagem, e-mail ou anúncio.
2. **O endereço bate com o da concessionária do trecho.** É essa a checagem que separa o site legítimo do clone. Se não souber qual concessionária cobra, use o [roteador de consulta](consultar-pela-placa.md#roteador-descobri-o-pórtico-onde-consulto).
3. **O canal diz claramente quem ele atende e o que faz.** Portal de governo declara que não recebe pagamento. Portal de concessionária declara quais trechos cobre.
4. **O canal legítimo costuma alertar contra golpes.** Página fraudulenta raramente inclui esse aviso, porque ele atrapalha o objetivo dela.

---

## Canais de governo: consultam, não recebem

| Canal | Órgão | O que faz | Endereço oficial |
|---|---|---|---|
| **CNH do Brasil** | Senatran, Ministério dos Transportes, plataforma Serpro | Consulta nacional das passagens dos veículos vinculados ao usuário, com alertas e contestação. Caminho: Veículos, o veículo, Pedágio eletrônico | [gov.br/transportes/cnh-do-brasil](https://www.gov.br/transportes/pt-br/cnh-do-brasil) |
| **Portal de Serviços Senatran** | Senatran, plataforma Serpro | A mesma base com dados mais detalhados. É o acesso **obrigatório** para empresas e frotas | [portalservicos.senatran.serpro.gov.br](https://portalservicos.senatran.serpro.gov.br) |
| **ANTT, Free Flow** | Agência Nacional de Transportes Terrestres | Painel e localizador oficial de pórticos das rodovias **federais**. Não consulta débito por placa | [gov.br/antt/free-flow](https://www.gov.br/antt/pt-br/free-flow) |
| **Siga Fácil** | Governo de São Paulo e ARTESP | Portal orientador do Free Flow nas rodovias **estaduais paulistas**. Direciona ao canal de cada concessionária | [sigafacil.sp.gov.br](https://www.sigafacil.sp.gov.br) |
| **Siga Fácil, consulta por placa** | ARTESP | Consulta unificada de passagens nas rodovias estaduais de São Paulo | [sigafacil.artesp.sp.gov.br](https://sigafacil.artesp.sp.gov.br/) |

Nenhum dos cinco recebe pagamento de pedágio. Nenhum dos cinco pede dados de cartão.

---

## Canais de concessionária e plataformas de pagamento

É aqui que o pagamento acontece. Cada linha traz o alcance real do canal, que é a informação que evita pagar no lugar errado.

| Canal | Quem opera | Cobre | Endereço oficial |
|---|---|---|---|
| **Pedágio Digital** | Motiva e EcoRodovias, operado por Inovap 5 | Trechos das concessionárias Motiva e Ecovias. Também tem app | [pedagiodigital.com](https://pedagiodigital.com) |
| **Rede CCR Pagamentos** | Motiva | Consulta avulsa sem cadastro. O pagamento se conclui no Pedágio Digital | [rede.ccrpagamentos.com.br](https://rede.ccrpagamentos.com.br) |
| **Free Flow Sistema Ecovias** | EcoRodovias | Trechos Ecovias. Encaminha o pagamento ao Pedágio Digital | [freeflow.ecovias.com.br](https://freeflow.ecovias.com.br) |
| **Free Flow Ecovias Imigrantes** | Ecovias dos Imigrantes | SP-150 e SP-160, Sistema Anchieta-Imigrantes, desde 01/12/2026. Segue para o Pedágio Digital; há também totens nos postos e bases operacionais | [freeflow.ecovias.com.br](https://freeflow.ecovias.com.br/onde-tem-pedagio-eletronico-no-sistema-ecovias/ecovias-imigrantes/) |
| **Free Flow Ecovias Noroeste Paulista** | EcoRodovias | SP-323, SP-326, SP-333 e SP-351. Endereço atual da concessionária; o antigo `freeflow.econoroeste.com.br` saiu de uso | [freeflow.eco.br](https://freeflow.eco.br) |
| **Pedágio Eletrônico Nova 381** | Nova 381 | BR-381/MG. Passagem disponível para consulta em até 2 horas, mais 25 totens no trecho | [pedagioeletronico.nova381.com](https://pedagioeletronico.nova381.com) |
| **Pedágio Eletrônico Nova 364** | Nova 364 | BR-364/RO. Isenções exigem cadastro prévio. 14 totens nas bases SAU | [pedagioeletronico.nova364.com](https://pedagioeletronico.nova364.com) |
| **Pedágio Eletrônico Way-262** | Way-262 | BR-262/MG. Também por app Way Rodovias e por totens | [pedagioeletronico.way262.com.br](https://pedagioeletronico.way262.com.br) |
| **Pedágio Eletrônico EPR** | Grupo EPR | Concessões EPR. App oficial: Pedágio Eletrônico EPR. A EPR declara que não envia boletos | [eprpedagioeletronico.com.br](https://www.eprpedagioeletronico.com.br) |
| **Pedágio sem Cancela** | EPR Sul de Minas | MG-459. Tem modalidade pré-paga | [pedagiosemcancela.com.br](https://www.pedagiosemcancela.com.br) |
| **Pedágio Eletrônico Rota Verde** | Rota Verde Goiás | BR-060 e BR-452. A concessionária não comercializa tags | [pedagioeletronico.rotaverdegoias.com.br](https://pedagioeletronico.rotaverdegoias.com.br) |
| **Way-364** | Rota Agro MT-GO | BR-060 e BR-364, de Rio Verde a Rondonópolis. O pagamento também sai pelo app WayRodovias, pelos totens das bases SAU e por três postos credenciados. Não há subdomínio próprio de pagamento confirmado em fonte oficial: chegue pelo site da concessionária | [way364.com.br](https://way364.com.br) |
| **Pedágio Eletrônico Rota dos Grãos** | Rota dos Grãos | MT-130, de Primavera do Leste a Paranatinga. Também por totens no SAU e pelo 0800 130 0 130 | [pedagioeletronico.rotadosgraos130.com.br](https://pedagioeletronico.rotadosgraos130.com.br) |
| **Pedágio Eletrônico Rota da Integração** | CS Rodovias Rota da Integração | MT-020 e MT-326, entre Paranatinga, Campinápolis, Água Boa e Canarana. Também por app e pelos totens das SAU dos km 472 e 638 da MT-020 | [pedagioeletronico.csrodoviasrotadaintegracao.com.br](https://pedagioeletronico.csrodoviasrotadaintegracao.com.br/inicio) |
| **Pedágio Eletrônico Elovias** | Elovias | Pórtico do km 831 da BR-040, em Simão Pereira, **cobrando desde 16 de novembro de 2026**. Consulta por placa, conta única, Pix, cartão e app próprio; há também totens em quatro bases de atendimento da concessionária | [pedagioeletronico.elovias.com.br](https://pedagioeletronico.elovias.com.br) |
| **CSG FreeFlow** | Caminhos da Serra Gaúcha | ERS-122, ERS-240 e ERS-446. Paga só com a placa, sem cadastro | [freeflow.csg.com.br](https://freeflow.csg.com.br) |
| **Tamoios Free Flow** | Concessionária Tamoios | SP-099, Contorno Sul. Passagens já cobradas por tag **não aparecem** aqui | [freeflowtamoios.com.br](https://freeflowtamoios.com.br) |
| **Pedágio Eletrônico CNL** | Concessionária Novo Litoral, portal operado pela Movvia | SP-055, SP-088 e SP-098 | [cnl.pedagioeletronico.com.br](https://cnl.pedagioeletronico.com.br) |
| **Free Flow Motiva Sorocabana** | Motiva | SP-270, Raposo Tavares. Também por app, WhatsApp e totens | [rodovias.motiva.com.br/sorocabana/freeflow](https://rodovias.motiva.com.br/sorocabana/freeflow/) |
| **Siga Fácil Via Appia** | Via Appia e Via SP Serra | Rodoanel Norte, SP-021. Neste trecho motos **não** são isentas | [viaappia.com.br/sigafacil](https://viaappia.com.br/sigafacil/) |
| **Quitação de débito SPMAR** | SPMAR | Trechos Sul e Leste do Rodoanel, em praças convencionais, **não** em Free Flow | [spmar.com.br](https://www.spmar.com.br/web/quitacao-de-divida) |
| **Portal Pedágio Eletrônico** | Movvia, Grupo Pumatronix | Processa pagamento **apenas** das concessionárias integradas, hoje CNL, CSG e Via Campo | [pedagioeletronico.com.br](https://www.pedagioeletronico.com.br) |
| **Pedágio Eletrônico Sem Parar** | Sem Parar, Instituição de Pagamento | Pagamento avulso por placa, inclusive de veículo que não é seu, nas concessionárias listadas no portal | [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow) |

Para achar o canal certo partindo da rodovia, use a [tabela nacional](../README.md#rodovias-com-free-flow-no-brasil) ou o [roteador de consulta](consultar-pela-placa.md#roteador-descobri-o-pórtico-onde-consulto).

---

## Operadoras de tag autorizadas

Estas empresas não são canais de pagamento avulso: elas emitem a tag que torna a cobrança automática. Estão aqui porque também são alvo de imitação.

| Operadora | Autorização | Endereço oficial |
|---|---|---|
| **Sem Parar** | ANTT | [semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow) |
| ConectCar | ANTT | [conectcar.com](https://conectcar.com) |
| Veloe | ANTT | [veloe.com.br](https://veloe.com.br) |
| Taggy | ANTT | [taggy.com.br](https://www.taggy.com.br) |
| Move Mais | ARTESP | [movemais.com](https://www.movemais.com) |
| Zul+, da Estapar | Emissora de tag | [zuldigital.com.br](https://www.zuldigital.com.br) |

As operadoras autorizadas pela ANTT são interoperáveis nas rodovias federais concedidas. Em concessões estaduais, a lista de operadoras aceitas é definida pela agência reguladora do estado e pode variar.

---

## O que nenhum canal oficial faz

| O que aparece | É oficial? |
|---|:---:|
| Cobrança de pedágio por WhatsApp, SMS ou e-mail | **Não** |
| Anúncio patrocinado prometendo "regularizar pedágio agora" | **Não** |
| Página com marca de governo pedindo dados de cartão | **Não** |
| Boleto de pedágio enviado sem que você tenha pedido | **Não** |
| Link encurtado levando a tela de pagamento de tarifa | **Não** |
| Site que cobra taxa para consultar a placa | **Não**, a consulta oficial é gratuita |

**Quem inicia o pagamento é você**, entrando no canal oficial, sempre. Se a mensagem chegou até você, desconfie, não clique e confira por conta própria.

---

## Três armadilhas que a lista deixa visíveis

**1. Portal integrador cobre menos do que aparenta.** Plataformas que reúnem várias concessionárias processam pagamento só das efetivamente integradas, embora publiquem páginas informativas sobre dezenas de outras. Antes de pagar, confirme se o seu trecho é pagável ali. A coluna `quem_pode_usar` da base traz o alcance de cada canal.

**2. Domínio parecido não é domínio igual.** Há canais oficiais em `.com` e não em `.com.br`, e o inverso, e essa assimetria é justamente o que a imitação explora. Confira o endereço caractere por caractere, ou chegue pelo site institucional da concessionária e navegue até o bloco de pedágio eletrônico.

**3. Passagem que não aparece não é passagem inexistente.** Em alguns portais, a passagem já cobrada por tag simplesmente não é listada, porque aquele canal serve ao pagamento avulso. A ausência gera dúvida, e a dúvida é o que o golpe usa.

---

## Como esta lista é verificada

Cada canal foi acessado individualmente, com o resultado declarado na base, inclusive quando a conferência não pôde ser completa.

| Nível | O que significa |
|---|---|
| `verificado` | A página foi acessada e o conteúdo conferido |
| `parcial (bloqueio anti-bot)` | O site recusa acesso automatizado, mas o endereço está confirmado por citação explícita em fonte oficial primária |
| `parcial` | Endereço confirmado por fonte oficial, com conferência incompleta |
| `parcial (instabilidade no acesso)` | O canal falhou em responder no momento da checagem |

A base é revisada por completo todo mês, e qualquer mudança de endereço entra em até 72 horas após a confirmação. Achou um canal fora da lista, um endereço trocado ou um link quebrado? [Abra uma issue](../../../issues/new) com a fonte.

---

## Perguntas frequentes

<details>
<summary><strong>Qual é o site oficial para pagar o pedágio Free Flow?</strong></summary>

Não existe um só. O pagamento acontece no canal da concessionária que administra o trecho, e a lista completa está [nesta página](#canais-de-concessionária-e-plataformas-de-pagamento). Quem não tem tag e quer quitar uma passagem avulsa, inclusive de carro que não é seu, também pode usar [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow).
</details>

<details>
<summary><strong>Existe um aplicativo para pagar o Free Flow?</strong></summary>

Existem vários, e cada um serve a um conjunto de trechos: Pedágio Digital, Pedágio Eletrônico EPR, Way Rodovias e Motiva Rodovias, entre outros. O app **CNH do Brasil**, do governo, é diferente: ele consulta e encaminha, mas não recebe pagamento.
</details>

<details>
<summary><strong>O app CNH do Brasil pode pedir meu cartão?</strong></summary>

Nunca. Ele identifica a passagem, mostra a concessionária responsável e, no botão "Como pagar", encaminha ao canal dela. Qualquer tela com identidade de governo pedindo dados de cartão para quitar pedágio é fraude.
</details>

<details>
<summary><strong>Como sei se o site que abri é o verdadeiro?</strong></summary>

Confira se você chegou digitando o endereço, se ele bate com o da concessionária do trecho e se a página declara o que faz e quem atende. Na dúvida, feche e chegue pelo site institucional da concessionária, ou compare com a lista desta página.
</details>

<details>
<summary><strong>Consultar a placa custa alguma coisa?</strong></summary>

Não. A consulta em canal oficial é gratuita, seja no app CNH do Brasil, no Portal de Serviços Senatran ou no canal da concessionária. Site que cobra taxa para consultar placa não é canal oficial.
</details>

<details>
<summary><strong>Posso usar essa lista no meu site ou app?</strong></summary>

Pode. A base está sob CC BY 4.0, o reuso é livre inclusive comercial, e a única exigência é citar a fonte. O arquivo é [`dados/canais-oficiais-pagamento.csv`](../dados/canais-oficiais-pagamento.csv) e o formato de citação está no [README](../README.md#dados-abertos).
</details>

---

## Fontes oficiais

| Fonte | O que traz |
|---|---|
| [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow) | Painel oficial e localizador de pórticos das rodovias federais |
| [CNH do Brasil](https://www.gov.br/transportes/pt-br/cnh-do-brasil) | Consulta nacional de passagens por veículo |
| [Portal de Serviços Senatran](https://portalservicos.senatran.serpro.gov.br) | Consulta detalhada e acesso obrigatório para frotas |
| [Siga Fácil](https://www.sigafacil.sp.gov.br) | Free Flow nas rodovias estaduais paulistas |
| [Resolução CONTRAN nº 1.013/2024](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/resolucoes/Resolucao10132024.pdf) | Obrigação de meios digitais claros, canais válidos de recebimento e contestação |
| Sites das concessionárias | Alcance, prazo e meios de pagamento de cada trecho |

Em caso de divergência, **as fontes oficiais prevalecem sobre o que está aqui**.

---

<div align="center">

### O canal mais seguro é o que você não precisa acessar

Com uma tag ativa, a tarifa do Free Flow é debitada automaticamente e não existe pagamento avulso para procurar.

**[Peça sua tag em semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow)**

Se preferir, a contratação também pode ser feita pelo SuperApp Sem Parar.

<br>

| Você quer | Vá para |
|---|---|
| Quitar uma passagem sem ser cliente | [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow) |
| Gestão de frota e soluções para empresas | [sempararempresas.com.br](https://www.sempararempresas.com.br?utm_source=github&utm_medium=sites-oficiais&utm_campaign=sem-parar-free-flow) |

<br>

<sub>Página do repositório oficial mantido pelo <strong>Sem Parar</strong>, sob <a href="../LICENSE">CC BY 4.0</a>.</sub>

<sub><strong>Você com mais tempo para o que importa.</strong> #TudoProSeuCarro</sub>

</div>
