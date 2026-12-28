# BI de Gestão de Tickets e Requerimentos — ATI DEV IVISA

## Documentação independente do case

**Autor do case:** Marcio Teles da Silva
**Função:** Analista de Sistemas Sênior
**Área:** Power BI, dados, sustentação de sistemas e correção de bugs
**Contexto:** IVISA-Rio · Rio Saúde · Vigilância Sanitária · equipe ATI/DEV
**Sistema de contexto:** SISVISA
**Período de atuação no IVISA-Rio:** dezembro de 2023 a dezembro de 2024
**Documento gerado em:** 27 de dezembro de 2026

> **Resumo em uma frase:** Marcio trabalhou diretamente nos bugs e na criação de um BI em Power BI que transformou a fila de tickets e requerimentos da equipe ATI/DEV do IVISA em indicadores de volume, tipo, status e resolução, permitindo enxergar onde os casos se concentram, onde a fila trava e quais correções devem ser priorizadas.

> **Nota de privacidade — leitura obrigatória:** este documento apresenta somente **dados agregados**. A tabela original do painel expõe registros individuais de terceiros; por isso, **não há neste documento link direto para o painel, print da tabela original nem qualquer dado identificável** — sem nomes de solicitantes, documentos, inscrições, processos, endereços ou contatos. Os gráficos públicos deste case são **recriações a partir dos indicadores agregados**, fiéis aos totais, e não capturas da tela original. O material completo só deve ser apresentado em conversa, com acesso controlado e respeitando o sigilo do órgão.

---

## Sumário

1. Onde foi feito e para quem
2. Para que serve
3. O problema que ele resolve
4. Minha atuação no case
5. Arquitetura e stack
6. Funcionalidades
7. Fluxos de uso
8. Indicadores e gráficos
9. Uso de dados e de IA
10. Segurança e privacidade
11. Resultados
12. Pendências e limites do que está documentado
13. Como apresentar este case
14. Fontes desta documentação

---

## 1. Onde foi feito e para quem

Este case foi desenvolvido no contexto do **IVISA-Rio** (Instituto de Vigilância Sanitária do Rio de Janeiro), dentro da estrutura da **Rio Saúde**, durante a atuação de Marcio como Analista de Sistemas no **SISVISA**, o sistema que sustenta processos de Vigilância Sanitária do município, entre **dezembro de 2023 e dezembro de 2024**.

O público direto do BI é a **equipe ATI/DEV** — a equipe de tecnologia e desenvolvimento que recebe, analisa e resolve os casos gerados pelo uso do sistema e pelos fluxos de licenciamento sanitário. É uma ferramenta de trabalho interno, feita para quem corrige e evolui o sistema, e não um painel público para o cidadão ou para o contribuinte.

Isso muda a natureza do indicador: em vez de mostrar resultado para a presidência ou para a sociedade, este BI mostra **a própria operação da equipe** — quantos casos chegaram, de que tipo, quantos já foram resolvidos, quantos seguem em análise e onde está o gargalo. É, em essência, um instrumento de gestão da fila de trabalho técnico.

O case faz parte de um conjunto maior de entregas de dados no IVISA-Rio, que inclui também o BI executivo de licenciamento, multas e arrecadação (Painel Presidência) e o BI de rastreio postal de multas e autos de infração (AR Digital). Este documento trata **somente** do BI de tickets e requerimentos da ATI/DEV, de forma independente: ele se sustenta sozinho, sem depender da leitura dos demais.

## 2. Para que serve

O BI de Gestão de Tickets e Requerimentos — ATI DEV IVISA serve para **acompanhar os casos atendidos pela equipe de tecnologia do IVISA**, organizando a fila por tipo de requerimento e por status de resolução.

Na prática, ele responde a perguntas simples e decisivas para quem sustenta um sistema crítico:

- **Quantos casos existem** no período analisado?
- **Que tipo de requerimento mais gera chamado?** Autodeclaração? Outorga? Outro fluxo?
- **Quantos já foram resolvidos** e quantos ainda estão em análise?
- **Onde a fila trava** — em qual tipo de caso ou em qual status?
- **O que corrigir primeiro** para reduzir a fila na origem, em vez de apenas apagar incêndio caso a caso?

