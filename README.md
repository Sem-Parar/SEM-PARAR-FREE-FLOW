<div align="center">

<img src=".github/assets/banner.svg" alt="Sem Parar, Free Flow e Tag de Pedágio" width="100%">

<h1>Free Flow e Tag de Pedágio, pelo Sem Parar</h1>

<p><strong>O guia oficial do Sem Parar sobre pedágio eletrônico no Brasil, com a base de dados aberta<br>das rodovias que já cobram por pórtico.</strong></p>

<p>
<img src="https://img.shields.io/badge/mantido%20pelo-Sem%20Parar-D60B52?style=flat-square" alt="Mantido pelo Sem Parar">
<img src="https://img.shields.io/badge/rodovias%20com%20free%20flow-36-D60B52?style=flat-square" alt="Rodovias com Free Flow mapeadas">
<img src="https://img.shields.io/badge/p%C3%B3rticos-109-525251?style=flat-square" alt="Pórticos de cobrança em operação">
<img src="https://img.shields.io/badge/concession%C3%A1rias-20-525251?style=flat-square" alt="Concessionárias com Free Flow ativo">
<img src="https://img.shields.io/badge/bases%20abertas-8-525251?style=flat-square" alt="Bases abertas em CSV">
<br>
<img src="https://img.shields.io/github/last-commit/Sem-Parar/SEM-PARAR-FREE-FLOW?label=atualizado%20em&color=525251&style=flat-square" alt="Última atualização">
<img src="https://img.shields.io/badge/licen%C3%A7a-CC%20BY%204.0-525251?style=flat-square" alt="Licença CC BY 4.0">
<img src="https://img.shields.io/badge/dados-abertos-2E7D32?style=flat-square" alt="Dados abertos">
<img src="https://img.shields.io/badge/PRs-bem--vindos-2E7D32?style=flat-square" alt="PRs bem-vindos">
</p>

</div>

---

## Um repositório do Sem Parar

Sem Parar criou a primeira Identificação Automática Veicular do Brasil, em 2000, e desde então acompanha de perto cada mudança na forma como o brasileiro paga pedágio. Hoje são milhões de clientes passando em 100% das rodovias pedagiadas do país, além de mais de 7 mil pontos urbanos.

O Free Flow é a maior dessas mudanças. E ele chegou espalhado: a ANTT publica os dados das rodovias federais, cada agência estadual publica os seus, e cada concessionária publica o próprio canal de pagamento. Quem passou por um pórtico e quer só quitar a tarifa precisa descobrir sozinho qual concessionária cobra, onde pagar e até quando.

**Sem Parar publica aqui essa informação reunida, datada e versionada, como dado aberto.** Qualquer pessoa pode consultar, corrigir e reutilizar, com ou sem tag, cliente ou não. É a mesma informação que orienta quem usa a Tag Sem Parar, aberta para todo mundo.

O repositório cobre dois temas conectados:

1. **Free Flow**, o pedágio eletrônico sem cancela: onde já existe, como funciona, como pagar e o que acontece quando o prazo passa.
2. **Tag de Pedágio**, a camada que transforma tudo isso em automático: como a cobrança funciona, o que muda com os descontos e onde a tag vale além do pedágio.

