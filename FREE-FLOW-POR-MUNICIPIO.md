# Free Flow por município: as 67 cidades com pórtico de cobrança no Brasil

**Sessenta e sete municípios brasileiros têm pelo menos um pórtico de Free Flow cobrando tarifa hoje, distribuídos por 36 rodovias, 20 concessionárias e 8 estados: São Paulo, Paraná, Goiás, Minas Gerais, Rondônia, Rio Grande do Sul, Rio de Janeiro e Mato Grosso. A tabela abaixo lista todos, com a rodovia, o quilômetro, quantos pórticos e quem cobra. Use Ctrl+F, ou Cmd+F no Mac, e procure o nome da sua cidade.**

Se a sua cidade não estiver na lista, **não existe cobrança de Free Flow nela**, e qualquer mensagem dizendo o contrário merece desconfiança. **Há uma exceção, em Mato Grosso:** os 12 pórticos das MT-130, MT-020 e MT-326 começaram a cobrar em outubro de 2026 e as concessionárias não publicam o município de cada um. Eles estão num [bloco próprio](#pórticos-sem-município-divulgado), com as cidades dos trechos.

> Publicado em 26 de agosto de 2026. Última atualização em 1º de dezembro de 2026.
> Parte do repositório [Free Flow e Tag de Pedágio, pelo Sem Parar](README.md). Gerada a partir de [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv).

---

## Índice

- [Sua cidade tem Free Flow?](#sua-cidade-tem-free-flow)
- [Pórticos sem município divulgado](#pórticos-sem-município-divulgado)
- [Como ler esta tabela](#como-ler-esta-tabela)
- [Os dois municípios onde duas regras se encontram](#os-dois-municípios-onde-duas-regras-se-encontram)
- [Cidades que têm pórtico e não têm cobrança](#cidades-que-têm-pórtico-e-não-têm-cobrança)
- [Perguntas frequentes](#perguntas-frequentes)
- [Fontes oficiais](#fontes-oficiais)

---

## Sua cidade tem Free Flow?

Todos os municípios com pórtico de cobrança **em operação**, em ordem alfabética. São 67 registros para 67 municípios, e a coincidência é só aritmética: alguns pórticos ficam na divisa entre duas cidades e um deles tem o município em divergência entre as fontes, enquanto São Bernardo do Campo aparece em três registros, um por pórtico do Sistema Anchieta-Imigrantes.

| Município | UF | Rodovia | km | Pórticos | Quem cobra |
|---|:---:|---|---|:---:|---|
| **Abadia de Goiás** | GO | BR-060 | 172 / 182,6 | 2 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Acreúna** | GO | BR-060 | 325,89 / 326 | 2 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Alto Garças** | MT | BR-364 | 51,6 | 1 | [Way-364](estados/free-flow-mt.md) |
| **Alto Paraíso** | RO | BR-364 | 562,3 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Alumínio / Sorocaba** | SP | SP-270 | 83 | 1 | [Motiva Sorocabana](concessionarias/free-flow-motiva-ccr.md) |
| **Ampére** | PR | PR-182 | 517,4 | 1 | [EPR Iguaçu](concessionarias/free-flow-epr.md) |
| **Antônio Prado** | RS | ERS-122 | 108,3 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Araçoiaba da Serra** | SP | SP-270 | 111 | 1 | [Motiva Sorocabana](concessionarias/free-flow-motiva-ccr.md) |
| **Arujá** | SP | SP-088 | 37+150 (norte) e 37+780 (sul) | 1 | [Novo Litoral](concessionarias/free-flow-novo-litoral.md) |
| **Belo Oriente** | MG | BR-381 | 227,5 | 1 | [Nova 381](concessionarias/free-flow-nova-381.md) |
| **Bertioga** | SP | SP-098 | 92+740 | 1 | [Novo Litoral](concessionarias/free-flow-novo-litoral.md) |
| **Bom Jesus de Goiás** | GO | BR-452 | 99,85 | 1 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Bom Jesus de Goiás** | GO | BR-452 | 147,59 | 1 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Cacoal** | RO | BR-364 | 272,4 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Caeté** | MG | BR-381 | 411,85 | 1 | [Nova 381](concessionarias/free-flow-nova-381.md) |
| **Candeias do Jamari** | RO | BR-364 | 686,9 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Capela de Santana** | RS | ERS-240 | 30,1 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Caraguatatuba** | SP | SP-099 | 13+500 | 1 | [Tamoios](rodovias/free-flow-tamoios.md) |
| **Carlos Barbosa** | RS | ERS-446 | 6 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Dobrada** | SP | SP-326 | 307 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Farroupilha** | RS | ERS-122 | 45,5 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Governador Valadares** | MG | BR-381 | 176,55 | 1 | [Nova 381](concessionarias/free-flow-nova-381.md) |
| **Guarulhos** | SP | SP-021 | 135 | 2 | [Via SP Serra](concessionarias/free-flow-rodoanel-norte.md) |
| **Ibiá** | MG | BR-262 | 665,1 | 1 | [Way-262](concessionarias/free-flow-way-262.md) |
| **Indiara** | GO | BR-060 | 233,75 / 233,85 | 2 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Ipê** | RS | ERS-122 | 151,9 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Itaguaí** | RJ | BR-101 | 414,9 | 1 | [RioSP](concessionarias/free-flow-motiva-ccr.md) |
| **Itápolis** | SP | SP-333 | 179 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Jaboticabal** | SP | SP-333 | 110 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Jaguaraçu** | MG | BR-381 | 280,15 | 1 | [Nova 381](concessionarias/free-flow-nova-381.md) |
| **Jandaia** | GO | BR-060 | 281,6 / 281,7 | 2 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Jataí** | GO | BR-060 | 439,15 | 1 | [Way-364](estados/free-flow-go.md) |
| **Jataí / Mineiros** | GO | BR-364 | 258,66 | 1 | [Way-364](estados/free-flow-go.md) |
| **Jataizinho** | PR | BR-369 | 126 | 2 | [EPR Paraná](concessionarias/free-flow-epr.md) |
| **João Monlevade** | MG | BR-381 | 342,27 | 1 | [Nova 381](concessionarias/free-flow-nova-381.md) |
| **Mangaratiba** | RJ | BR-101 | 447,3 | 1 | [RioSP](concessionarias/free-flow-motiva-ccr.md) |
| **Marialva / Mandaguari** | PR | BR-376 | 196 | 2 | [EPR Paraná](concessionarias/free-flow-epr.md) |
| **Mauá da Serra** | PR | BR-376 | 294,8 | 1 | [PRVias](concessionarias/free-flow-motiva-ccr.md) |
| **Miracatu** | SP | SP-055 | 389+560 | 1 | [Novo Litoral](concessionarias/free-flow-novo-litoral.md) |
| **Mogi das Cruzes** | SP | SP-088 | 41+600 (norte) e 40+800 (sul) | 1 | [Novo Litoral](concessionarias/free-flow-novo-litoral.md) |
| **Monte Alto** | SP | SP-323 | 19+081 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Monte Sião** | MG | MG-459 | 12,7 | 1 | [EPR Sul de Minas](concessionarias/free-flow-epr.md) |
| **Nova Serrana** | MG | BR-262 | 452,95 | 1 | [Way-262](concessionarias/free-flow-way-262.md) |
| **Ouro Preto do Oeste** | RO | BR-364 | 399,3 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Paraty** | RJ | BR-101 | 538,5 | 1 | [RioSP](concessionarias/free-flow-motiva-ccr.md) |
| **Pedra Preta** | MT | BR-364 | 106,106 | 1 | [Way-364](estados/free-flow-mt.md) |
| **Pimenta Bueno** | RO | BR-364 | 122,2 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Pimenta Bueno** | RO | BR-364 | 221,3 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Pirangi** | SP | SP-351 | 184+281 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Portelândia** | GO | BR-364 | 340,415 | 1 | [Way-364](estados/free-flow-go.md) |
| **Presidente Castelo Branco / Mandaguaçu** | PR | BR-376 | 145,8 | 2 | [EPR Paraná](concessionarias/free-flow-epr.md) |
| **Rolândia / Arapongas** | PR | BR-369 | 180,2 | 2 | [EPR Paraná](concessionarias/free-flow-epr.md) |
| **Santa Helena de Goiás** | GO | BR-452 | 44,9 | 1 | [Rota Verde](concessionarias/free-flow-rota-verde.md) |
| **Santa Lúcia** | PR | BR-163 | 154 | 1 | [EPR Iguaçu](concessionarias/free-flow-epr.md) |
| **Santa Lúcia** | PR | BR-163 | 156,1 | 1 | [EPR Iguaçu](concessionarias/free-flow-epr.md) |
| **Santos** | SP | SP-055 | 236+000 | 1 | [Novo Litoral](concessionarias/free-flow-novo-litoral.md) |
| **São Bernardo do Campo** | SP | SP-150 | 33 | 2 | [Ecovias dos Imigrantes](rodovias/free-flow-anchieta-imigrantes.md) |
| **São Bernardo do Campo** | SP | SP-160 | 29 | 1 | [Ecovias dos Imigrantes](rodovias/free-flow-anchieta-imigrantes.md) |
| **São Bernardo do Campo** | SP | SP-160 | 37,3 | 1 | [Ecovias dos Imigrantes](rodovias/free-flow-anchieta-imigrantes.md) |
| **São Paulo; Guarulhos; Arujá** | SP | BR-116 | 204 a 231 | 21 | [RioSP](concessionarias/free-flow-motiva-ccr.md) |
| **São Roque** | SP | SP-270 | 48 | 1 | [Motiva Sorocabana](concessionarias/free-flow-motiva-ccr.md) |
| **São Sebastião do Caí** | RS | ERS-122 | 4,6 | 1 | [CSG](concessionarias/free-flow-csg.md) |
| **Simão Pereira** | MG | BR-040 | 831 | 1 | [Elovias](estados/free-flow-mg.md#br-040-o-pórtico-que-trocou-de-lugar-antes-de-existir) |
| **Taiúva** | SP | SP-326 | 357 | 1 | [Ecovias Noroeste Paulista](concessionarias/free-flow-ecovias.md) |
| **Tamarana** | PR | PR-445 | 2,47 | 1 | [PRVias](concessionarias/free-flow-motiva-ccr.md) |
| **Theobroma / Jaru** | RO | BR-364 | 452,3 | 1 | [Nova 364](concessionarias/free-flow-nova-364.md) |
| **Vitorino** | PR | PR-280 | 234,3 | 1 | [EPR Iguaçu](concessionarias/free-flow-epr.md) |

**Total de 109 pórticos de cobrança em operação**, somando a tabela acima e o bloco de Mato Grosso abaixo.

---

## Pórticos sem município divulgado

Duas concessões estaduais de Mato Grosso começaram a cobrar em outubro de 2026 e publicam o quilômetro de cada pórtico, mas não o município. Preferimos registrar a lacuna a atribuir cidade por dedução. **Se você mora ou passa por uma das cidades destes trechos, considere que pode haver cobrança.**

| Trecho | Cidades do trecho | Rodovia | km | Pórticos | Quem cobra |
|---|---|---|---|:---:|---|
| Rota dos Grãos | Primavera do Leste e Paranatinga (MT) | MT-130 | 133,6; 145,6; 171,1; 195,9; 225,8; 247,7 | 6 | [Rota dos Grãos](estados/free-flow-mt.md) |
| Rota da Integração | Paranatinga, Campinápolis, Água Boa e Canarana (MT) | MT-020 | 403; 464; 516; 597; 640 | 5 | [Rota da Integração](estados/free-flow-mt.md) |
| Rota da Integração | idem | MT-326 | 190 | 1 | [Rota da Integração](estados/free-flow-mt.md) |

Quando as concessionárias divulgarem o município de cada pórtico, os registros entram na tabela principal.

---

## Como ler esta tabela

Três coisas evitam leitura errada.

**Pórtico na divisa aparece com os dois nomes.** Cinco registros trazem duas cidades separadas por barra, como `Rolândia / Arapongas` e `Theobroma / Jaru`. É um pórtico só, registrado sob os dois municípios porque fica exatamente na divisa. Procure pelo nome da sua cidade e você encontra.

**Um registro tem o município em divergência, e não em divisa.** O pórtico P2 da Way-364, no km 258,66 da BR-364, aparece como `Jataí / Mineiros`. A Deliberação ANTT nº 248/2026 nomeia a praça como Jataí, e a concessionária e a imprensa local situam o ponto em Mineiros. Enquanto as fontes discordam, o registro fica sob os dois nomes, para que quem procura qualquer uma das duas cidades encontre a cobrança que existe.

**A Via Dutra é um registro só para três cidades.** O trecho metropolitano da BR-116 tem 21 pontos de cobrança distribuídos entre **São Paulo, Guarulhos e Arujá**, e a fonte oficial não publica quantos ficam em cada município. Registramos como o dado existe, sem inventar a divisão. É o único registro ativo da base que agrega mais de um ponto por linha, e o motivo está explicado em [Metodologia e fontes](docs/metodologia-e-fontes.md).

**A coluna Pórticos conta estruturas que cobram.** Onde há uma estrutura por sentido no mesmo ponto, as duas contam, e você paga uma vez por travessia. É o caso dos pares da BR-060 da Rota Verde, em Goiás, e do Rodoanel Norte, em Guarulhos. Na concessão da Way-364, também em Goiás, cada ponto é um pórtico único, com cobrança nos dois sentidos.

---

## Os dois municípios onde duas regras se encontram

Na maior parte das cidades da lista há um operador só, com uma regra só. **Em dois municípios paulistas convivem duas concessionárias diferentes, com regras diferentes para o mesmo motorista**, e por isso eles têm página própria.

| Município | Quem cobra ali | O que muda entre elas |
|---|---|---|
| **[Guarulhos](municipios/free-flow-guarulhos.md)** | RioSP, na Via Dutra, e Via SP Serra, no Rodoanel Norte | Na Dutra a moto paga meia tarifa e é proibido usar tag; no Rodoanel a moto paga tarifa cheia. Canais de pagamento diferentes |
| **[Arujá](municipios/free-flow-aruja.md)** | RioSP, na Via Dutra, e Novo Litoral, na SP-088 | Na Dutra a moto paga; na SP-088 a moto é isenta. E a praça física de Arujá continua em operação na Dutra, ao lado do pórtico |

Nos dois casos, pagar no canal errado não quita a sua passagem.

---

## Cidades que têm pórtico e não têm cobrança

Existem estruturas de pórtico instaladas que **não cobram nada**, e saber disso é defesa contra golpe.

| Onde | Situação |
|---|---|
| **Itariri (SP)**, SP-055, km 369+860 e 360+200 | Duas estruturas que operam apenas como monitoramento de tráfego |
| **Ibiúna, Piedade, Tapiraí, Pilar do Sul, Capão Bonito, São Miguel Arcanjo e Salto de Pirapora (SP)**, nas SP-079, SP-139, SP-250 e SP-264 | Estruturas da 2ª etapa da Rota Sorocabana, instaladas e sem cobrança, com início adiado |

**Cobrança apresentada como sendo de qualquer um desses pontos é motivo de desconfiança.** A lista completa, com status por estrutura, está em [`dados/porticos-free-flow.csv`](dados/porticos-free-flow.csv), e como reconhecer uma página falsa está em [Golpe do falso pedágio](docs/golpe-do-falso-pedagio.md).

---

## Perguntas frequentes

<details>
<summary><strong>Minha cidade não está na lista. Posso receber cobrança de Free Flow?</strong></summary>

Pela passagem dentro da sua cidade, não: se ela não aparece na tabela, não há pórtico cobrando ali, com a exceção das cidades dos trechos de Mato Grosso listados no [bloco próprio](#pórticos-sem-município-divulgado). Mas você pode receber cobrança legítima por ter passado por um pórtico em **outra** cidade, numa viagem. A cobrança é do trecho por onde você passou, não do lugar onde você mora.

O que nunca acontece é cobrança chegando por WhatsApp, SMS ou e-mail. Quem inicia o pagamento é sempre o motorista.
</details>

<details>
<summary><strong>Como sei se passei por um pórtico?</strong></summary>

A forma oficial mais simples é o app **CNH do Brasil**, com o app atualizado, no caminho Veículos, depois o veículo, depois Pedágio eletrônico. Ele mostra as passagens registradas, com data, local, valor, concessionária e prazo, e encaminha ao canal de pagamento. Empresas consultam pelo Portal de Serviços Senatran. O passo a passo está em [Como consultar o Free Flow no app CNH do Brasil](docs/consulta-app-cnh-do-brasil.md).
</details>

<details>
<summary><strong>Quantos municípios têm Free Flow no Brasil?</strong></summary>

Sessenta e sete identificados, em 1º de dezembro de 2026, mais os trechos de Mato Grosso cujos pórticos ainda não têm município divulgado. Ao todo são 109 pórticos de cobrança em operação. O número muda com frequência: o mais novo é São Bernardo do Campo (SP), com os quatro pórticos do Sistema Anchieta-Imigrantes, e o próximo é Colina (SP), na SP-326, autorizada pela ARTESP a começar em 1º de dezembro de 2026 e ainda sem confirmação de que a cobrança começou.
</details>

<details>
<summary><strong>Por que dois pórticos na mesma cidade?</strong></summary>

Depende do caso. Em Goiás, na BR-060, há uma estrutura para cada sentido da pista no mesmo ponto, e você paga uma vez por travessia. Em Bom Jesus de Goiás e em Pimenta Bueno são dois pontos de cobrança distintos, em quilômetros diferentes da mesma rodovia, e cada um cobra por si.
</details>

<details>
<summary><strong>Onde vejo o que muda de cidade para cidade?</strong></summary>

A regra é definida no contrato de cada concessão, então o que muda mesmo é a concessionária, não o município. O panorama por estado está nas páginas de [São Paulo](estados/free-flow-sp.md), [Paraná](estados/free-flow-pr.md), [Goiás](estados/free-flow-go.md), [Minas Gerais](estados/free-flow-mg.md), [Rondônia](estados/free-flow-ro.md), [Rio Grande do Sul](estados/free-flow-rs.md), [Rio de Janeiro](estados/free-flow-rj.md) e [Mato Grosso](estados/free-flow-mt.md), e quem cobra o quê está em [Concessionárias com Free Flow no Brasil](CONCESSIONARIAS-FREE-FLOW.md).
</details>

---

## Fontes oficiais

| Fonte | O que traz |
|---|---|
| [ANTT, Free Flow](https://www.gov.br/antt/pt-br/free-flow) | Cadastro de pórticos das concessões federais, com busca por rodovia, trecho, concessionária ou município |
| [Siga Fácil, Governo de SP e ARTESP](https://www.sigafacil.sp.gov.br) | Free Flow nas rodovias estaduais paulistas |
| [RS Parcerias, Free Flow](https://parcerias.rs.gov.br/free-flow) | Free Flow nas rodovias estaduais gaúchas |
| Sites das concessionárias | Prazos, canais de pagamento e regras de isenção de cada trecho |

Em caso de divergência, as fontes oficiais prevalecem sobre o que está aqui. Como cada dado foi levantado está em [Metodologia e fontes](docs/metodologia-e-fontes.md).

Falta a sua cidade, ou algo mudou? [Abra uma issue](../../issues/new) com a fonte oficial.

---

### Passa por pórtico em mais de uma cidade?

Quem viaja atravessa pontos de cobrança de concessionárias diferentes, cada uma com seu canal e seu prazo. Com uma tag ativa, tudo isso vira uma linha de fatura, com os descontos de cada trecho, e nenhum prazo depende da sua memória.

**[Peça sua tag em semparar.com.br](https://www.semparar.com.br/free-flow?utm_source=github&utm_medium=municipios&utm_campaign=sem-parar-free-flow)**, o canal mais indicado. Se preferir, a contratação também pode ser feita pelo SuperApp Sem Parar.

Passou e não é cliente? Dá para quitar só aquela passagem, pela placa, em [pedagioeletronicosemparar.com.br](https://www.pedagioeletronicosemparar.com.br?utm_source=github&utm_medium=municipios&utm_campaign=sem-parar-free-flow).

<sub>Índice publicado pelo <strong>Sem Parar</strong> sob <a href="LICENSE">CC BY 4.0</a>. Use, adapte e redistribua à vontade, bastando citar a fonte.</sub>