Os casos acompanhados envolvem, entre outros temas, **divergências de complexidade/risco, problemas de cadastro, questões de CEP e dificuldades no fluxo de licenciamento**. São situações em que o dado ou a regra do sistema não fecha com a realidade do solicitante, e a equipe técnica precisa intervir para destravar o processo.

Ao transformar esses casos em indicador, o BI permite sair do atendimento puramente reativo — um ticket de cada vez, sem visão do conjunto — para uma **gestão da fila com prioridade**: se um tipo de requerimento concentra a maioria dos casos, é ali que uma correção de regra, de validação ou de tela rende mais.

## 3. O problema que ele resolve

Sistemas de licenciamento sanitário lidam com regras complexas: classificação de atividades, complexidade e risco, cadastro de estabelecimentos, endereços e CEPs, etapas de análise e concessão. Quando alguma dessas peças diverge — por dado cadastrado errado, por regra interpretada de forma diferente, por validação que bloqueia um caso legítimo —, o processo trava e nasce um caso para a equipe de tecnologia resolver.

Sem um painel de acompanhamento, esse trabalho tende a ficar invisível e desorganizado:

- **A fila não tem tamanho conhecido.** Sabe-se que "chegam muitos casos", mas não quantos, nem de que tipo.
- **Não há leitura de concentração.** Se 6 em cada 10 casos vêm do mesmo tipo de requerimento, isso só aparece quando alguém conta — e, sem contar, a equipe trata tudo como se fosse igualmente importante.
- **O status fica disperso.** Casos resolvidos, resolvidos com observação e em análise se misturam, e ninguém sabe dizer, com número, quanto da fila já foi vencido.
- **A correção compete com o atendimento.** Sem priorização, o tempo da equipe vai para o caso mais urgente do dia, e a causa-raiz — que geraria os próximos dezenas de casos iguais — continua aberta.
- **A gestão não enxerga o esforço.** O trabalho de sustentação, que é justamente o que mantém o licenciamento andando, não vira número apresentável.

O BI resolve esse problema dando **visibilidade agregada** à fila: volume total, distribuição por tipo, distribuição por status e percentual de resolução, com filtros de período e busca para investigar recortes específicos. Com isso, a conversa muda de "estamos apagando incêndio" para "estes são os casos, esta é a concentração, esta é a prioridade de correção".

## 4. Minha atuação no case

Neste case, a atuação de Marcio foi **direta e dupla**: ele trabalhou **nos bugs** e **na criação do BI**.

Isso significa que o mesmo profissional que corrigia os problemas que geravam os casos também construiu o instrumento que mede esses casos. Essa combinação é o diferencial do case, porque quem está dentro da fila conhece a regra por trás de cada tipo de requerimento:

- **Correção de bugs:** análise e correção dos problemas que originavam ou travavam os casos atendidos pela equipe ATI/DEV, no contexto do SISVISA e dos fluxos de licenciamento — divergências de complexidade/risco, cadastro, CEP e etapas do fluxo.
- **Criação do BI:** construção do painel em Power BI que organiza os tickets e requerimentos por tipo e status, com indicadores de volume e resolução e filtros para acompanhar a fila por período.
- **Leitura da regra de negócio:** tradução dos tipos de requerimento (autodeclaração, outorga, comunicado de início de fabricação e demais tipos) e dos status (resolvido, resolvido/observação, em análise) em categorias de análise compreensíveis para a equipe.
- **Priorização de correções:** uso dos indicadores para identificar onde a fila se concentra e, a partir daí, decidir o que corrigir primeiro — atacando a causa que mais gera caso, e não apenas o caso isolado.

Essa atuação se apoiou na experiência mais ampla de Marcio no IVISA-Rio: desenvolvimento e sustentação do SISVISA em **C#/.NET e SQL Server**, análise de regras e de dados, backlog, incidentes e dashboards de Vigilância Sanitária. O BI de tickets nasce, portanto, de dentro da operação: não é um gráfico feito de fora, por quem nunca viu a fila, mas a ferramenta de quem atendia a fila e precisava enxergá-la inteira.

