# BI Executivo IVISA — Painel Presidência

## Licenciamento sanitário, multas, arrecadação e divergências SINAE × SISVISA

**Case de Marcio Teles da Silva**
Analista de Sistemas Sênior · Power BI, dados e sistemas · Rio de Janeiro, Brasil
Contato profissional: marcio@mtsinforj.com.br

| Item | Descrição |
|---|---|
| **Case** | BI Executivo de Licenciamento Sanitário, Multas e Arrecadação — Painel Presidência |
| **Contexto** | IVISA-Rio / Rio Saúde — Vigilância Sanitária do Rio de Janeiro |
| **Sistema de origem** | SISVISA, com cruzamento e divergências em relação à base SINAE |
| **Período de atuação de Marcio** | Dezembro de 2023 a dezembro de 2024 |
| **Atuação** | SISVISA em C#/.NET, SQL Server, regras de negócio e dados por trás dos indicadores |
| **Formato do painel** | Power BI, com 4 páginas de análise |
| **Temas do painel** | Licenciamento sanitário, multas, arrecadação LSF e divergências SINAE × SISVISA |
| **Natureza deste documento** | Documentação independente e pública do case, somente com números agregados |

> **Aviso de privacidade — leia antes de compartilhar.** Este documento **não contém link do Power BI, print de tela, tabela de detalhe nem qualquer dado identificável de terceiros** (sem nomes, documentos, inscrições, endereços ou processos individuais). As páginas de detalhe do painel original contêm registros individuais; por isso, o acesso a elas e qualquer captura de tela são restritos ao ambiente autorizado do IVISA. Para apresentação pública, recrutamento e portfólio, usam-se **apenas os indicadores agregados** reproduzidos aqui, com gráficos recriados a partir desses totais. O material completo só pode ser mostrado em conversa, no ambiente e com a autorização adequados.

---

## Sumário