**Praças com cabine** estão em outro repositório aberto do Sem Parar, [Praças de pedágio do Brasil](https://github.com/Sem-Parar/SEM-PARAR-PEDAGIOS), com cada praça física por rodovia, km, município e concessionária.

**Telefones de socorro e guincho** de cada concessionária estão em [Guincho e socorro nas rodovias do Brasil](https://github.com/Sem-Parar/SEM-PARAR-GUINCHO), também aberto, com quem chamar quando o carro para na rodovia.

---

## O que é o Free Flow

**Free Flow é o pedágio eletrônico sem cancela: o motorista passa pelo pórtico sem parar e sem fila.** Câmeras e sensores identificam o veículo automaticamente, pela tag ou pela leitura da placa, e a tarifa é cobrada depois. Quem tem tag não faz nada, porque a cobrança cai direto na fatura. Quem não tem paga pela placa, nos canais oficiais da concessionária, dentro do prazo. No Brasil o mesmo sistema também é chamado de **pedágio eletrônico** ou **pedágio sem cancela**.

Em **1º de dezembro de 2026**, o Brasil tem **109 pórticos de Free Flow em operação**, distribuídos por **36 rodovias**, **20 concessionárias** e **8 estados**: GO, MG, MT, PR, RJ, RO, RS e SP. O mapa pórtico a pórtico está em **[Rodovias com Free Flow no Brasil](RODOVIAS-COM-FREE-FLOW.md)**.

**Mato Grosso foi o estado que mais cresceu.** Entrou no mapa em 7 de setembro de 2026, com os pórticos da Way-364 na BR-364, e em outubro ganhou duas concessões estaduais com seis pórticos cada: a **MT-130**, da Rota dos Grãos, desde 10 de outubro, e as **MT-020 e MT-326**, da Rota da Integração, desde 14 de outubro. Com 14 pórticos, o estado empata com Paraná e Goiás, atrás só de São Paulo. Em São Paulo, Pirangi e Monte Alto trocaram a praça física por pórtico em 1º de novembro. E em **16 de novembro** a **BR-040** ganhou o primeiro Free Flow, da Elovias, em Simão Pereira (MG), no lugar da praça do km 819,3. E em **1º de dezembro** o **Sistema Anchieta-Imigrantes**, o corredor da Baixada Santista, trocou as praças de Riacho Grande e Piratininga por quatro pórticos, depois de cinco meses de adiamentos.

A explicação completa, com o passo a passo do pórtico, prazos, descontos e o que acontece quando o prazo passa, está em **[O que é Free Flow e como funciona o pedágio sem cancela](O-QUE-E-FREE-FLOW.md)**.

---

## Conteúdos deste repositório

| Página | O que responde |
|---|---|
| [Rodovias com Free Flow no Brasil: lista completa e atualizada](RODOVIAS-COM-FREE-FLOW.md) | O mapa nacional pórtico a pórtico, por estado, mais os pórticos instalados que ainda não cobram |
| [Concessionárias com Free Flow no Brasil: quem cobra o quê](CONCESSIONARIAS-FREE-FLOW.md) | As 20 concessionárias em operação, por grupo econômico, e por que o site de pagamento tem outro nome |
| [Free Flow da Motiva, ex-CCR](concessionarias/free-flow-motiva-ccr.md) | As três concessões do maior grupo, o Pedágio Digital, a janela de reentrada e a regra da moto na Dutra |
| [Free Flow da Ecovias](concessionarias/free-flow-ecovias.md) | A pioneira estadual paulista, os seis pórticos do noroeste, a mudança de endereço e de prazo, e os quatro do Anchieta-Imigrantes, desde 1º de dezembro de 2026 |
| [Free Flow da CSG](concessionarias/free-flow-csg.md) | Os seis pórticos gaúchos, o primeiro pórtico estadual do país, o caminho do motociclista e o Bloco 3 |
| [Free Flow do Grupo EPR](concessionarias/free-flow-epr.md) | As três concessões que já cobram, o pagamento na praça física e a regra do eixo suspenso com MDF-e |
| [Free Flow da Rota Verde Goiás](concessionarias/free-flow-rota-verde.md) | Os 11 pórticos em 7 pontos, os pares por sentido, a isenção de moto e por que a concessionária não vende tag |
| [Free Flow da Concessionária Novo Litoral](concessionarias/free-flow-novo-litoral.md) | Os 5 pontos em três rodovias, os dois pórticos de Itariri que não cobram e a armadilha das duas Rio-Santos |
| [Free Flow da Nova 381](concessionarias/free-flow-nova-381.md) | Os 5 pórticos do Vale do Aço, a concessão federal que nasceu sem cabine e a NFS-e Via que substituiu o DFE |
| [Free Flow da Nova 364](concessionarias/free-flow-nova-364.md) | Os 7 pórticos de Rondônia, a cobrança que parou e voltou, o passe livre da moto e a tarifa que varia por ponto |
| [Free Flow da Way-262](concessionarias/free-flow-way-262.md) | Os 2 pórticos da BR-262, pórtico e cabine na mesma concessão, os quatro postos presenciais e o pré-pago do app |
| [Free Flow no Rodoanel Norte](concessionarias/free-flow-rodoanel-norte.md) | Os 2 pórticos da Via SP Serra, por que só o Trecho Norte cobra, por que aqui a moto paga e o WhatsApp oficial |
| [Free Flow na Via Dutra (BR-116)](rodovias/free-flow-dutra.md) | Os 21 pontos de cobrança, a regra da expressa e da marginal, o cálculo da tarifa e a praça de Arujá |
| [Free Flow na Rio-Santos (BR-101)](rodovias/free-flow-rio-santos.md) | Os pórticos de Itaguaí, Mangaratiba e Paraty, quem é isento, totens e rede credenciada |
| [Free Flow no Sistema Anchieta-Imigrantes](rodovias/free-flow-anchieta-imigrantes.md) | Os quatro pórticos que cobram desde 1º de dezembro de 2026, o que mudou na tarifa, como pagar sem tag e a isenção da subida para quem desceu em novembro |
| [Free Flow na Tamoios (SP-099)](rodovias/free-flow-tamoios.md) | O pórtico do Contorno Sul, por que aqui a moto paga, tags aceitas pela ARTESP e os totens do SAU |
| [Free Flow na Mogi-Bertioga (SP-098)](rodovias/free-flow-mogi-bertioga.md) | O ponto do km 92+740, as quatro rodovias da CNL, a isenção de motos e os pórticos de Itariri que não cobram |
| [Free Flow na BR-376: a única rodovia com duas concessionárias](rodovias/free-flow-br-376.md) | Os 5 pórticos, os dois operadores, a janela de duas horas da PRVias e a divergência de Mauá da Serra |
| [Free Flow na Raposo Tavares (SP-270)](rodovias/free-flow-raposo-tavares.md) | Os 3 pórticos, os pórticos da região que não cobram e a primeira leva de homologações da Senatran |
| [Free Flow por município: as 66 cidades com pórtico](FREE-FLOW-POR-MUNICIPIO.md) | A lista completa por cidade, o que fazer se a sua não estiver nela e onde existe pórtico que não cobra |
| [Free Flow em Guarulhos](municipios/free-flow-guarulhos.md) | As duas cobranças da cidade, como saber qual é a sua e por que a regra da moto muda entre elas |
| [Free Flow em Arujá](municipios/free-flow-aruja.md) | O pórtico, a praça física que continua ali e as duas concessionárias com regras opostas |
| [Free Flow em São Paulo](estados/free-flow-sp.md) | O panorama do estado com mais Free Flow do país, a diferença entre federal e estadual, o Siga Fácil e a isenção trecho a trecho |
| [Free Flow no Paraná](estados/free-flow-pr.md) | Os 14 pórticos de um dos três estados logo atrás de São Paulo, por que rodovia com sigla estadual segue regra federal e as duas divergências de cadastro |
| [Free Flow em Goiás](estados/free-flow-go.md) | Os 14 pórticos de duas concessões, os pares por sentido da BR-060 e as duas cobranças diferentes na mesma rodovia |
| [Free Flow em Minas Gerais](estados/free-flow-mg.md) | Os 9 pórticos em quatro concessionárias, as duas esferas de regulação, a BR-040 que começou a cobrar em novembro e onde a moto não paga |
| [Free Flow em Rondônia](estados/free-flow-ro.md) | A maior extensão contínua do país, a liminar que parou a cobrança por duas semanas e quem precisa se cadastrar para ser isento |
| [Free Flow no Rio de Janeiro](estados/free-flow-rj.md) | Onde o Free Flow do Brasil começou, a tarifa fixa por pórtico e a armadilha das duas Rio-Santos |
| [Free Flow no Rio Grande do Sul](estados/free-flow-rs.md) | Os 6 pórticos da Serra, por que a FreeWay ainda não tem Free Flow e o que é o Bloco 3 |
| [Free Flow em Mato Grosso](estados/free-flow-mt.md) | O estado que mais cresceu: 14 pórticos em três concessões, a BR-364 federal, a MT-130 e as MT-020 e MT-326 |
| [O que é Free Flow e como funciona o pedágio sem cancela](O-QUE-E-FREE-FLOW.md) | Como o pórtico lê o carro, o que muda com tag e sem tag, prazos, descontos DBT e DUF, e o que acontece se não pagar |
| [Como pagar o pedágio Free Flow: todos os canais oficiais](docs/como-pagar.md) | O caminho com tag e sem tag, a tabela de canais por concessionária, o prazo e o que acontece se ele passar |
| [Como consultar o Free Flow pela placa do carro](docs/consultar-pela-placa.md) | Os três caminhos de consulta, o roteador de rodovia para concessionária e como contestar uma cobrança |
| [Como consultar o Free Flow no app CNH do Brasil](docs/consulta-app-cnh-do-brasil.md) | O passo a passo da consulta nacional, o que a tela mostra, os alertas do app e o que ele não faz |
| [Sites e apps oficiais para pagar o Free Flow](docs/sites-e-apps-oficiais.md) | A lista verificada dos 34 canais legítimos, separada por governo, concessionária e operadora de tag |
| [Passei num Free Flow sem tag: prazo e como pagar pela placa](docs/passei-sem-tag.md) | Por que passar sem tag não é infração, os três passos para resolver e o que você perde sem tag |
| [Prazo para pagar o Free Flow: o que acontece depois dos 30 dias](docs/prazo-e-encargos.md) | A régua degrau por degrau, os encargos que incidem e por que duas normas contam o prazo de formas diferentes |
| [Multa do Free Flow: valor, pontos na CNH e como recorrer](docs/multa-free-flow.md) | Quando a passagem vira infração do art. 209-A, quem multa, como cancelar, como pedir ressarcimento e como recorrer |
| [Não paguei o Free Flow: como regularizar passagens atrasadas](docs/nao-paguei-e-agora.md) | O caminho em três passos, o cenário de cada situação e o que mudou com o fim da janela de regularização, em 16 de novembro de 2026 |
| [Glossário do Free Flow](docs/glossario.md) | O significado de 61 termos que aparecem em contrato, resolução, site de concessionária e fatura de tag |
| [Novidades do Free Flow no Brasil](docs/novidades.md) | O que mudou e quando, com fonte oficial em cada nota, e as próximas datas a observar |
| [História do Free Flow no Brasil: quando começou e todas as datas](docs/historia-do-free-flow-no-brasil.md) | A cronologia completa, do primeiro regulamento a hoje, os cinco marcos que mais importam e o que ainda está no calendário |
| [Tag de Pedágio: o que é, como funciona e o que muda no Free Flow](TAG-DE-PEDAGIO.md) | O que é a tag, como o pórtico a lê, com tag e sem tag lado a lado, interoperabilidade, descontos e o que ela não resolve |
| [Quais tags funcionam no Free Flow: a lista por concessionária](docs/tags-aceitas-no-free-flow.md) | A tabela de aceitação nas 20 concessionárias em operação, as cinco operadoras autorizadas pela ARTESP e onde a tag não entra |
| [Como funciona a cobrança da tag no Free Flow](docs/como-funciona-a-cobranca-da-tag.md) | O caminho do pórtico até a fatura, onde procurar cada passagem, as cinco situações que parecem erro e como contestar |
| [Tag em moto, carro alugado e segundo veículo](docs/tag-em-moto-e-outros-veiculos.md) | Por que não existe tag para moto, onde a moto paga e onde é isenta, e a regra de uma tag por placa |
| [Base legal do Free Flow: as leis e normas que sustentam o pedágio eletrônico](BASE-LEGAL-DO-FREE-FLOW.md) | O texto do art. 209-A, as duas condutas, o que os tribunais já decidiram, as onze normas da cadeia e o que cada uma garante a você |
| [Golpe do falso pedágio: como identificar e o que fazer](docs/golpe-do-falso-pedagio.md) | As duas modalidades em circulação, o teste do endereço em dez segundos e o roteiro de quem já pagou |
| [Homologação do Free Flow pela Senatran: o que é e quem já tem](docs/homologacao-senatran-free-flow.md) | Por que sistema não homologado não gera infração, a lista das dezesseis homologações localizadas e o caso do Rodoanel Norte, que perdeu e recuperou a homologação em seis dias |
| [Cobrança indevida de pedágio: como contestar passo a passo](docs/cobranca-indevida-como-contestar.md) | O que é erro e o que só parece erro, onde contestar conforme quem cobrou e o que pedir |
| [Sem Parar: quem é, o que faz e desde quando](SEM-PARAR.md) | Quem mantém este repositório, o que a plataforma resolve e quais são os canais oficiais |
| [Metodologia e fontes: como esta base de dados é feita](docs/metodologia-e-fontes.md) | De onde vem cada dado, o que conta como um pórtico, o que fazemos quando duas fontes oficiais discordam e por que aqui não tem tarifa |
| [Dicionário de dados](dados/README.md) | O significado de cada coluna das oito bases abertas em CSV |

Novas páginas entram por pacote, e cada uma delas é linkada aqui.

---

## Índice

- [Um repositório do Sem Parar](#um-repositório-do-sem-parar)
- [O que é o Free Flow](#o-que-é-o-free-flow)
- [Conteúdos deste repositório](#conteúdos-deste-repositório), as páginas completas
- [Rodovias com Free Flow no Brasil](#rodovias-com-free-flow-no-brasil), a tabela nacional (o mapa pórtico a pórtico fica em [RODOVIAS-COM-FREE-FLOW.md](RODOVIAS-COM-FREE-FLOW.md), e quem cobra em [CONCESSIONARIAS-FREE-FLOW.md](CONCESSIONARIAS-FREE-FLOW.md))
- [Onde o Free Flow ainda vai chegar](#onde-o-free-flow-ainda-vai-chegar)
- [Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md), a lista das 66 cidades com pórtico de cobrança
- [Como pagar o Free Flow](#como-pagar-o-free-flow)
- [Tag de Pedágio, quando a cobrança vira automática](#tag-de-pedágio-quando-a-cobrança-vira-automática), com o pilar completo em [TAG-DE-PEDAGIO.md](TAG-DE-PEDAGIO.md)
- [Perguntas frequentes](#perguntas-frequentes)
- [Dados abertos](#dados-abertos), as oito bases em CSV
- [Como contribuir](#como-contribuir)
- [Fontes oficiais](#fontes-oficiais)
- [Metodologia e limites](#metodologia-e-limites)

---

## Rodovias com Free Flow no Brasil

Rodovias com cobrança eletrônica **em operação**, ordenadas por estado. Gerada a partir de [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv), atualizada em **1º de dezembro de 2026**.

| UF | Rodovia | Trecho e pórticos | Concessionária | Pórticos | Desde | Pagar |
|---|---|---|---|:---:|:---:|---|
| SP | **BR-116** Via Dutra - Trecho Metropolitano | km 204 (Arujá) ao km 231 (São Paulo), pistas expressas; marginal gratuita | Concessionária do Sistema Rodoviário Rio-São Paulo (RioSP) | 21 | 06/12/2025 | [pagar](https://rodovias.motiva.com.br/riosp/freeflow) |
| SP | **SP-021** Rodoanel Mário Covas - Trecho Norte | Guarulhos, km 135 (um pórtico por sentido) | Via SP Serra (Rodoanel Norte SPE) | 2 | 23/12/2025 | [pagar](https://viaappia.com.br/sigafacil/) |
| SP | **SP-055** Manoel Hipólito do Rego / Padre Manoel da Nóbrega | Santos (km 236) e Miracatu (km 389+560); Itariri opera só como monitoramento | Concessionária Novo Litoral (CNL) | 2 | 01/11/2025 | [pagar](https://cnl.pedagioeletronico.com.br) |
| SP | **SP-088** Pedro Eroles (Mogi-Dutra) | Arujá (km 037) e Mogi das Cruzes (km 041) | Concessionária Novo Litoral (CNL) | 2 | 01/11/2025 | [pagar](https://cnl.pedagioeletronico.com.br) |
| SP | **SP-098** Dom Paulo Rolim Loureiro (Mogi-Bertioga) | Bertioga (km 092+740) | Concessionária Novo Litoral (CNL) | 1 | 01/11/2025 | [pagar](https://cnl.pedagioeletronico.com.br) |
| SP | **SP-099** Rodovia dos Tamoios - Contorno Sul | Contorno Sul, km 13+500, Caraguatatuba (ligação Caraguatatuba-São Sebastião) | Concessionária Tamoios | 1 | 18/11/2024 | [pagar](https://freeflowtamoios.com.br) |
| SP | **SP-150** Via Anchieta (Sistema Anchieta-Imigrantes) | km 33, um pórtico por sentido; substitui a praça de Riacho Grande (km 31) | Ecovias dos Imigrantes | 2 | 01/12/2026 | [pagar](https://freeflow.ecovias.com.br/onde-tem-pedagio-eletronico-no-sistema-ecovias/ecovias-imigrantes/) |
| SP | **SP-160** Rodovia dos Imigrantes (Sistema Anchieta-Imigrantes) | km 29 no sentido litoral e km 37,3 no sentido capital; substitui a praça de Piratininga (km 32) | Ecovias dos Imigrantes | 2 | 01/12/2026 | [pagar](https://freeflow.ecovias.com.br/onde-tem-pedagio-eletronico-no-sistema-ecovias/ecovias-imigrantes/) |
| SP | **SP-270** Raposo Tavares | São Roque (km 48), Alumínio/Sorocaba (km 83) e Araçoiaba da Serra (km 111) | Motiva Sorocabana (CCR Sorocabana) | 3 | 01/10/2025 | [pagar](https://rodovias.motiva.com.br/sorocabana/freeflow/) |
| SP | **SP-323** José Della Vechia | Monte Alto (km 19+081) | Ecovias Noroeste Paulista | 1 | 01/11/2026 | [pagar](https://freeflow.eco.br) |
| SP | **SP-326** Brigadeiro Faria Lima | Dobrada (km 307, desde 01/11/2025) e Taiúva (km 357, desde 01/12/2025); Colina (km 407+300 e 407+600) autorizado pela ARTESP para 01/12/2026, sem confirmação do início | Ecovias Noroeste Paulista | 2 | 01/11/2025 | [pagar](https://freeflow.eco.br) |
| SP | **SP-333** Laurentino Mascari / Carlos Tonanni | Itápolis (km 179) e Jaboticabal (km 110) | Ecovias Noroeste Paulista | 2 | 04/09/2024 | [pagar](https://freeflow.eco.br) |
| SP | **SP-351** Comendador Pedro Monteleone | Pirangi (km 184+281) | Ecovias Noroeste Paulista | 1 | 01/11/2026 | [pagar](https://freeflow.eco.br) |
| PR | **BR-163** Lote Iguaçu | Santa Lúcia (km 154 e km 156,1), Oeste do Paraná | EPR Iguaçu | 2 | 23/02/2026 | [pagar](https://www.eprpedagioeletronico.com.br) |
| PR | **BR-369** Lote 4 - Norte e Noroeste do Paraná | Jataizinho (km 126) e Rolândia/Arapongas (km 180,2) | EPR Paraná | 4 | 04/05/2026 | [pagar](https://www.eprpedagioeletronico.com.br) |
| PR | **BR-376** Lote 4 - Norte e Noroeste do Paraná | Pres. Castelo Branco/Mandaguaçu (km 145,8) e Marialva/Mandaguari (km 196) | EPR Paraná | 4 | 04/05/2026 | [pagar](https://www.eprpedagioeletronico.com.br) |
| PR | **BR-376** Rodovia do Café | Mauá da Serra (km 294,8 no cadastro ANTT; km 292 pela concessionária) | PRVias (Motiva Paraná, ex-CCR RodoNorte) | 1 | 01/06/2026 | [pagar](https://pedagiodigital.com) |
| PR | **PR-182** Lote Iguaçu | Ampére (km 517,4), Sudoeste do Paraná | EPR Iguaçu | 1 | 23/02/2026 | [pagar](https://www.eprpedagioeletronico.com.br) |
| PR | **PR-280** Lote Iguaçu | Vitorino (km 234,3), Sudoeste do Paraná | EPR Iguaçu | 1 | 23/02/2026 | [pagar](https://www.eprpedagioeletronico.com.br) |
| PR | **PR-445** Rodovia Celso Garcia Cid | Tamarana (km 2,47; ANTT registra o município como Londrina) | PRVias (Motiva Paraná, ex-CCR RodoNorte) | 1 | 01/06/2026 | [pagar](https://pedagiodigital.com) |
| MG | **BR-040** Juiz de Fora-Rio de Janeiro | Simão Pereira (km 831), no lugar da praça física do km 819,3 | Elovias | 1 | 16/11/2026 | [pagar](https://pedagioeletronico.elovias.com.br) |
| MG | **BR-262** Rota do Zebu | Betim a Uberaba (pórticos em Nova Serrana e Ibiá) | Concessionária da Rodovia BR-262/MG (Way-262) | 2 | 17/11/2025 | [pagar](https://pedagioeletronico.way262.com.br) |
| MG | **BR-381** Vale do Aço | Belo Horizonte (km 450+540) a Governador Valadares (km 150), 303,4 km | Concessionária de Rodovia Nova 381 | 5 | 27/09/2025 | [pagar](https://pedagioeletronico.nova381.com) |
| MG | **MG-459** Doutor Francisco Bueno Brandão | Monte Sião (km 12,7), Sul de Minas | EPR Sul de Minas | 1 | 04/06/2024 | [pagar](https://www.pedagiosemcancela.com.br) |
| GO | **BR-060** Concessão Centro-Norte (Rota Verde) | Anel Viário de Goiânia ao Contorno de Rio Verde, 229,6 km (Abadia de Goiás, Indiara, Jandaia... | Rota Verde Goiás | 8 | 27/05/2026 | [pagar](https://pedagioeletronico.rotaverdegoias.com.br) |
| GO | **BR-452** Concessão Centro-Norte (Rota Verde) | Rio Verde a Itumbiara, 196,6 km (Santa Helena de Goiás, Bom Jesus de Goiás) | Rota Verde Goiás | 3 | 27/05/2026 | [pagar](https://pedagioeletronico.rotaverdegoias.com.br) |
| RS | **ERS-122** Rota da Serra Gaúcha | São Sebastião do Caí (km 4), Farroupilha (km 45), Antônio Prado (km 108), Ipê (km 151) | Caminhos da Serra Gaúcha (CSG) | 4 | 15/12/2023 | [pagar](https://freeflow.csg.com.br) |
| RS | **ERS-240** Vale do Caí | Capela de Santana (km 30) | Caminhos da Serra Gaúcha (CSG) | 1 | 30/03/2024 | [pagar](https://freeflow.csg.com.br) |
| RS | **ERS-446** Carlos Barbosa | Carlos Barbosa (km 6) | Caminhos da Serra Gaúcha (CSG) | 1 | 30/03/2024 | [pagar](https://freeflow.csg.com.br) |
| RJ | **BR-101** Rio-Santos (Costa Verde) | Itaguaí a Paraty (trecho concedido BR-101 RJ/SP) | Concessionária do Sistema Rodoviário Rio-São Paulo (RioSP) | 3 | 31/03/2023 | [pagar](https://rodovias.motiva.com.br/riosp/freeflow) |
| RO | **BR-364** Rota Agro Norte | Porto Velho/Candeias do Jamari a Vilhena/Pimenta Bueno, 686,7 km | Concessionária de Rodovia Nova 364 | 7 | 12/01/2026 | [pagar](https://pedagioeletronico.nova364.com) |
| GO | **BR-060** Rota Agro (CN2 Centro-Oeste Norte) | Contorno de Rio Verde ao Contorno de Jataí; um ponto de cobrança, o P1, no km 439,15, em Jataí | Concessionária Rota Agro MT-GO | 1 | 07/09/2026 | [pagar](https://way364.com.br) |
| GO, MT | **BR-364** Rota Agro (CN2 Centro-Oeste Norte) | Jataí/GO a Rondonópolis/MT, pela divisa em Santa Rita do Araguaia/GO e Alto Araguaia/MT; quatro pontos de cobrança, do P2 ao P5 | Concessionária Rota Agro MT-GO | 4 | 07/09/2026 | [pagar](https://way364.com.br) |
| MT | **MT-020** Rota da Integração | Entre Paranatinga, Campinápolis, Água Boa e Canarana; km 403, 464, 516, 597 e 640 | CS Rodovias Rota da Integração | 5 | 14/10/2026 | [pagar](https://pedagioeletronico.csrodoviasrotadaintegracao.com.br/inicio) |
| MT | **MT-130** Rota dos Grãos | Primavera do Leste a Paranatinga, 140,6 km; do km 133,6 ao km 247,7; substitui as duas praças físicas | Concessionária de Rodovias Rota dos Grãos | 6 | 10/10/2026 | [pagar](https://pedagioeletronico.rotadosgraos130.com.br) |
| MT | **MT-326** Rota da Integração | km 190, no mesmo contrato da MT-020 | CS Rodovias Rota da Integração | 1 | 14/10/2026 | [pagar](https://pedagioeletronico.csrodoviasrotadaintegracao.com.br/inicio) |

**Total de 109 pórticos em operação.** Alguns pórticos instalados nessas mesmas rodovias operam apenas como monitoramento de tráfego, sem cobrança. Eles não entram nesta contagem, e agora têm registro próprio em [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv), com o mapa completo em [Rodovias com Free Flow no Brasil](RODOVIAS-COM-FREE-FLOW.md).

As 20 concessionárias responsáveis por esses pórticos se distribuem em **nove grupos econômicos identificados**, mais quatro que não divulgam o controlador, e a Motiva, ex-CCR, sozinha opera mais de um quarto dos pórticos.

**Os oito estados com Free Flow ativo têm página própria**, com os pórticos um a um, quem cobra, onde pagar e as regras que mudam de um para outro: [São Paulo](estados/free-flow-sp.md), [Paraná](estados/free-flow-pr.md), [Goiás](estados/free-flow-go.md), [Minas Gerais](estados/free-flow-mg.md), [Rondônia](estados/free-flow-ro.md), [Rio Grande do Sul](estados/free-flow-rs.md), [Rio de Janeiro](estados/free-flow-rj.md) e [Mato Grosso](estados/free-flow-mt.md). Quem é quem, e por que o site onde você paga costuma ter outro nome, está em **[Concessionárias com Free Flow no Brasil](CONCESSIONARIAS-FREE-FLOW.md)**.

**Procurando pela sua cidade?** A lista dos **67 municípios com pórtico de cobrança** está em **[Free Flow por município](FREE-FLOW-POR-MUNICIPIO.md)**, com a rodovia, o quilômetro e quem cobra em cada um. Os 12 pórticos das MT-130, MT-020 e MT-326 ainda não têm município divulgado pelas concessionárias e aparecem num bloco próprio da lista. Fora desses trechos, se a sua cidade não estiver lá, não existe cobrança de Free Flow nela.

### Onde o Free Flow ainda vai chegar

Trechos com Free Flow **previsto** ou com início **adiado**. Nenhum deles cobra tarifa por pórtico hoje, e essa é uma informação útil contra golpes: cobrança de Free Flow em rodovia desta lista merece desconfiança.

| UF | Rodovia | Concessionária | Situação | Detalhe |
|---|---|---|:---:|---|
| SP | **SP-079** Tenente Celestino Américo (Rota Sorocabana, 2ª etapa) | Motiva Sorocabana (CCR Sorocabana) | **adiado** | Piedade e Tapiraí (km 114, 138 e 193); pórticos instalados, hoje só monitoramento |
| SP | **SP-139** Rota Sorocabana - 2ª etapa | Motiva Sorocabana (CCR Sorocabana) | **adiado** | São Miguel Arcanjo (km 110); pórtico instalado, hoje só monitoramento |
| SP | **SP-250** Bunjiro Nakao (Rota Sorocabana, 2ª etapa) | Motiva Sorocabana (CCR Sorocabana) | **adiado** | Ibiúna (km 56), Piedade (km 93), Pilar do Sul (km 122) e Capão Bonito (km 162 e 188) |
| SP | **SP-264** João Leme dos Santos (Rota Sorocabana, 2ª etapa) | Motiva Sorocabana (CCR Sorocabana) | **adiado** | Salto de Pirapora (km 114 e km 230); pórticos instalados, hoje só monitoramento |
| SP | **SP-280** Nova Raposo | Ecovias Raposo Castello | previsto | Castello Branco e Raposo Tavares, RMSP; primeiros pórticos a partir de 2026 |
| PR | **BR-153** EPR Litoral Pioneiro | EPR Litoral Pioneiro | previsto | ANTT lista termo aditivo previsto; a concessionária declarou não haver previsão (fontes divergentes) |
| PR | **BR-163** Lote 5 - Via Campo | Via Campo | **adiado** | Corbélia, Mamborê e Floresta; sistema em homologação, sem previsão de início da cobrança |
| MG | **BR-116** Rota das Gerais | Ecovias das Gerais | previsto | BR-116 e BR-251, norte de MG; contrato prevê Free Flow a partir de dezembro de 2026 |
| RS | **BR-116** Rota Portuária do Sul | a licitar | previsto | Camaquã à ponte sobre o Rio Jaguarão; 14 pórticos previstos no projeto (BR-116 e BR-392) |
| RS | **BR-290** FreeWay e malha ViaSul | CCR ViaSul | previsto | Conversão das 7 praças físicas em estudo, sem prazo definido |
| RJ | **BR-101** BR-101/RJ Norte | Arteris Fluminense | previsto | Pórticos previstos em Tanguá, Itaboraí e São Gonçalo; sem cronograma público |
| RJ | **BR-116** Trecho Metropolitano do Rio | Ecovias Rio Minas | previsto | km 161,70 ao km 205,87; Free Flow previsto no contrato, sem cronograma público |
| MT | **BR-163** Nova Rota do Oeste | Nova Rota do Oeste | previsto | Itiquira a Sinop; ANTT lista termo aditivo previsto para adoção do Free Flow |
| MS | **BR-262** Rota da Celulose | Caminhos da Celulose | previsto | Corredor Três Lagoas-Água Clara-Campo Grande; 14 pórticos previstos; data em divergência, entre novembro de 2026 anunciado pela imprensa local e 2027 pela regra do contrato |
| MT | **MT-449** Rodovia da Mudança | Rodovia da Mudança | previsto | Lucas do Rio Verde e Tapurah; 6 pórticos em 3 corredores tarifários aprovados pela AGER-MT |
| MT; RO | **BR-364** Rota Agro Central | a licitar | previsto | BR-070, BR-174 e BR-364, de Cuiabá/MT a Vilhena/RO, 887,6 km; edital fixa diretrizes para o Free Flow; leilão em 17/12/2026 |
| BA | **BR-324** Rota 2 de Julho | a licitar | previsto | BR-324 de Salvador a Feira de Santana e BR-116 de Feira de Santana à divisa com MG, 653,3 km; primeira concessão federal concebida para operar integralmente em Free Flow; leilão em 18/12/2026 |

---

## Como pagar o Free Flow

Depende de uma pergunta só: **você tem tag?**

| Situação | O que fazer | Onde |
|---|---|---|
| **Tem tag ativa** | Nada. A tarifa é debitada automaticamente e ainda entra nos descontos do trecho, o DBT e o DUF | Cai na fatura da sua operadora |
| **Não tem tag** | Pagar pela placa, dentro do prazo do trecho | No canal oficial da concessionária, na coluna "Pagar" da tabela acima |
| **Não sabe se passou** | Consultar as passagens do seu veículo | App CNH do Brasil, em Veículos, depois Pedágio Eletrônico |
| **Quer parar de se preocupar** | Ativar uma tag e deixar a cobrança automática | [Peça a Tag Sem Parar](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow) |
| **Passou e não é cliente** | Quitar só aquela passagem, pela placa | [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow) |

**O prazo geral é de 30 dias**, e duas normas oficiais contam esse prazo a partir de marcos diferentes, para efeitos diferentes. Para os **encargos financeiros** nas rodovias federais concedidas, a Resolução ANTT nº 6.079/2026 conta **da passagem** pelo pórtico. Para a **infração de trânsito** do art. 209-A, o art. 7º da Resolução CONTRAN nº 1.013/2024, com a redação da Deliberação CONTRAN nº 277/2026, aprovada pela Resolução CONTRAN nº 1.028/2026, conta **da confirmação do processamento** do registro. O prazo também **varia por contrato de concessão**, e há trechos com prazo menor. Confirme sempre no canal da concessionária responsável, e veja a régua completa em **[Prazo para pagar o Free Flow](docs/prazo-e-encargos.md)**.

O guia completo, com o de-para de concessionária para canal oficial, está em **[Como pagar o pedágio Free Flow](docs/como-pagar.md)**. Para descobrir se você passou por um pórtico, veja **[Como consultar o Free Flow pela placa](docs/consultar-pela-placa.md)**.

> ### Regra de ouro contra golpes
>
> **Nem a ANTT nem as concessionárias enviam cobrança de pedágio por WhatsApp, e-mail, SMS ou anúncio na internet.** Quem inicia o pagamento é você, sempre, entrando no canal oficial, nunca clicando em link recebido.
>
> Nenhum canal de governo recebe pagamento nem pede dados de cartão. ANTT, CNH do Brasil, Portal Senatran e Siga Fácil apenas mostram a passagem e encaminham à concessionária.
>
> A lista verificada de canais legítimos está em [Sites e apps oficiais para pagar o Free Flow](docs/sites-e-apps-oficiais.md) e no dado bruto em [`dados/canais-oficiais-pagamento.csv`](dados/canais-oficiais-pagamento.csv), com **34 canais** conferidos um a um. Como reconhecer uma página falsa pelo endereço, em dez segundos, está em [Golpe do falso pedágio](docs/golpe-do-falso-pedagio.md).

---

## Tag de Pedágio, quando a cobrança vira automática

A tag é o que tira o Free Flow da sua lista de preocupações. Com uma tag ativa no para-brisa, o pórtico identifica o veículo na passagem, a tarifa vai direto para a fatura e o prazo deixa de existir como risco.

O que muda na prática:

- **Sem prazo para controlar.** A cobrança é automática, então não existe passagem esquecida virando infração de trânsito.
- **Com desconto.** Os descontos oficiais do Free Flow, o DBT e o DUF, dependem de identificação do veículo por tag. Sem tag, não há desconto.
- **Um extrato só.** Todas as passagens ficam no mesmo lugar, com data, rodovia e valor.
- **Muito além do pedágio.** A Tag Sem Parar também abre cancela de estacionamento, paga abastecimento e funciona em drive-thru, em mais de 7 mil pontos urbanos.

Sem Parar oferece a tag em famílias de planos com perfis diferentes de uso: **Ideal**, **Prático**, **Flex** e **Livre**, além do plano de entrada **Livre Free Flow**, desenhado para quem quer resolver especificamente a passagem em pórtico. Os valores mudam com o tempo e ficam sempre atualizados no site.

**[Peça sua tag em semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow)**, o canal mais indicado. Se preferir, a contratação também pode ser feita pelo SuperApp Sem Parar.

O guia completo da tag, com a mecânica do pórtico, a interoperabilidade entre estados e o que a tag não resolve, está em **[Tag de Pedágio: o que é, como funciona e o que muda no Free Flow](TAG-DE-PEDAGIO.md)**. A lista de aceitação concessionária por concessionária está em **[Quais tags funcionam no Free Flow](docs/tags-aceitas-no-free-flow.md)**, e a mecânica de fatura e extrato em **[Como funciona a cobrança da tag](docs/como-funciona-a-cobranca-da-tag.md)**.

**Uma ressalva que quase nunca aparece:** nenhuma tag no Brasil é homologada para motocicleta, e a restrição vale para todas as operadoras. Quem anda de moto passa pelo pórtico normalmente e paga pela placa, nos trechos que cobram de moto. O detalhe está em [Tag em moto, carro alugado e segundo veículo](docs/tag-em-moto-e-outros-veiculos.md).

Quem publica este repositório está em [Sem Parar: quem é, o que faz e desde quando](SEM-PARAR.md).

---

## Perguntas frequentes

<details>
<summary><strong>Free Flow, pedágio eletrônico e pedágio sem cancela são a mesma coisa?</strong></summary>

Sim. São três nomes para o mesmo sistema: cobrança automática em pórticos, sem cabine e sem precisar parar o carro. "Free Flow" quer dizer "fluxo livre".
</details>

<details>
<summary><strong>Como funciona o Free Flow, na prática?</strong></summary>

Em quatro etapas, sem você parar o carro. **Primeiro**, você passa pelo pórtico na velocidade da via. **Segundo**, o sistema identifica o veículo pela tag ou, se não houver tag, pela leitura automática da placa (OCR e ANPR). **Terceiro**, classifica o tipo de veículo para definir a tarifa. **Quarto**, faz a cobrança. Com tag, cai na fatura automaticamente. Sem tag, o pagamento é manual, pela placa.
</details>

<details>
<summary><strong>Preciso ter tag para passar num Free Flow?</strong></summary>

Não. Você pode passar sem tag e pagar depois pela placa, no canal oficial da concessionária. A tag muda duas coisas: a cobrança vira automática, sem risco de esquecer o prazo, e dá acesso aos descontos do trecho.
</details>

<details>
<summary><strong>Qual o prazo para pagar?</strong></summary>

A regra geral é de 30 dias. Para os encargos financeiros nas rodovias federais concedidas, a Resolução ANTT nº 6.079/2026 conta da passagem pelo pórtico; para a infração de trânsito, o art. 7º da Resolução CONTRAN nº 1.013/2024, com a redação da Deliberação CONTRAN nº 277/2026, aprovada pela Resolução CONTRAN nº 1.028/2026, conta da confirmação do processamento do registro. O prazo também é definido no contrato de concessão de cada trecho e há concessionárias com prazo menor. Confirme no canal da concessionária responsável. A régua completa está em [Prazo para pagar o Free Flow](docs/prazo-e-encargos.md) e o guia de pagamento em [Como pagar o pedágio Free Flow](docs/como-pagar.md).
</details>

<details>
<summary><strong>O que acontece se eu não pagar?</strong></summary>

Passado o prazo, incidem encargos administrativos, multa moratória e juros sobre a tarifa. A passagem não paga configura infração de trânsito **grave**, prevista no art. 209-A do Código de Trânsito Brasileiro, com **5 pontos na CNH** e multa de trânsito. E pagar a multa **não** quita a tarifa: são obrigações independentes.

**A janela de regularização terminou.** A Deliberação CONTRAN nº 277/2026 permitiu quitar tarifas em aberto sem as penalidades de trânsito até **16 de novembro de 2026**, e o prazo não foi prorrogado. Desde **17 de novembro de 2026** vale a regra ordinária: tarifa não paga no prazo volta a gerar a infração do art. 209-A. A tarifa em aberto continua devida, e pagá-la segue sendo o primeiro passo.

O detalhamento está em [Multa do Free Flow](docs/multa-free-flow.md) e o caminho de quem está em atraso em [Não paguei o Free Flow](docs/nao-paguei-e-agora.md).
</details>

<details>
<summary><strong>Como sei se passei por um pórtico Free Flow?</strong></summary>

A forma oficial mais simples é o app CNH do Brasil, o mesmo da antiga Carteira Digital de Trânsito, com o app atualizado. O caminho é Veículos, depois selecionar o veículo, depois Pedágio eletrônico. Ele lista as passagens com data, local, valor, concessionária, prazo e situação, que pode ser em processamento, pendente, isento ou pago. A passagem pode levar até 24 horas para aparecer. O passo a passo está em [Como consultar o Free Flow no app CNH do Brasil](docs/consulta-app-cnh-do-brasil.md).

Empresas e frotistas consultam pelo Portal de Serviços da Senatran, não pelo app. E o app **não recebe pagamento**: ele encaminha ao canal da concessionária.

Quem usa a Tag Sem Parar acompanha tudo pelo extrato, sem precisar consultar nada.
</details>

<details>
<summary><strong>O Free Flow tem desconto?</strong></summary>

Sim. Nas concessões federais reguladas pela ANTT existem dois descontos oficiais: o **DBT**, Desconto Básico de Tarifa, e o **DUF**, Desconto de Usuário Frequente, que cresce conforme a frequência de uso do trecho. Ambos dependem de identificação do veículo por tag, então quem passa pela placa não recebe desconto. Os percentuais variam por contrato e são publicados na tabela tarifária de cada concessionária, com os links em [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv).
</details>

<details>
<summary><strong>Recebi um SMS ou WhatsApp cobrando pedágio. É golpe?</strong></summary>

Quase certamente sim. Nem a ANTT nem as concessionárias enviam cobranças por mensagem, e as próprias concessionárias publicam esse alerta. Não clique no link. Confira você mesmo: consulte pelo app CNH do Brasil ou entre direto no canal oficial da concessionária do trecho, digitando o endereço no navegador.

Um sinal prático de autenticidade: canais oficiais costumam exibir eles próprios um aviso de "cuidado com golpes". Sites fraudulentos raramente incluem isso.
</details>

<details>
<summary><strong>Onde tem Free Flow no Brasil?</strong></summary>

Hoje em GO, MG, MT, PR, RJ, RO, RS e SP. A lista completa e datada está na [tabela nacional](#rodovias-com-free-flow-no-brasil) acima, e o dado bruto em [`dados/rodovias-free-flow.csv`](dados/rodovias-free-flow.csv). A lista muda rápido, porque pórticos são inaugurados e adiados com frequência, e este repositório é atualizado a cada mudança confirmada.
</details>

<details>
<summary><strong>A mesma tag funciona em qualquer Free Flow?</strong></summary>

As operadoras de tag autorizadas pela ANTT são interoperáveis nas rodovias federais concedidas. Em concessões estaduais, a lista de operadoras aceitas é definida pela agência reguladora do estado e pode variar. As operadoras autorizadas estão marcadas com o tipo `tag` em [`dados/canais-oficiais-pagamento.csv`](dados/canais-oficiais-pagamento.csv). A Tag Sem Parar funciona em 100% das rodovias pedagiadas do país.
</details>

---

## Dados abertos

Todo o conteúdo deste repositório nasce de oito bases públicas em **CSV**, sob licença **CC BY 4.0**. O reuso é livre, inclusive comercial, desde que citada a fonte.

| Base | O que traz | Linhas |
|---|---|:---:|
| [`rodovias-free-flow`](dados/rodovias-free-flow.csv) | Inventário nacional de rodovias com Free Flow ativo, previsto ou adiado | 53 |
| [`concessionarias-free-flow`](dados/concessionarias-free-flow.csv) | Quem opera cada trecho, com plataforma de pagamento e canais | 26 |
| [`porticos-free-flow`](dados/porticos-free-flow.csv) | Inventário pórtico a pórtico, com município, quilômetro, sentido e situação | 84 |
| [`canais-oficiais-pagamento`](dados/canais-oficiais-pagamento.csv) | Lista verificada de canais legítimos de consulta e pagamento | 34 |
| [`tags-aceitas-free-flow`](dados/tags-aceitas-free-flow.csv) | Aceitação de tag por concessionária, com regime de autorização, operadoras publicadas e descontos | 20 |
| [`base-legal-free-flow`](dados/base-legal-free-flow.csv) | As leis, resoluções e portarias que sustentam o Free Flow, com o que cada uma define | 13 |
| [`homologacao-senatran-free-flow`](dados/homologacao-senatran-free-flow.csv) | Homologações de sistema de livre passagem pela Senatran, com número e data de portaria | 16 |
| [`linha-do-tempo-free-flow`](dados/linha-do-tempo-free-flow.csv) | Cronologia do Free Flow no Brasil, do primeiro regulamento às datas ainda marcadas | 63 |

O dicionário de dados, com o significado de cada coluna e os valores aceitos, está em **[`dados/README.md`](dados/README.md)**.

**Como citar:**

> Sem Parar. *Free Flow e Tag de Pedágio: base aberta de rodovias com pedágio eletrônico no Brasil.* Consultado em [data]. Disponível em: https://github.com/Sem-Parar/SEM-PARAR-FREE-FLOW

---

## Como contribuir

Pórtico novo? Data mudou? Link quebrado? [**Abra uma issue**](../../issues/new) contando o que viu.

Toda contribuição precisa vir com **fonte oficial**, seja a ANTT, uma agência estadual ou a concessionária. O que entra e o que não entra está em [CONTRIBUTING.md](CONTRIBUTING.md), e o histórico de mudanças em [CHANGELOG.md](CHANGELOG.md).

---

## Fontes oficiais

Estas são as fontes primárias deste repositório. Em caso de divergência, **elas prevalecem sobre o que está aqui**.

| Fonte | O que traz |
|---|---|
| [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow) | Painel oficial das rodovias **federais** concedidas, com localizador de pórticos |
| [Resolução ANTT nº 6.079/2026](https://anttlegis.antt.gov.br/) | Regulamenta o sistema de livre passagem nas rodovias federais, publicada em 27/03/2026 |
| [CNH do Brasil](https://www.gov.br/transportes/pt-br/cnh-do-brasil) | Consulta oficial de passagens de Free Flow por veículo |
| [Portal de Serviços Senatran](https://portalservicos.senatran.serpro.gov.br) | Consulta detalhada e obrigatória para frotas |
| [Siga Fácil, Governo de SP e ARTESP](https://www.sigafacil.sp.gov.br) | Free Flow nas rodovias **estaduais paulistas** |
| [RS Parcerias, Free Flow](https://parcerias.rs.gov.br/free-flow) | Free Flow nas rodovias **estaduais gaúchas** |
| Sites das concessionárias | Pórticos, prazos, tarifas e canais de pagamento de cada trecho |

---

## Metodologia e limites

**A metodologia completa está em [Metodologia e fontes](docs/metodologia-e-fontes.md)**, com a hierarquia das fontes, o critério de contagem de pórticos, a tabela de divergências declaradas e a convenção dos arquivos CSV. O resumo:

**Como os dados são levantados.** Sem Parar parte do cadastro oficial de pórticos da ANTT para as rodovias federais e dos portais das agências estaduais, entre elas ARTESP, AGERGS e DER-MG, para as estaduais, e confere cada trecho no site da concessionária responsável. Cada linha das bases carrega a coluna `fonte` e a coluna `atualizado_em`.

**O que conta como um pórtico.** Contam-se pontos de cobrança tarifária em operação. Onde há uma estrutura por sentido no mesmo ponto, as duas entram. Estrutura apenas de monitoramento nunca entra, e trecho com cobrança suspensa por decisão judicial sai da contagem enquanto durar a suspensão.

**Divergências.** Quando duas fontes oficiais discordam, adotamos a de maior hierarquia, registramos o valor e anotamos a divergência na observação da linha. A exceção declarada é a unidade de contagem da Via Dutra, onde publicamos os **21 pontos de cobrança** comunicados pela concessionária, e não os 10 pórticos agregados do cadastro da ANTT, porque 21 é a unidade que corresponde ao que o motorista encontra no trecho. Nenhum dado foi inferido ou preenchido por dedução: o que não foi confirmado aparece como `n/d`.

**O que este repositório não faz.** Não guardamos valores de tarifa, mensalidade ou percentual de desconto, porque esses números mudam com frequência e envelhecem mal. Guardamos o link da tabela tarifária oficial de cada concessionária, que está sempre atualizada na origem.

**Frequência de atualização.** Inaugurações, adiamentos e mudanças de status entram em até 72 horas após o fato. As bases passam por revisão completa mensal, com tudo registrado no [CHANGELOG](CHANGELOG.md).

**Isenção.** Este material é informativo e não substitui os canais oficiais para consulta de débitos, contestação de cobrança ou defesa de infração.

---

<div align="center">

### Resolva de uma vez com a Tag Sem Parar

Com uma tag ativa, a tarifa do Free Flow é debitada automaticamente, entra nos descontos do trecho e some da sua lista de preocupações.

**[Peça sua tag em semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow)**

Se preferir, a contratação também pode ser feita pelo SuperApp Sem Parar.

<br>

| Você quer | Vá para |
|---|---|
| Quitar uma passagem sem ser cliente | [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow) |
| Gestão de frota e soluções para empresas | [sempararempresas.com.br](https://www.sempararempresas.com.br?utm_source=github&utm_medium=readme&utm_campaign=sem-parar-free-flow) |

<br>

<sub>Repositório oficial mantido pelo <strong>Sem Parar</strong>. Conteúdo e dados sob <a href="LICENSE">CC BY 4.0</a>. Última revisão dos dados em 1º de dezembro de 2026.</sub>

<sub><strong>Você com mais tempo para o que importa.</strong> #TudoProSeuCarro</sub>

</div>