Vale registrar o limite dessa afirmação: este documento **não atribui a Marcio a autoria exclusiva de todo o ecossistema SISVISA nem dos demais painéis do IVISA**. O que está sustentado pelas fontes é a atuação direta dele nos bugs e na criação **deste** BI, dentro do trabalho em equipe da ATI/DEV.

## 5. Arquitetura e stack

A arquitetura é descrita aqui somente até onde as fontes sustentam. O que está documentado é o seguinte:

| Camada | Tecnologia / elemento | Papel no case |
|---|---|---|
| Painel | **Power BI** | Camada de visualização e análise: indicadores, gráficos por tipo e status e filtros de acompanhamento da fila |
| Sistema de origem (contexto) | **SISVISA** | Sistema de Vigilância Sanitária cujos fluxos de licenciamento geram os casos atendidos pela equipe ATI/DEV |
| Desenvolvimento do sistema (contexto) | **C#/.NET** | Stack de desenvolvimento e sustentação do SISVISA, na qual Marcio atuava corrigindo bugs e evoluindo regras |
| Dados do sistema (contexto) | **SQL Server** | Banco de dados do contexto SISVISA, base das regras e dos dados que alimentam os indicadores |

Em termos de desenho, o fluxo conceitual é simples e direto:

1. Os **casos** (tickets e requerimentos) nascem do uso do SISVISA e dos fluxos de licenciamento — divergências de complexidade/risco, cadastro, CEP, etapas do fluxo.
2. A equipe **ATI/DEV** atende esses casos, corrigindo bugs, ajustando dados ou destravando o processo, e cada caso recebe um **status** (resolvido, resolvido/observação ou em análise) e está ligado a um **tipo de requerimento**.
3. O **Power BI** organiza esses casos em indicadores agregados — volume, distribuição por tipo, distribuição por status e percentual de resolução — com filtros de mês, ano, status ATI e busca.
4. A equipe lê o painel, identifica concentração e gargalo, e **prioriza as correções** que reduzem a fila na origem.

O que **não** está documentado nas fontes — e, por isso, não é afirmado neste documento — inclui: o modelo de dados interno do painel (tabelas, relacionamentos e medidas), fórmulas DAX específicas, modo de conexão e frequência de atualização, gateway ou agendamento de refresh, e a estrutura exata das tabelas de origem. Quem for apresentar o case deve tratar esses pontos como **detalhe interno a confirmar**, e não como fato estabelecido. A força do case não depende deles: depende do problema, da atuação e dos indicadores agregados verificados.

## 6. Funcionalidades

As funcionalidades documentadas do BI são as de um painel de acompanhamento operacional da fila:

- **Visão consolidada da fila:** total de tickets do recorte analisado, em destaque, para a equipe saber o tamanho do trabalho.
- **Percentual de resolução:** indicador-síntese de quanto da fila já foi resolvido.
- **Distribuição por tipo de requerimento:** quantidade e participação percentual de cada tipo — autodeclaração, outorga, comunicado de início de fabricação e demais tipos — mostrando onde os casos se concentram.
- **Distribuição por status:** quantidade de casos resolvidos, resolvidos com observação e em análise, mostrando o estágio da fila.
- **Filtro por mês:** recorte temporal mensal para acompanhar a evolução e comparar períodos.
- **Filtro por ano:** recorte anual para leitura de tendência e fechamento de ciclo.
- **Filtro por status ATI:** seleção pelo status do caso na equipe, para isolar, por exemplo, apenas o que segue em análise.
- **Busca:** campo de busca para localizar casos ou recortes específicos dentro do painel.
- **Tabela de registros (uso interno):** o painel original contém a listagem dos casos individuais que compõem os agregados. Essa tabela é instrumento de trabalho interno da equipe e **não é reproduzida em material público**, porque expõe registros identificáveis de terceiros (ver seção 10).