1. [Onde foi feito e para quem](#1-onde-foi-feito-e-para-quem)
2. [Para que serve](#2-para-que-serve)
3. [O problema](#3-o-problema)
4. [Atuação de Marcio Teles da Silva](#4-atuação-de-marcio-teles-da-silva)
5. [Arquitetura e stack](#5-arquitetura-e-stack)
6. [Funcionalidades](#6-funcionalidades)
7. [Fluxos de leitura e de decisão](#7-fluxos-de-leitura-e-de-decisão)
8. [Indicadores e gráficos](#8-indicadores-e-gráficos)
9. [Uso de dados e de IA](#9-uso-de-dados-e-de-ia)
10. [Segurança e privacidade](#10-segurança-e-privacidade)
11. [Resultados](#11-resultados)
12. [Pendências e limites desta documentação](#12-pendências-e-limites-desta-documentação)
13. [Como apresentar este case](#13-como-apresentar-este-case)
14. [Fontes](#14-fontes)

---

## 1. Onde foi feito e para quem

O Painel Presidência é um BI executivo do **IVISA-Rio**, no contexto da **Rio Saúde**, voltado à gestão da **Vigilância Sanitária do município do Rio de Janeiro**. Como o próprio nome indica, o público principal é a **presidência e a alta gestão**: quem precisa enxergar, em poucos minutos, o tamanho da regularização sanitária da cidade, onde a fiscalização precisa agir e como a arrecadação está evoluindo.

Por trás do painel está o **SISVISA**, o sistema que sustenta a operação de vigilância sanitária — licenciamento, multas e os dados que alimentam os indicadores. Foi nesse sistema, e nas regras e dados que ele produz, que Marcio atuou entre **dezembro de 2023 e dezembro de 2024**, como Analista de Sistemas na Rio Saúde / IVISA-Rio.

Em resumo, são três camadas de público e de uso:

| Público | O que busca no painel |
|---|---|
| **Presidência e alta gestão** | Visão executiva: escala do licenciamento, comportamento das multas, arrecadação e tamanho das pendências de regularização |
| **Gestão operacional da fiscalização** | Onde agir: quem foi multado e continua sem licença, quem nunca licenciou, quem deixou de renovar |
| **Equipe de tecnologia e dados** | Confiabilidade da base: divergências entre SINAE e SISVISA e consistência das regras que geram cada indicador |

Este documento descreve o case para um quarto público: **recrutadores, clientes e parceiros** que avaliam a trajetória de Marcio. Para esse público, vale somente a camada agregada — os totais e as tendências —, nunca os registros individuais por trás deles.

## 2. Para que serve

O painel responde, de forma visual e comparável ano a ano, às perguntas centrais da gestão sanitária:

- **Quantos estabelecimentos estão licenciados?** E como esse total evoluiu ao longo dos anos?
- **Quantos foram multados?** A fiscalização está alcançando mais ou menos estabelecimentos?
- **A multa está convertendo em regularização?** Dos multados em um ano, quantos obtiveram licença no ano seguinte — e quantos continuam sem?
- **Qual é o tamanho do passivo de regularização?** Quantas inscrições (IM) estão ativas sem licença, quantos nunca licenciaram e quantos deixaram de renovar?
- **Quanto se arrecada?** Como evoluiu a arrecadação LSF ao longo do tempo?
- **As bases conversam?** Onde SINAE e SISVISA divergem, e o que isso significa para a confiabilidade do número apresentado à gestão?

A função do BI, portanto, não é apenas "mostrar gráfico": é **transformar a operação do SISVISA em decisão** — priorizar fiscalização, acompanhar a regularização, dimensionar o passivo e prestar contas da arrecadação com números que a gestão pode comparar entre períodos.

## 3. O problema

A vigilância sanitária de uma cidade do porte do Rio lida com **centenas de milhares de estabelecimentos e inscrições**. Sem uma visão executiva consolidada, a gestão enfrenta problemas típicos de operação grande e descentralizada:

1. **Escala invisível.** Licenciamentos, multas e renovações acontecem todos os dias no sistema operacional. Sem agregação, ninguém enxerga se a regularização está crescendo, estagnada ou regredindo.
2. **Multa sem acompanhamento de efeito.** Multar é uma ação; saber se o multado se regularizou depois é outra. Sem cruzar "multados em 2023" com "licença em 2024", a gestão não sabe se a fiscalização está produzindo conformidade ou apenas punição repetida.
3. **Passivo desconhecido.** Estabelecimento ativo sem licença, quem nunca licenciou e quem não renovou são três problemas diferentes, com ações diferentes. Sem separá-los em indicadores próprios, o esforço de fiscalização é mal direcionado.
4. **Arrecadação sem série histórica.** O valor arrecadado em um ano isolado diz pouco. É a evolução ao longo dos anos que mostra tendência, efeito de campanhas de regularização e saúde financeira do processo.
5. **Divergência entre bases.** Quando SINAE e SISVISA não batem, cada área defende um número. O painel executivo precisa expor a divergência como indicador próprio, para que a correção da base seja tratada como parte da gestão — e não escondida atrás de um total aparentemente fechado.
6. **Regra escondida no sistema.** Indicador bom depende de regra clara: quem conta como licenciado, em que ano, com qual situação. Se a regra vive só dentro do código do sistema operacional, o BI vira uma fotografia sem legenda. Parte do trabalho é justamente sustentar a regra e o dado na origem.

É esse conjunto — escala, efeito da fiscalização, passivo, arrecadação, divergência de bases e regra na origem — que o Painel Presidência organiza em **4 páginas de análise**.

## 4. Atuação de Marcio Teles da Silva

Marcio atuou na **Rio Saúde / IVISA-Rio de dezembro de 2023 a dezembro de 2024**, no **SISVISA**, com desenvolvimento em **C#/.NET** e **SQL Server**. No contexto deste case, a atuação dele se concentra em três frentes que sustentam o painel:

### 4.1. O sistema por trás do BI

O indicador executivo é a ponta visível de um sistema operacional. Marcio trabalhou no SISVISA — o sistema que registra licenciamento, multas e demais atos da vigilância sanitária — com evolução, correções e sustentação. Quem sustenta o sistema de origem entende onde o dado nasce, onde ele pode nascer errado e o que precisa ser corrigido na fonte, em vez de apenas "maquiar" o gráfico.

### 4.2. Regras de negócio dos indicadores

Cada número do Painel Presidência depende de uma definição: o que conta como licenciado em determinado ano, como um multado é cruzado com a licença do ano seguinte, o que caracteriza IM ativa sem licença, nunca ter licenciado ou não ter renovado. Marcio atuou na **análise das regras e dos dados que alimentam os indicadores**, que é o trabalho que separa um dashboard confiável de um dashboard apenas bonito.

### 4.3. Dados e consistência entre bases

O painel expõe **divergências entre SINAE e SISVISA**. Trabalhar com SQL Server e com a base do SISVISA significa investigar por que os números divergem, onde está a inconsistência e qual correção — de regra, de cadastro ou de processo — faz as bases convergirem. A divergência, tratada assim, deixa de ser ruído e vira indicador de qualidade do dado.

> **Delimitação honesta da atuação.** Este documento não afirma que Marcio tenha sido o autor único do Painel Presidência, nem atribui a ele, isoladamente, os resultados de licenciamento e arrecadação da cidade — esses são resultados da instituição e da operação como um todo. O que se documenta aqui é a atuação dele no sistema, nas regras e nos dados que tornam esses indicadores possíveis e confiáveis, dentro da equipe do IVISA-Rio. É exatamente o perfil que o portfólio dele resume: *"transformo dados operacionais em decisão — e sustento o sistema por trás deles."*

## 5. Arquitetura e stack

Somente o que está sustentado nas fontes do portfólio e do currículo é afirmado aqui. Detalhes internos de infraestrutura do IVISA (servidores, rede, agendamentos, credenciais, endereços de acesso) **não são descritos**, por sigilo institucional e por não serem necessários para entender o case.

### 5.1. Camadas do case

```text
Operação de vigilância sanitária
        │
        ▼
SISVISA — sistema operacional (C#/.NET + SQL Server)
  licenciamento · multas · renovações · situação das inscrições
        │
        ├── cruzamento / comparação com a base SINAE
        │     (divergências expostas como indicador)
        ▼
Regras e dados dos indicadores
  definições de licenciado, multado, não renovado,
  nunca licenciado, IM ativa sem licença, arrecadação LSF
        │
        ▼
Power BI — Painel Presidência (4 páginas de análise)
  visão executiva agregada + páginas de detalhe restritas
        │
        ▼
Presidência e gestão
  decisão de fiscalização, regularização e arrecadação
```

### 5.2. Stack sustentada pelas fontes

| Camada | Tecnologia / elemento | Sustentação |
|---|---|---|
| Painel executivo | **Power BI** (4 páginas de análise) | Case descrito no portfólio como BI do IVISA-Rio |
| Sistema operacional de origem | **SISVISA** | Atuação registrada no currículo e no portfólio |
| Desenvolvimento do sistema | **C# / .NET** | Atuação de Marcio no SISVISA |
| Banco de dados | **SQL Server** | Atuação de Marcio; consultas, regras e consistência dos dados |
| Base comparada | **SINAE** | Divergências SINAE × SISVISA são um dos temas do painel |
| Indicadores financeiros | **Arrecadação LSF** | Série histórica apresentada no painel |

O repertório geral de Marcio em BI — DAX, Power Query, modelagem de dados, ETL e KPIs — está documentado no portfólio como frente de entrega dele. Este documento, porém, **não atribui uma técnica específica de modelagem a este painel em particular**, porque as fontes consultadas descrevem o case pelo sistema, pelas regras e pelos indicadores, e não pela implementação interna do arquivo do BI. Da mesma forma, as siglas **SINAE**, **LSF** e **IM** são mantidas como aparecem nas fontes, sem expansão inventada.

## 6. Funcionalidades

As funcionalidades abaixo descrevem o que o Painel Presidência permite à gestão fazer, a partir dos temas e indicadores documentados. Os nomes oficiais internos de cada uma das 4 páginas não são reproduzidos nesta documentação pública; os temas são apresentados pelo assunto que analisam.

### 6.1. Visão executiva do licenciamento

- Total de licenciados por ano, com série histórica longa (de 2016 a 2024 nos agregados verificados).
- Leitura imediata da escala atual da regularização sanitária da cidade.
- Base de comparação para metas, campanhas e prestação de contas.

### 6.2. Análise de multas e do efeito da fiscalização

- Total de multados por ano (agregados verificados de 2020 e 2023).
- Cruzamento decisivo: dos multados em 2023, quantos estavam **com licença em 2024** e quantos seguiam **sem licença** — o indicador que mede se a multa converte em regularização.

### 6.3. Dimensionamento do passivo de regularização

Três recortes complementares, que pedem ações diferentes:

- **IM ativa sem licença em 2024** — inscrição ativa, operação presumida, sem a licença correspondente.
- **Nunca licenciaram** — quem jamais entrou no processo de licenciamento.
- **Não renovaram de 2023 para 2024** — quem estava regular e deixou de renovar, o grupo mais próximo da regularização e, em geral, o de recuperação mais rápida.

### 6.4. Acompanhamento da arrecadação LSF

- Série histórica da arrecadação (agregados verificados de 2019 e 2024).
- Leitura de tendência para a gestão financeira do processo de licenciamento.

### 6.5. Divergências SINAE × SISVISA

- Exposição das divergências entre as duas bases como informação de gestão.
- Apoio à correção de cadastro, regra e processo, para que o número executivo seja defensável.

### 6.6. Páginas de detalhe (uso restrito)

Além da visão agregada, o painel original possui páginas de detalhe com **registros individuais**. Elas servem à operação autorizada — localizar e tratar casos concretos — e é exatamente por conterem dados identificáveis de terceiros que **não são reproduzidas, capturadas ou linkadas** nesta documentação nem no portfólio público. Ver a seção 10.

## 7. Fluxos de leitura e de decisão

### 7.1. Fluxo executivo (presidência)

1. Abrir o painel e ler os grandes números: licenciados, multados, passivo e arrecadação.
2. Comparar o ano atual com a série histórica para identificar tendência.
3. Identificar o ponto de atenção do período — por exemplo, multados que seguem sem licença ou queda de renovação.
4. Cobrar plano de ação da área responsável com base no indicador, e acompanhar o efeito no período seguinte.

### 7.2. Fluxo de priorização da fiscalização

1. Partir do passivo dimensionado: IM ativa sem licença, nunca licenciados e não renovados.
2. Priorizar pelo recorte de maior retorno esperado — em geral, quem não renovou e quem foi multado e continua sem licença já são conhecidos da operação.
3. Executar a ação fiscalizatória ou de regularização no processo operacional (fora do BI).
4. Medir o efeito no painel: o cruzamento multados × licença do ano seguinte mostra se a ação converteu.

### 7.3. Fluxo de qualidade do dado

1. Observar as divergências SINAE × SISVISA apresentadas no painel.
2. Investigar a causa na origem: regra do SISVISA, cadastro ou processo de atualização entre bases.
3. Corrigir na fonte — sistema, regra ou dado — em vez de ajustar manualmente o relatório.
4. Confirmar a convergência no indicador de divergência dos períodos seguintes.

### 7.4. Fluxo de apresentação pública do case (portfólio)

1. Usar somente os agregados desta documentação.
2. Recriar os gráficos a partir dos totais, sem print nem link do painel original.
3. Explicar a atuação no SISVISA, nas regras e nos dados.
4. Oferecer a apresentação do material completo apenas em conversa apropriada e autorizada — nunca por link público.

## 8. Indicadores e gráficos

Todos os números abaixo são **agregados verificados** do painel, já publicados em forma resumida no portfólio de Marcio. Nenhum registro individual compõe esta tabela.

### 8.1. Tabela de indicadores agregados

| # | Indicador | Período | Valor agregado | Leitura |
|---|---|---|---|---|
| 1 | Total de licenciados | 2016 | **2.891** | Ponto de partida da série histórica |
| 2 | Total de licenciados | 2024 | **100.498** | Escala atual da regularização sanitária |
| 3 | Total de multados | 2020 | **27.611** | Alcance da fiscalização naquele ano |
| 4 | Total de multados | 2023 | **37.788** | Alcance da fiscalização, em crescimento |
| 5 | Multados em 2023 **com** licença em 2024 | 2023 → 2024 | **10.981** | Parcela que se regularizou após a multa |
| 6 | Multados em 2023 **sem** licença em 2024 | 2023 → 2024 | **32.539** | Parcela que segue irregular — foco da fiscalização |
| 7 | IM ativa sem licença | 2024 | **393.889** | Tamanho do passivo de regularização |
| 8 | Nunca licenciaram | até 2024 | **351.274** | Quem jamais entrou no licenciamento |
| 9 | Não renovaram | 2023 → 2024 | **16.307** | Quem estava regular e deixou de renovar |
| 10 | Arrecadação LSF | 2019 | **R$ 31,1 milhões** | Ponto de partida da série financeira |
| 11 | Arrecadação LSF | 2024 | **R$ 61,3 milhões** | Arrecadação atual, cerca do dobro da de 2019 |

> **Nota de leitura responsável.** Os recortes acima vêm de definições e cruzamentos próprios do painel (por exemplo, o cruzamento de multados de 2023 com a situação de licença em 2024, e os recortes de passivo por situação da inscrição). Por isso, **não se deve somar recortes de naturezas diferentes** — como "nunca licenciaram" + "não renovaram" — esperando reproduzir outro total do painel, sem conhecer a definição exata de cada indicador. Nesta documentação pública, cada número é apresentado com o seu recorte, exatamente como verificado, sem recombinação inventada.

### 8.2. Gráficos recriados a partir dos agregados

É assim que o case é apresentado publicamente: gráficos **recriados** dos totais acima, sem captura da tela original. Em Markdown, a leitura visual pode ser feita pelas barras proporcionais abaixo (valores exatos na tabela 8.1).

**Licenciados por ano**

```text
2016 | █                                   2.891
2024 | ██████████████████████████████████  100.498
```

**Multados por ano**

```text
2020 | ██████████████████████████          27.611
2023 | ██████████████████████████████████  37.788
```

**Multados em 2023, pela situação de licença em 2024**

```text
Com licença em 2024 | ███████████                       10.981
Sem licença em 2024 | ██████████████████████████████████  32.539
```

**Passivo de regularização (recortes distintos — não somar)**

```text
IM ativa sem licença (2024) | ██████████████████████████████████  393.889
Nunca licenciaram           | ██████████████████████████████      351.274
Não renovaram (2023→2024)   | ██                                   16.307
```

**Arrecadação LSF por ano**

```text
2019 | █████████████████                  R$ 31,1 mi
2024 | ██████████████████████████████████  R$ 61,3 mi
```

### 8.3. Leituras derivadas dos agregados

As comparações abaixo são aritmética simples sobre os valores da tabela 8.1 — não são novos dados do painel:

- **Licenciados:** de 2.891 (2016) para 100.498 (2024), um total cerca de **35 vezes maior** no fim da série.
- **Multados:** de 27.611 (2020) para 37.788 (2023), crescimento de aproximadamente **37%** no alcance anual da fiscalização entre os dois anos verificados.
- **Efeito da multa:** no cruzamento 2023 → 2024, o grupo **sem** licença (32.539) é cerca de **3 vezes** o grupo **com** licença (10.981) — a maior parte dos multados daquele recorte ainda não havia se regularizado no ano seguinte, o que aponta onde a fiscalização e a regularização assistida precisam concentrar esforço.
- **Arrecadação LSF:** de R$ 31,1 milhões (2019) para R$ 61,3 milhões (2024), crescimento de aproximadamente **97%** — praticamente o dobro.

## 9. Uso de dados e de IA

### 9.1. Uso de dados

O case é, antes de tudo, um trabalho de **dados operacionais virando gestão**:

- **Dado na origem:** licenciamento, multas e situação das inscrições nascem no SISVISA, sistema sustentado com C#/.NET e SQL Server.
- **Regra explícita:** cada indicador depende de definição de negócio analisada e sustentada — quem conta, em qual ano, em qual situação.
- **Cruzamento entre períodos:** o indicador mais valioso do painel não é um total isolado, e sim o cruzamento "multado em 2023 × licença em 2024", que mede efeito, não apenas atividade.
- **Cruzamento entre bases:** as divergências SINAE × SISVISA tratam a qualidade do dado como indicador de primeira classe.
- **Série histórica:** licenciados desde 2016 e arrecadação desde 2019 permitem ler tendência, não só fotografia.

### 9.2. Uso de IA

**Não há registro, nas fontes deste case, de uso de inteligência artificial dentro do Painel Presidência ou do SISVISA** — e esta documentação não inventa esse uso. O painel é um BI executivo clássico: regra de negócio, dado consistente e visualização para decisão.

A relação de Marcio com IA é documentada em outra frente da trajetória dele — estudos de Ciência de Dados e Analytics na PUC-Rio (com disciplinas aprovadas em Machine Learning, Analytics preditivo, Data Warehouse/Data Lake e Governança de Dados), especialização em Ciência de Dados e Big Data, inscrição realizada na pós em IA Aplicada a Dados Corporativos do IFRJ e implementações próprias — e tem documentação independente própria. Misturar essa frente a este case, sem sustentação, enfraqueceria os dois: aqui, a prova é BI, sistema e regra bem sustentados.

Se um dia o painel evoluir com IA — por exemplo, priorização preditiva de fiscalização sobre o passivo de regularização —, o pré-requisito continuará sendo o que este case já demonstra: **base consistente e regra clara antes do modelo**.

## 10. Segurança e privacidade

Este é um case de órgão público com dados de estabelecimentos e responsáveis. O tratamento correto dessa fronteira faz parte do próprio case — e da forma como ele é apresentado.

### 10.1. O que é público neste case

- Os **indicadores agregados** da tabela 8.1 e os gráficos recriados a partir deles.
- A descrição do contexto, dos temas do painel e da atuação profissional de Marcio.
- O contato profissional dele, já público no portfólio.

### 10.2. O que é restrito — e por quê

- **Link de acesso ao painel original:** não é divulgado. Um link compartilhado pode expor as páginas de detalhe a quem não deveria vê-las.
- **Prints e capturas de tela:** não são publicados. As páginas de detalhe contêm **tabelas com registros individuais de terceiros**; uma captura aparentemente inofensiva pode expor nomes, documentos, inscrições e situações de estabelecimentos identificáveis.
- **Registros individuais, em qualquer formato:** nenhum nome, documento, inscrição, endereço ou processo individual aparece nesta documentação, no portfólio ou em apresentações públicas do case.
- **Detalhes internos de infraestrutura e acesso:** não são descritos, por sigilo institucional.

### 10.3. Princípio aplicado

> **Agregado se publica; detalhe se protege.** A prova pública do trabalho é o indicador e a tendência. O registro individual só existe para a operação autorizada, dentro do ambiente do IVISA.

Foi esse princípio que levou à retirada, do portfólio público, de links antigos que expunham tabelas com dados identificáveis, substituindo-os por gráficos recriados somente com agregados. Restringir o compartilhamento das fontes originais no ambiente de BI permanece como providência recomendada ao detentor do painel (ver seção 12).

Nenhuma senha, credencial ou dado pessoal de Marcio ou de terceiros consta deste documento.

## 11. Resultados

Os resultados abaixo são os que os próprios indicadores agregados demonstram. São resultados **da instituição e da operação de vigilância sanitária**; a contribuição documentada de Marcio é a atuação no sistema, nas regras e nos dados que sustentam a medição deles (seção 4).

| Resultado | Evidência agregada |
|---|---|
| **Regularização em outra escala** | Licenciados saltam de 2.891 em 2016 para **100.498 em 2024** |
| **Fiscalização mais ampla** | Multados crescem de 27.611 em 2020 para **37.788 em 2023** |
| **Passivo finalmente dimensionado** | **393.889** IM ativas sem licença em 2024; **351.274** que nunca licenciaram; **16.307** que não renovaram de 2023 para 2024 |
| **Efeito da multa medido, não presumido** | Dos multados de 2023 no recorte do painel, **10.981** tinham licença em 2024 e **32.539** seguiam sem — a gestão sabe onde agir |
| **Arrecadação praticamente dobrada** | LSF de R$ 31,1 milhões em 2019 para **R$ 61,3 milhões em 2024** |
| **Qualidade do dado na pauta executiva** | Divergências SINAE × SISVISA expostas como tema do painel da presidência, e não escondidas na operação |

Para a trajetória de Marcio, o resultado profissional do case é demonstrar, com números verificáveis em nível agregado, a combinação rara que o portfólio dele posiciona: **entender a decisão, sustentar o sistema de origem (C#/.NET e SQL Server), cuidar da regra e do dado, e entregar o indicador que a gestão usa**.

## 12. Pendências e limites desta documentação

Transparência sobre o que este documento **não** resolve e **não** afirma:

1. **Restrição das fontes originais.** Links antigos do BI que expunham tabelas com registros identificáveis foram removidos do portfólio público. Restringir o compartilhamento dessas fontes no próprio ambiente de BI/Drive é providência do detentor institucional do painel e permanece recomendada — esta documentação não tem poder sobre o acesso interno do IVISA.
2. **Definições formais dos indicadores.** As definições exatas de cada recorte (critérios de contagem, janelas e cruzamentos) vivem no ambiente do painel e do SISVISA. Aqui, os números são reproduzidos com seus recortes, sem recombinação — conforme a nota da seção 8.1.
3. **Siglas mantidas como nas fontes.** SINAE, LSF e IM não são expandidas nesta documentação, para não registrar como fato uma expansão não sustentada pelas fontes consultadas.
4. **Nomes internos das 4 páginas.** Não reproduzidos; os temas são descritos pelo assunto analisado.
5. **Implementação interna do arquivo do BI.** Técnicas específicas de modelagem deste painel não são afirmadas, por não estarem sustentadas nas fontes do case (seção 5.2).
6. **IA no painel.** Não documentada nas fontes; nenhuma afirmação é feita (seção 9.2).
7. **Atualização dos números.** Os agregados verificados vão até 2024. Números de anos posteriores só devem entrar nesta documentação quando verificados da mesma forma — em nível agregado e sem exposição de detalhe.
8. **Autoria e crédito institucional.** O painel é um produto do IVISA-Rio e de sua equipe. Este documento registra a atuação de Marcio sem apropriação indevida do resultado institucional.

## 13. Como apresentar este case

Roteiro curto e seguro para entrevista, reunião com cliente ou apresentação do portfólio — em linguagem simples, sem expor dado restrito.

### 13.1. Abertura (30 segundos)

> "No IVISA-Rio, a Vigilância Sanitária do Rio, eu atuei no SISVISA — o sistema por trás do licenciamento e das multas — em C#/.NET e SQL Server, cuidando das regras e dos dados que alimentam o Painel Presidência, o BI executivo com 4 páginas de análise sobre licenciamento, multas, arrecadação e divergências entre as bases SINAE e SISVISA."

### 13.2. Os números que contam a história (1 minuto)

1. "Licenciados: de **2.891 em 2016** para **100.498 em 2024**."
2. "Multados: **37.788 em 2023** — e o painel cruza com o ano seguinte: **10.981** se regularizaram, **32.539** seguiam sem licença. É esse cruzamento que mostra onde a fiscalização precisa agir."
3. "O passivo é grande e agora é conhecido: **393.889** inscrições ativas sem licença, **351.274** que nunca licenciaram e **16.307** que não renovaram."
4. "Arrecadação LSF: de **R$ 31,1 milhões em 2019** para **R$ 61,3 milhões em 2024**, praticamente o dobro."

### 13.3. O diferencial (30 segundos)

> "Muita gente entrega o gráfico. Eu sustento também o sistema que gera o dado e a regra que define o indicador. Quando SINAE e SISVISA divergem, eu sei investigar na origem — no código e no banco — em vez de ajustar o relatório na mão."

### 13.4. A fronteira de privacidade (dizer sempre)

> "As páginas de detalhe do painel têm registros individuais de estabelecimentos, então eu não publico link nem print dessas telas. O que eu mostro publicamente são os indicadores agregados, com gráficos recriados. O material completo eu apresento em conversa, no ambiente adequado."

Essa frase não é uma limitação da apresentação — é uma demonstração prática de governança de dados, e deve ser dita com orgulho profissional.

### 13.5. O que nunca fazer ao apresentar

- Não abrir, linkar ou projetar o painel original fora do ambiente autorizado.
- Não mostrar print, foto de tela ou tabela com registros individuais, nem "só um pedacinho".
- Não citar nome, documento, inscrição ou caso concreto de estabelecimento algum.
- Não somar recortes diferentes para inventar um total novo.
- Não atribuir a si, sozinho, os resultados institucionais da cidade; atribuir a atuação no sistema, nas regras e nos dados.
- Não prometer número mais recente que o verificado (2024) sem verificação agregada equivalente.

### 13.6. Fechamento sugerido

> "Esse case resume meu trabalho: dado operacional virando decisão, com o sistema por trás sustentado. É o mesmo cuidado que eu levo para qualquer operação com relatório manual, base divergente ou indicador em que ninguém confia."

## 14. Fontes

Documentação construída somente a partir das fontes abaixo e dos agregados verificados nelas registrados. Nenhuma fonte com dado identificável foi reproduzida.

- Portfólio público de Marcio Teles da Silva — página principal (`index.html`) e `README.md` do repositório do portfólio: descrição do case, atuação no SISVISA em C#/.NET e SQL Server, período na Rio Saúde / IVISA-Rio (dez/2023–dez/2024), indicadores agregados em destaque e a política de publicar somente agregados, sem print nem link das tabelas de detalhe.
- Memória de trabalho do portfólio (`MEMORY.md`): registro de que os BI do IVISA contêm tabelas com registros identificáveis de terceiros, de que os gráficos públicos são recriados só com agregados, da remoção dos links antigos que expunham esses dados e da pendência de restringir o compartilhamento das fontes originais.

---

*Documentação independente do case BI Executivo IVISA — Painel Presidência, de Marcio Teles da Silva. Somente indicadores agregados; sem link do painel, sem print e sem dados identificáveis de terceiros. Contato profissional: marcio@mtsinforj.com.br.*
