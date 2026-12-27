# SmartLuz — Evolução do Site Institucional e Governança Digital

## Case de Marcio Teles da Silva

**Documento independente de case**  
**Tema:** apoio de TI à evolução do site institucional, arquitetura da informação e publicação de conteúdos de governança  
**Profissional:** Marcio Teles da Silva — Analista de Sistemas Sênior  
**Organização atendida:** SmartLuz  
**Natureza da atuação:** apoio técnico à estruturação/evolução do site institucional, a partir de esboço elaborado pela Comunicação Corporativa e encaminhado pela Coordenação de TI  
**Contato profissional:** marcio@mtsinforj.com.br

> **Leitura correta deste case:** Marcio não é apresentado como autor integral do site da SmartLuz. A evidência disponível mostra um pedido de **apoio e colaboração** para evoluir o site existente: criar a aba **Institucional**, remover a aba de **Ouvidoria**, organizar nove subabas de políticas, ética, conduta e identidade institucional e trocar a apresentação visual da tela inicial por uma sequência simultânea de três fotos do Rio de Janeiro iluminado. Este documento não inventa datas de execução, tecnologia específica, resultados numéricos ou métricas de acesso que não estejam comprovados nas fontes consultadas.

---

## Sumário

1. [Onde foi feito e para quem](#1-onde-foi-feito-e-para-quem)
2. [Para que serve](#2-para-que-serve)
3. [O problema](#3-o-problema)
4. [Atuação de Marcio: apoio entre TI e Comunicação](#4-atuação-de-marcio-apoio-entre-ti-e-comunicação)
5. [Arquitetura da informação](#5-arquitetura-da-informação)
6. [Funcionalidades e conteúdo](#6-funcionalidades-e-conteúdo)
7. [Fluxos de aprovação e publicação](#7-fluxos-de-aprovação-e-publicação)
8. [Indicadores de sucesso qualitativos](#8-indicadores-de-sucesso-qualitativos)
9. [Uso de IA e dados](#9-uso-de-ia-e-dados)
10. [Segurança, privacidade e governança](#10-segurança-privacidade-e-governança)
11. [Resultados observáveis](#11-resultados-observáveis)
12. [Pendências e limites da evidência](#12-pendências-e-limites-da-evidência)
13. [Como apresentar este case](#13-como-apresentar-este-case)
14. [Fontes e rastreabilidade](#14-fontes-e-rastreabilidade)

---

## 1. Onde foi feito e para quem

O trabalho foi realizado para a **SmartLuz**, no contexto da evolução do seu **site institucional**.

A demanda chegou a Marcio por meio da **Coordenação de TI** da empresa. A mensagem de encaminhamento informa que a **Comunicação Corporativa** havia elaborado o esboço do material necessário e agradece o apoio e a colaboração de Marcio no processo, deixando aberta a possibilidade de reunião para esclarecimento de dúvidas.

Esse desenho de responsabilidades é importante para entender o case:

| Papel | Responsabilidade evidenciada |
|---|---|
| Comunicação Corporativa | Elaborar o esboço do material e definir o conteúdo institucional a ser publicado |
| Coordenação de TI | Encaminhar a demanda, pedir o apoio de Marcio e atuar como ponte técnica/organizacional |
| Marcio Teles da Silva | Apoiar a evolução do site, traduzindo o esboço de conteúdo em estrutura navegável e apresentação visual |
| Visitantes do site | Acessar, em um único lugar organizado, as políticas, diretrizes de conduta e a identidade institucional da SmartLuz |

Portanto, o público final não é apenas “quem visita a página inicial”. A nova estrutura atende, ao mesmo tempo:

- **público externo**, que precisa conhecer a empresa, sua missão, visão e valores e suas políticas públicas;
- **colaboradores e parceiros**, que precisam localizar regras de conduta, ética, segurança e padrões comportamentais;
- **áreas internas de governança**, que precisam de um canal institucional estável para publicar e manter esses documentos;
- **TI e Comunicação**, que precisam manter o conteúdo atualizado sem transformar cada atualização em um projeto novo.

Não há, nas fontes consultadas, informação suficiente para afirmar a data do trabalho, o período de publicação, a plataforma do site ou o volume de acessos. Esses dados foram deliberadamente omitidos.

---

## 2. Para que serve

A evolução do site serve para transformar conteúdos de governança — que normalmente vivem em documentos internos, apresentações e arquivos dispersos — em uma **presença institucional pública, organizada e fácil de encontrar**.

Na prática, a aba Institucional cumpre quatro funções:

### 2.1 Dar visibilidade à governança

Políticas de segurança da informação, privacidade, TI, meio ambiente, custos e investimentos, além do código de ética e conduta, deixam de ser apenas documentos internos e passam a compor a imagem pública da empresa. Isso comunica, para clientes, parceiros e sociedade, que a SmartLuz possui diretrizes formais e compromisso com conduta responsável.

### 2.2 Organizar o conteúdo por tema

Em vez de uma página única e longa, o conteúdo foi dividido em subabas temáticas. Quem procura “missão, visão e valores” não precisa atravessar textos de penalidades; quem procura a política de TI encontra o tema nomeado diretamente na navegação.

### 2.3 Retirar o que não faz mais parte da estrutura

O esboço pede expressamente a **remoção da aba de Ouvidoria**. Evoluir um site institucional também é saber retirar: manter uma aba descontinuada gera expectativa de canal ativo, confusão para o visitante e risco de mensagens sem tratamento. A remoção faz parte da governança da informação.

### 2.4 Valorizar a identidade visual e territorial

A tela inicial passa a exibir uma **sequência simultânea de três fotos do Rio de Janeiro iluminado à noite**: uma avenida vista do alto, a orla de Copacabana e os Arcos da Lapa com iluminação colorida. Para uma empresa ligada à iluminação, a imagem da cidade iluminada não é enfeite: é a tradução visual do serviço e do território atendido.

---

## 3. O problema

O problema pode ser descrito em três frentes, todas derivadas diretamente do esboço encaminhado:

### 3.1 Conteúdo institucional sem lugar próprio

As políticas e diretrizes existiam como material elaborado pela Comunicação Corporativa, mas o site não possuía uma aba **Institucional** estruturada para recebê-las. Sem um lugar próprio, esse conteúdo tende a ficar escondido, disperso ou dependente de envio manual de arquivos.

### 3.2 Estrutura de navegação desatualizada

A existência de uma aba de **Ouvidoria** que deveria ser removida indica que a navegação do site já não refletia a estrutura desejada pela empresa. Manter canais e abas que não correspondem mais à realidade institucional prejudica a credibilidade e a experiência do visitante.

### 3.3 Tela inicial sem a identidade visual desejada

O esboço pede a troca das fotos da tela inicial por uma sequência simultânea de três imagens específicas do Rio iluminado. Ou seja, a apresentação visual inicial não comunicava, da forma pretendida, a relação da empresa com a cidade e com a iluminação pública/urbana.

Em resumo: **não era um problema de “fazer um site novo do zero”, e sim de evoluir o site existente** — nova arquitetura de conteúdo, remoção do que saiu de uso e nova apresentação visual da página inicial. Essa distinção é central para apresentar o case com honestidade.

---

## 4. Atuação de Marcio: apoio entre TI e Comunicação

A atuação de Marcio neste case é a de **apoio técnico à evolução do site**, trabalhando na interface entre duas áreas que nem sempre falam a mesma língua:

- a **Comunicação Corporativa**, dona do conteúdo, do tom e da imagem institucional;
- a **Coordenação de TI**, responsável por encaminhar a demanda e garantir a viabilidade técnica.

### 4.1 O que a evidência comprova

1. Marcio recebeu o esboço elaborado pela Comunicação Corporativa, encaminhado pelo Coordenador de TI, com pedido explícito de apoio e colaboração.
2. O esboço define a criação da aba Institucional e a remoção da aba de Ouvidoria.
3. O esboço lista as nove subabas que deveriam compor a área Institucional.
4. O esboço pede a sequência simultânea de três fotos na tela inicial.
5. As três fotos do Rio iluminado foram incorporadas ao portfólio de Marcio como prova visual do case, nos arquivos `assets/cases/smartluz-rio-1.jpg`, `assets/cases/smartluz-rio-2.jpg` e `assets/cases/smartluz-rio-3.jpg`.
6. O case foi publicado no portfólio profissional de Marcio como “SmartLuz — evolução do site institucional e governança digital”, descrito como apoio à estruturação do site.

### 4.2 Competências mobilizadas

Mesmo sendo um trabalho de apoio, ele mobiliza competências típicas de um analista de sistemas sênior que atua entre negócio e tecnologia:

- **leitura de demanda**: entender o esboço da Comunicação e transformá-lo em estrutura de navegação;
- **arquitetura da informação**: agrupar políticas, ética, conduta e identidade em subabas nomeadas com clareza;
- **governança de conteúdo**: reconhecer que remover uma aba (Ouvidoria) é tão importante quanto criar outra (Institucional);
- **sensibilidade visual**: aplicar a sequência de fotos de forma simultânea na tela inicial, valorizando a identidade da empresa sem poluir a página;
- **trabalho colaborativo**: atuar sob demanda da Coordenação de TI e a partir do material da Comunicação, sem tomar para si a autoria do conteúdo institucional.

### 4.3 O que não deve ser afirmado

Para manter a credibilidade do case, **não** se deve afirmar que Marcio:

- construiu o site inteiro da SmartLuz;
- definiu sozinho as políticas, o código de ética ou os textos institucionais;
- utilizou uma tecnologia ou plataforma específica, pois isso não consta das fontes;
- alcançou determinado número de acessos, conversões ou redução de chamados, pois não há métricas comprovadas;
- executou o trabalho em uma data específica, pois a data não está evidenciada nas fontes consultadas.

---

## 5. Arquitetura da informação

A arquitetura resultante do esboço é simples, direta e orientada por temas. Ela pode ser representada assim:

```text
Site SmartLuz
├── Tela inicial
│   └── Sequência simultânea de 3 fotos do Rio iluminado
│       ├── Foto 1 — avenida do Rio de Janeiro iluminada à noite (vista aérea)
│       ├── Foto 2 — orla de Copacabana iluminada à noite (vista aérea)
│       └── Foto 3 — Arcos da Lapa com iluminação colorida à noite
├── Institucional  (nova aba)
│   ├── Segurança da Informação e Privacidade
│   ├── Política de TI e Segurança da Informação
│   ├── Política de Segurança e Meio Ambiente
│   ├── Política de Custos e Investimentos
│   ├── Gestão do Código de Ética e Conduta
│   ├── Penalidades
│   ├── Padrões Comportamentais
│   ├── Conduta no Ambiente de Trabalho
│   └── Missão, visão e valores
└── Ouvidoria  (aba removida)
```

### 5.1 Lógica de agrupamento

As nove subabas podem ser lidas em quatro blocos de governança:

| Bloco | Subabas | Pergunta que responde |
|---|---|---|
| Segurança e tecnologia | Segurança da Informação e Privacidade; Política de TI e Segurança da Informação | Como a empresa protege informações, sistemas e dados pessoais? |
| Segurança, ambiente e recursos | Política de Segurança e Meio Ambiente; Política de Custos e Investimentos | Como a empresa cuida das pessoas, do ambiente e dos recursos? |
| Ética e conduta | Gestão do Código de Ética e Conduta; Penalidades; Padrões Comportamentais; Conduta no Ambiente de Trabalho | Como as pessoas devem se comportar — e o que acontece quando não se comportam? |
| Identidade | Missão, visão e valores | Quem é a empresa, aonde quer chegar e no que acredita? |

Essa leitura mostra que a aba Institucional não é uma “página de textos”, mas um **mapa de governança**: cada subaba nomeia um compromisso da empresa e permite que o visitante chegue direto ao tema que procura.

### 5.2 Princípios de navegação

- **Nome direto:** o título da subaba é o próprio nome da política ou do tema, sem siglas ou jargão desnecessário.
- **Um tema por subaba:** facilita leitura, compartilhamento de link e atualização isolada de cada documento.
- **Estrutura enxuta:** nove subabas cobrem o conteúdo sem transformar o menu em um labirinto.
- **Retirada consciente:** a remoção da Ouvidoria evita canal fantasma e mantém a navegação fiel à estrutura real da empresa.

---

## 6. Funcionalidades e conteúdo

Como se trata da evolução de um site institucional, as “funcionalidades” são predominantemente de **conteúdo, navegação e apresentação**. Não há evidência de formulários, área logada, comércio eletrônico ou integrações neste case, e nada disso deve ser inventado.

### 6.1 Nova aba Institucional

Área dedicada a reunir, sob um único guarda-chuva, todas as políticas e diretrizes institucionais listadas no esboço. É o ponto de entrada para quem quer conhecer como a empresa se governa.

### 6.2 Nove subabas temáticas

1. **Segurança da Informação e Privacidade** — diretrizes de proteção da informação e tratamento de dados pessoais.
2. **Política de TI e Segurança da Informação** — regras de uso de tecnologia e de segurança aplicadas aos sistemas e usuários.
3. **Política de Segurança e Meio Ambiente** — compromissos com segurança do trabalho e responsabilidade ambiental.
4. **Política de Custos e Investimentos** — diretrizes de gestão responsável de recursos e decisões de investimento.
5. **Gestão do Código de Ética e Conduta** — como o código é administrado, divulgado e acompanhado.
6. **Penalidades** — consequências previstas para descumprimento das regras.
7. **Padrões Comportamentais** — comportamentos esperados das pessoas ligadas à empresa.
8. **Conduta no Ambiente de Trabalho** — regras de convivência e comportamento no dia a dia profissional.
9. **Missão, visão e valores** — identidade institucional: propósito, futuro desejado e princípios.

> Observação: as descrições acima resumem o **tema** de cada subaba a partir do seu título. O texto integral de cada política é conteúdo da SmartLuz, elaborado por suas áreas responsáveis, e não é reproduzido neste documento.

### 6.3 Remoção da aba de Ouvidoria

Retirada da aba da navegação do site, conforme pedido expresso no esboço. A remoção deve ser acompanhada de conferência de links internos que apontem para a antiga aba, para não deixar páginas órfãs ou links quebrados — cuidado operacional típico de quem mantém um site institucional.

### 6.4 Sequência simultânea de fotos na tela inicial

Troca das fotos da tela inicial por uma sequência simultânea de três imagens do Rio de Janeiro iluminado à noite:

| Arquivo no portfólio | Imagem | Papel na tela inicial |
|---|---|---|
| `assets/cases/smartluz-rio-1.jpg` | Rio de Janeiro iluminado à noite, vista aérea de avenida | Abertura: a cidade e suas vias iluminadas |
| `assets/cases/smartluz-rio-2.jpg` | Orla de Copacabana iluminada à noite, vista aérea | Cartão-postal: a orla como símbolo do Rio |
| `assets/cases/smartluz-rio-3.jpg` | Arcos da Lapa com iluminação colorida à noite | Patrimônio: iluminação como valorização cultural |

A palavra-chave do esboço é **simultânea**: as três fotos compõem juntas a apresentação inicial, em sequência, reforçando a identidade visual ligada à iluminação da cidade.

---

## 7. Fluxos de aprovação e publicação

### 7.1 Fluxo evidenciado pelas fontes

O fluxo que pode ser afirmado com base nas fontes é o seguinte:

```text
Comunicação Corporativa elabora o esboço do material
        ↓
Coordenação de TI encaminha o esboço a Marcio e pede seu apoio
        ↓
Marcio apoia a evolução do site (aba Institucional, subabas,
remoção da Ouvidoria e sequência de fotos)
        ↓
Dúvidas podem ser esclarecidas em reunião, conforme oferecido
na mensagem de encaminhamento
```

Esse fluxo mostra uma governança saudável: quem é dono do conteúdo (Comunicação) define o que publicar; quem coordena a tecnologia (TI) encaminha e acompanha; quem executa o apoio técnico (Marcio) estrutura e apresenta.

### 7.2 Fluxo recomendado para manutenção contínua

Para que a aba Institucional continue confiável depois da publicação inicial, recomenda-se — como boa prática, não como fato histórico deste case — o seguinte ciclo de manutenção:

1. **Solicitação:** a área dona da política pede inclusão ou alteração de conteúdo.
2. **Revisão de conteúdo:** Comunicação Corporativa revisa texto, tom e adequação institucional.
3. **Validação técnica:** TI confere navegação, links, imagens e impacto em outras páginas.
4. **Publicação:** conteúdo entra no ar na subaba correspondente.
5. **Conferência pós-publicação:** abertura da página publicada em computador e celular, teste de links e leitura final.
6. **Registro:** anotação do que mudou e quando, para rastreabilidade das versões das políticas.

Esse ciclo protege a empresa de dois riscos comuns: publicar política desatualizada e alterar o site sem que a área dona do conteúdo saiba.

---

## 8. Indicadores de sucesso qualitativos

Não há métricas numéricas comprovadas neste case, e nenhuma deve ser inventada. O sucesso de uma evolução institucional como esta se observa, primeiro, de forma **qualitativa**:

| Indicador qualitativo | Como observar |
|---|---|
| Encontrabilidade | Visitante localiza missão/visão/valores e cada política em poucos cliques, pelo nome direto da subaba |
| Clareza institucional | Políticas antes dispersas passam a estar reunidas sob a aba Institucional |
| Navegação fiel à realidade | Aba de Ouvidoria removida; nenhum canal descontinuado continua sendo oferecido ao público |
| Identidade visual | Tela inicial apresenta, simultaneamente, as três fotos do Rio iluminado previstas no esboço |
| Autonomia de manutenção | Comunicação e TI conseguem pedir e validar atualizações por subaba, sem refazer o site |
| Confiança | Parceiros, clientes e colaboradores encontram as diretrizes oficiais no canal oficial da empresa |
| Consistência | Títulos das subabas correspondem exatamente aos temas definidos no esboço aprovado |

Se, no futuro, a empresa quiser quantificar, os indicadores naturais seriam visitas à aba Institucional, subabas mais acessadas e origem do tráfego — sempre medidos pela própria empresa, com ferramenta de analytics do site. Este documento **não** apresenta esses números porque eles não foram fornecidos.

---

## 9. Uso de IA e dados

É importante ser preciso: **não há evidência de uso de inteligência artificial na execução deste case**. O trabalho evidenciado é de arquitetura da informação, estruturação de conteúdo institucional e apresentação visual, a partir de esboço humano elaborado pela Comunicação Corporativa.

Onde dados e IA se relacionam com o tema, de forma honesta:

- **Dados como conteúdo:** as políticas publicadas tratam, entre outros temas, de segurança da informação e privacidade — ou seja, o site passa a comunicar publicamente como a empresa lida com dados.
- **Governança de dados:** a presença das subabas de Segurança da Informação e Privacidade e de Política de TI e Segurança da Informação sinaliza maturidade de governança, tema que Marcio estuda formalmente em Ciência de Dados e Analytics, incluindo governança de dados.
- **Evolução possível (não realizada neste case):** em uma etapa futura, analytics de acesso poderia mostrar quais políticas são mais procuradas, e recursos de busca assistida poderiam ajudar visitantes a encontrar a diretriz certa. Isso é possibilidade de evolução, não fato deste trabalho.

Essa separação entre “o que foi feito” e “o que poderia ser feito” é parte da credibilidade profissional de Marcio: IA é ferramenta de trabalho dele em outros projetos, mas não é atribuída a um case em que não foi utilizada.

---

## 10. Segurança, privacidade e governança

Este case é, em si, um exercício de governança digital. Os cuidados relevantes são:

### 10.1 Publicar só o que é público

Políticas institucionais publicadas no site devem ser as versões aprovadas para divulgação externa. Documentos internos, dados de colaboradores, informações de clientes e detalhes operacionais sensíveis não pertencem à aba Institucional pública.

### 10.2 Privacidade e proteção de dados

Ao publicar a subaba de Segurança da Informação e Privacidade, a empresa assume publicamente um compromisso. A página deve estar alinhada às práticas reais da empresa e à legislação de proteção de dados aplicável, sem prometer o que não é cumprido.

### 10.3 Canal removido não pode continuar coletando dados

A remoção da aba de Ouvidoria exige cuidado adicional: se existia formulário ou endereço de contato associado, ele não deve continuar recebendo mensagens sem tratamento. Retirar a aba da navegação e conferir os destinos antigos é uma medida de privacidade e de respeito ao cidadão que procura a empresa.

### 10.4 Integridade dos links e das imagens

Links quebrados para políticas, fotos que não carregam ou subabas vazias transmitem o oposto do que a aba Institucional pretende comunicar. A conferência pós-publicação faz parte da entrega.

### 10.5 Sigilo e exposição de terceiros

Este documento não reproduz dados pessoais de terceiros, senhas, documentos de identificação ou telefones pessoais. As pessoas envolvidas são citadas apenas por seus papéis (Comunicação Corporativa e Coordenação de TI), e o conteúdo integral das políticas da SmartLuz não é republicado aqui.

---

## 11. Resultados observáveis

Os resultados que podem ser afirmados, sem exagero, são:

1. **Estrutura institucional definida:** a aba Institucional e suas nove subabas foram especificadas no esboço e incorporadas à evolução do site.
2. **Navegação saneada:** a remoção da aba de Ouvidoria foi prevista e tratada como parte da evolução, evitando canal descontinuado.
3. **Identidade visual renovada na tela inicial:** sequência simultânea de três fotos do Rio iluminado — avenida, Copacabana e Arcos da Lapa — conforme o esboço.
4. **Prova visual preservada:** as três imagens constam do portfólio de Marcio em `assets/cases/smartluz-rio-1.jpg`, `smartluz-rio-2.jpg` e `smartluz-rio-3.jpg`, com descrições acessíveis de cada foto.
5. **Case publicado no portfólio:** o trabalho consta do portfólio profissional de Marcio como case de site institucional e governança digital, descrito com a palavra correta: **apoio** à estruturação do site.
6. **Colaboração entre áreas registrada:** a mensagem de encaminhamento registra o agradecimento pelo apoio e a colaboração de Marcio, com abertura para reunião de esclarecimento — evidência de relação de confiança entre TI, Comunicação e o profissional de apoio.

Não são afirmados resultados de audiência, vendas, redução de chamados ou satisfação de usuários, por ausência de medição comprovada nas fontes.

---

## 12. Pendências e limites da evidência

Para manter o documento honesto, ficam registradas as lacunas:

| Item | Situação |
|---|---|
| Data/período do trabalho | Não consta das fontes consultadas — não afirmar |
| Plataforma/tecnologia do site | Não consta das fontes — não afirmar stack específica |
| Texto integral das políticas | Conteúdo da SmartLuz; não reproduzido neste documento |
| Métricas de acesso ou impacto | Não fornecidas — apenas indicadores qualitativos são apresentados |
| Confirmação visual atual do site no ar | Não verificada neste documento; a prova disponível é o esboço, a mensagem de encaminhamento e as fotos no portfólio |
| Autoria do site como um todo | Não atribuída a Marcio; atuação documentada é de apoio à evolução |

Pendências naturais de evolução, caso a empresa deseje: conferir periodicamente se as políticas publicadas continuam sendo as versões vigentes; manter as fotos da tela inicial atualizadas; e avaliar, com dados próprios de acesso, quais subabas merecem destaque maior.

---

## 13. Como apresentar este case

### 13.1 Em uma frase

> Apoiei a SmartLuz na evolução do site institucional: nova aba Institucional com nove subabas de políticas, ética, conduta e identidade, remoção da aba de Ouvidoria e sequência simultânea de três fotos do Rio iluminado na tela inicial — a partir de esboço da Comunicação Corporativa encaminhado pela Coordenação de TI.

### 13.2 Em uma conversa de entrevista

1. **Contexto:** “A Comunicação Corporativa elaborou o esboço do conteúdo institucional e a Coordenação de TI me pediu apoio para evoluir o site.”
2. **Problema:** “O site não tinha uma área Institucional estruturada, mantinha uma aba de Ouvidoria que deveria sair e a tela inicial não apresentava a identidade visual desejada.”
3. **Atuação:** “Estruturei a navegação: aba Institucional com nove subabas temáticas — segurança da informação e privacidade, política de TI, segurança e meio ambiente, custos e investimentos, ética e conduta, penalidades, padrões comportamentais, conduta no trabalho e missão, visão e valores — e apliquei a sequência simultânea das três fotos do Rio iluminado.”
4. **Resultado:** “O conteúdo de governança ganhou lugar próprio e encontrável, a navegação ficou fiel à estrutura da empresa e a tela inicial passou a comunicar a relação da SmartLuz com a cidade iluminada.”
5. **Honestidade:** “Foi um trabalho de apoio, não a construção do site inteiro — e é exatamente esse tipo de atuação, entre negócio, comunicação e tecnologia, que eu faço bem.”

### 13.3 O que destacar para cada público

- **Para gestores:** governança visível, risco reduzido de canal descontinuado e conteúdo institucional organizado.
- **Para áreas de comunicação:** respeito ao esboço e ao conteúdo definidos pela área dona, com tradução fiel para a navegação.
- **Para áreas de TI:** arquitetura da informação enxuta, manutenção por subaba e conferência de links e imagens.
- **Para recrutadores:** capacidade de atuar entre áreas, sem inflar o próprio papel — qualidade rara e verificável neste case.

---

## 14. Fontes e rastreabilidade

Este documento foi construído somente a partir das fontes abaixo. Nenhuma data, tecnologia, métrica ou resultado além do que elas sustentam foi acrescentado.

| Fonte | O que comprova |
|---|---|
| Mensagem de encaminhamento da Coordenação de TI (`site_smartluz.txt`) | Esboço elaborado pela Comunicação Corporativa; pedido de apoio e colaboração a Marcio; possibilidade de reunião para dúvidas |
| Apresentação/esboço do site (`Site_Smart_0_22ho.pptx`) | Criação da aba Institucional; remoção da aba de Ouvidoria; lista das nove subabas; sequência simultânea das fotos 1, 2 e 3 na tela inicial |
| Portfólio profissional de Marcio (`index.html` e `README.md` locais) | Case publicado como “SmartLuz — evolução do site institucional e governança digital”, descrito como apoio à estruturação do site |
| Fotos do case no portfólio | `assets/cases/smartluz-rio-1.jpg` (avenida iluminada), `assets/cases/smartluz-rio-2.jpg` (orla de Copacabana), `assets/cases/smartluz-rio-3.jpg` (Arcos da Lapa) |
| Memória profissional registrada (`~/MEMORY.md`) | SmartLuz registrado como trabalho de evolução do site institucional/governança digital, com fotos do Rio iluminado enviadas por Marcio |

---

*Documento independente do case SmartLuz, preparado para o portfólio de Marcio Teles da Silva. Não contém senhas, documentos de identificação, telefones pessoais ou dados pessoais de terceiros. As políticas e textos institucionais citados pertencem à SmartLuz; aqui são descritos apenas por seus títulos e temas, para fins de apresentação do trabalho realizado.*