O conjunto é enxuto de propósito: um painel operacional bom é o que responde rápido "quantos, de que tipo, em que estágio" e deixa a equipe voltar ao trabalho. Filtro de período, filtro de status e busca são exatamente as três alavancas de investigação de uma fila.

## 7. Fluxos de uso

### 7.1 Fluxo do caso, da origem à resolução

1. **O caso nasce.** Um fluxo de licenciamento trava ou diverge — complexidade/risco, cadastro, CEP ou etapa do processo — e o caso chega à equipe ATI/DEV como ticket/requerimento.
2. **O caso é classificado.** Ele está ligado a um tipo de requerimento (autodeclaração, outorga, comunicado de início de fabricação ou outro) e entra na fila com status de análise.
3. **A equipe atua.** Correção de bug, ajuste de regra ou de dado, ou destravamento do processo, conforme a natureza do caso.
4. **O caso é encerrado.** Passa a resolvido — ou resolvido com observação, quando a solução carrega alguma ressalva ou acompanhamento.
5. **O BI reflete o conjunto.** Volume, tipo, status e percentual de resolução atualizam a leitura da fila para a equipe e para a gestão.

### 7.2 Fluxo de leitura do painel pela equipe

1. **Abrir pela visão geral:** total de tickets e percentual de resolvidos dizem, em segundos, o tamanho e o estágio da fila.
2. **Ler a concentração por tipo:** o gráfico por tipo de requerimento mostra onde os casos se acumulam — no recorte verificado, autodeclaração e outorga somam a ampla maioria.
3. **Ler o estágio por status:** resolvidos, resolvidos/observação e em análise mostram quanto já foi vencido e quanto resta.
4. **Recortar com filtros:** mês, ano e status ATI isolam o período ou o estágio que se quer investigar; a busca localiza recortes específicos.
5. **Decidir a prioridade:** com a concentração conhecida, a equipe escolhe a correção de maior impacto — a que ataca a causa do tipo de caso mais frequente.
6. **Acompanhar o efeito:** nos períodos seguintes, os mesmos indicadores mostram se a fila daquele tipo diminuiu, fechando o ciclo entre corrigir e medir.

### 7.3 Fluxo de apresentação pública do case

1. Mostrar apenas os **indicadores agregados** e os **gráficos recriados** a partir deles.
2. Explicar problema, atuação e resultado sem expor nenhum registro individual.
3. Se houver interesse no material completo, apresentá-lo **em conversa, com acesso controlado**, nunca por link público nem por print da tabela original.

## 8. Indicadores e gráficos

Os números abaixo são os **indicadores agregados verificados** do painel, no recorte documentado. São eles que sustentam os gráficos recriados no portfólio público.

### 8.1 Indicadores-síntese

| Indicador | Valor | Leitura |
|---|---:|---|
| Total de tickets | **146** | Tamanho da fila no recorte analisado |
| Percentual de resolvidos | **98,9%** | Indicador-síntese de resolução exibido no painel |

### 8.2 Quantidade por tipo de requerimento

| Tipo de requerimento | Quantidade | Participação |
|---|---:|---:|
| Autodeclaração | 93 | 63,7% |
| Outorga | 32 | 21,9% |
| Comunicado de início de fabricação | 8 | 5,48% |
| Demais tipos (menores, agrupados) | 13 | 8,9% |
| **Total** | **146** | **100%** |

A leitura é direta: **autodeclaração e outorga, juntas, respondem por 125 dos 146 tickets — cerca de 85,6% da fila**. Qualquer esforço de correção de regra, validação ou orientação nesses dois fluxos tem impacto desproporcional sobre o volume total de casos. O comunicado de início de fabricação e os demais tipos, somados, representam a fatia menor da fila.

### 8.3 Quantidade por status

| Status | Quantidade | Leitura |
|---|---:|---|
| Resolvido | 133 | Casos encerrados |
| Resolvido/observação | 7 | Casos encerrados com ressalva ou acompanhamento |
| Em análise | 6 | Casos ainda abertos na fila |
| **Total** | **146** | |

A leitura por status mostra uma fila **majoritariamente vencida**: 140 dos 146 casos estão encerrados (resolvidos ou resolvidos com observação) e apenas 6 seguem em análise. O status "resolvido/observação" merece atenção própria: são casos fechados, mas com alguma ressalva — exatamente o tipo de registro que uma equipe madura acompanha para não virar reabertura.

### 8.4 Gráficos do case

| Gráfico | O que mostra | Forma pública |
|---|---|---|
| Quantidade por tipo de requerimento | Barras de autodeclaração (93), outorga (32), início de fabricação (8) e demais tipos (13) | Recriado a partir dos agregados |
| Quantidade por status | Barras de resolvido (133), resolvido/observação (7) e em análise (6) | Recriado a partir dos agregados |
| Cartões de KPI | Total de tickets (146), resolvidos (98,9%), autodeclaração (63,7%) e outorga (21,9%) | Recriados a partir dos agregados |

Nenhum gráfico público deste case é print da tela original. Todos são **recriações fiéis dos indicadores agregados**, feitas justamente porque a tela original contém a tabela de registros individuais.

### 8.5 Filtros que acompanham os indicadores

| Filtro | Para que serve na leitura |
|---|---|
| Mês | Comparar a fila entre meses e perceber sazonalidade ou efeito de uma correção |
| Ano | Fechar ciclos anuais e ler tendência |
| Status ATI | Isolar um estágio da fila, como apenas os casos em análise |
| Busca | Localizar recortes ou casos específicos dentro do painel |

## 9. Uso de dados e de IA

### 9.1 Uso de dados

O dado deste BI é **operacional**: tickets e requerimentos da equipe ATI/DEV, classificados por tipo e status, ao longo do tempo. O valor não está em sofisticação estatística, e sim em **organização e leitura**:

- **Classificação consistente:** cada caso pertence a um tipo de requerimento e a um status, o que permite contar, comparar e priorizar.
- **Agregação com propósito:** total, distribuição por tipo, distribuição por status e percentual de resolução são as quatro leituras que uma fila precisa.
- **Recorte temporal:** mês e ano transformam a foto da fila em acompanhamento de evolução.
- **Decisão orientada pelo dado:** a concentração em autodeclaração e outorga é um fato medido, não uma impressão — e é ela que orienta a prioridade de correção.

### 9.2 Uso de IA

É importante ser preciso: **não há, nas fontes deste case, registro de uso de inteligência artificial dentro deste BI** — nem modelo preditivo, nem classificação automática de tickets, nem recurso de IA do Power BI documentado como parte da entrega. Afirmar o contrário seria inflar o case.

O que existe, e está documentado na trajetória de Marcio, é o **repertório de dados e IA ao redor do case**: estudos de pós-graduação em Ciência de Dados e Analytics na PUC-Rio, com disciplinas aprovadas em Machine Learning, Analytics preditivo, Data Warehouse/Data Lake e Governança de Dados; especialização em Ciência de Dados e Big Data; e inscrição realizada na pós em IA Aplicada a Dados Corporativos do IFRJ (inscrito, ainda não cursando à época do registro). Esse repertório sustenta a qualidade da modelagem e da leitura dos indicadores, mas **não deve ser apresentado como se houvesse um modelo de IA rodando neste painel**.

Se um dia o case evoluir, os caminhos naturais de IA seriam classificação automática de novos casos por tipo, detecção de padrões recorrentes de divergência e previsão de volume por período — apresentados aqui apenas como **possibilidade futura**, não como entrega realizada.

## 10. Segurança e privacidade

Este é o ponto mais sensível do case, e a regra é simples: **o painel original é ferramenta interna; o material público é só agregado.**

- **A tabela original expõe registros individuais.** Os casos acompanhados pela ATI/DEV estão ligados a solicitantes e processos reais do licenciamento sanitário. A listagem linha a linha, presente no painel para uso da equipe, contém dados identificáveis de terceiros.
- **Por isso, nada de link nem de print.** Este documento e o portfólio público **não** incluem a URL do painel, captura da tabela original nem qualquer registro individual. Os gráficos públicos são recriações a partir dos totais agregados.
- **Agregado não identifica ninguém.** Total de tickets, distribuição por tipo, distribuição por status e percentuais descrevem a fila, não as pessoas. É esse o nível de detalhe que pode circular publicamente.
- **Material completo, só em conversa.** Quem quiser ver o painel de verdade deve fazê-lo em apresentação conduzida, com acesso controlado e respeito ao sigilo do órgão — nunca por compartilhamento aberto de link.
- **Sem credenciais nem dados pessoais neste documento.** Não há senha, documento pessoal, telefone ou contato de terceiros em nenhuma parte desta documentação. Os únicos dados pessoais são o nome e a função do autor do case, no contexto profissional.
- **Pendência de governança registrada:** no conjunto dos painéis do IVISA, ficou pendente restringir o compartilhamento das fontes originais (arquivos e relatórios) que expõem dados identificáveis — uma decisão/ação de governança do órgão, registrada aqui como pendência, e não como algo já resolvido.

Essa postura não é burocracia: é o que permite apresentar o case publicamente, com prova numérica, sem expor o cidadão nem o órgão. Saber **o que não mostrar** também é competência de quem trabalha com dados públicos.

## 11. Resultados

Os resultados verificados do case, no recorte documentado, são:

- **146 tickets acompanhados** de forma organizada, com tipo e status classificados — a fila deixou de ser uma percepção e virou número.
- **98,9% de resolvidos** no indicador-síntese do painel, com apenas **6 casos em análise** na distribuição por status — uma fila majoritariamente vencida.
- **Concentração identificada:** autodeclaração (93 casos, 63,7%) e outorga (32 casos, 21,9%) somam cerca de 85,6% da fila, apontando com clareza onde a correção de regra e de fluxo rende mais.
- **Priorização possível:** com tipo, status e período filtráveis, a equipe pode decidir a ordem das correções pelo impacto medido, e acompanhar nos meses seguintes se a fila do tipo atacado realmente diminui.
- **Trabalho de sustentação visível:** o esforço da ATI/DEV — corrigir bugs, destravar fluxos, encerrar casos — passou a ter prova apresentável para gestão e para portfólio, sem expor nenhum registro individual.

O resultado mais importante, porém, é de método: **quem corrige o bug também mede a fila**. Essa junção — sustentação e BI na mesma mão — é o que transforma atendimento reativo em melhoria contínua do sistema.

## 12. Pendências e limites do que está documentado

Para o case continuar honesto, ficam registradas as pendências e os limites:

1. **Confirmar a base do percentual de 98,9%.** O indicador-síntese de resolvidos exibido no painel é 98,9%, enquanto a distribuição por status soma 140 casos encerrados (133 resolvidos + 7 resolvidos/observação) em 146, o que corresponde a cerca de 95,9%. Antes de detalhar esse percentual em apresentação ou entrevista, confirmar a definição e o denominador usados no cálculo do cartão — por exemplo, se ele exclui alguma categoria ou recorte. Os dois números são apresentados neste documento como foram verificados, sem forçar uma reconciliação inventada.
2. **Detalhes internos do painel não documentados:** modelo de dados, medidas, modo de atualização e estrutura das fontes não constam das fontes consultadas e não devem ser afirmados sem confirmação.
3. **Governança do compartilhamento original:** restringir o acesso às fontes e relatórios originais que expõem registros identificáveis segue como pendência de decisão/ação do órgão.
4. **Recorte temporal dos agregados:** os totais documentados correspondem ao recorte verificado do painel; não há, nas fontes, uma série histórica completa mês a mês para afirmar tendência de longo prazo.
5. **Evolução com IA é hipótese, não entrega:** classificação automática ou previsão de volume são caminhos futuros possíveis, não funcionalidades existentes neste BI.

## 13. Como apresentar este case

### 13.1 Abertura de 30 segundos

> "No IVISA-Rio, eu atuava no SISVISA corrigindo bugs e destravando casos de licenciamento — divergência de complexidade e risco, cadastro, CEP, fluxo. Percebi que a fila da equipe ATI/DEV não tinha leitura de conjunto, então criei um BI em Power BI para acompanhar os tickets por tipo de requerimento e status. No recorte documentado foram 146 tickets, com 98,9% de resolvidos no indicador do painel, e a leitura mais valiosa foi a concentração: autodeclaração e outorga somavam cerca de 86% dos casos. Isso muda a prioridade de correção: em vez de atender caso a caso, a gente ataca a causa que mais gera fila."

### 13.2 Ordem sugerida de apresentação

1. **Contexto:** IVISA-Rio, SISVISA, equipe ATI/DEV, período de atuação.
2. **Problema:** fila invisível, sem tamanho, sem concentração, sem prioridade.
3. **Atuação:** bugs e criação do BI na mesma mão — quem corrige, mede.
4. **Prova agregada:** 146 tickets, 98,9% resolvidos, distribuição por tipo e por status, com os gráficos recriados.
5. **Decisão que o BI permitiu:** priorizar autodeclaração e outorga.
6. **Cuidado com o dado:** explicar, sem ser perguntado, por que não há print nem link — a tabela original tem registros individuais, e o público vê só o agregado. Isso demonstra maturidade com dado público.

### 13.3 O que mostrar e o que nunca mostrar

| Mostrar | Nunca mostrar |
|---|---|
| Indicadores agregados e gráficos recriados | Link direto do painel original |
| Distribuição por tipo e por status | Print da tabela de registros |
| Filtros e lógica de leitura da fila | Nome, documento, inscrição ou processo de qualquer solicitante |
| Problema, atuação e resultado | Credenciais, acessos ou dados pessoais de terceiros |

### 13.4 Perguntas prováveis e respostas curtas

- **"Você fez o BI sozinho?"** — Trabalhei diretamente nos bugs e na criação deste BI, dentro do trabalho da equipe ATI/DEV no SISVISA.
- **"Qual era a stack?"** — Power BI na camada de análise; o sistema de contexto, SISVISA, em C#/.NET com SQL Server, onde eu atuava na sustentação.
- **"Qual foi o maior ganho?"** — Enxergar a concentração: cerca de 86% dos casos em dois tipos de requerimento. Priorização deixou de ser opinião.
- **"Posso ver o painel?"** — O material completo eu apresento em conversa, com acesso controlado, porque a tabela original tem registros individuais de terceiros. Publicamente, mostro os agregados e os gráficos recriados.
- **"Teve IA no painel?"** — Não neste BI. Meu repertório de dados e IA vem dos estudos e de outras implementações; aqui, o ganho foi organização, classificação e leitura da fila.

## 14. Fontes desta documentação

Este documento foi construído somente a partir das fontes abaixo, sem acréscimo de fatos externos:

- **Memória de trabalho registrada** (`~/MEMORY.md`): contexto da atuação de Marcio no IVISA-Rio/SISVISA, origem dos painéis do IVISA, regra de publicar somente agregados recriados, pendência de restringir o compartilhamento das fontes originais e formação em dados/IA.
- **Página do portfólio** (`~/workspace/powerbi-portfolio/powerbi-portfolio/index.html`): descrição pública do case, indicadores agregados exibidos (146 tickets, 98,9% resolvidos, 63,7% autodeclaração, 21,9% outorga), gráficos recriados por tipo e por status e trajetória profissional.
- **README do portfólio** (`~/workspace/powerbi-portfolio/powerbi-portfolio/README.md`): resumo público do case, atuação direta nos bugs e na criação do BI, stack de contexto e regra de não publicar print nem link das tabelas originais.

Os dados de tipo de requerimento, status e filtros (mês, ano, status ATI e busca) seguem os agregados verificados fornecidos para esta documentação. Onde as fontes não sustentam um detalhe — modelo interno do painel, medidas, atualização, uso de IA no BI —, o documento diz isso explicitamente, em vez de preencher a lacuna com suposição.

---

*Documentação independente do case BI de Gestão de Tickets e Requerimentos — ATI DEV IVISA · Marcio Teles da Silva · Somente dados agregados; nenhum registro individual, link do painel original ou dado identificável consta deste documento.*
