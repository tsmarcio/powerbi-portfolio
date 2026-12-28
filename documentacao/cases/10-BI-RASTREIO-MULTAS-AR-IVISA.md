# BI de Rastreio Postal de Multas e Autos de Infração — AR Digital

## IVISA-Rio · Ecossistema SISVISA · Power BI operacional

**Autor do case:** Marcio Teles da Silva  
**Atuação:** Analista de Sistemas e Desenvolvedor Full Stack no ecossistema SISVISA/IVISA  
**Período de atuação no IVISA-Rio:** dezembro de 2023 a dezembro de 2024  
**Contexto institucional:** Rio Saúde / IVISA-Rio — Vigilância Sanitária do município do Rio de Janeiro  
**Tipo de entrega:** tela operacional de consulta em Power BI, linha a linha  
**Contato profissional:** marcio@mtsinforj.com.br

> **Nota de sigilo — leia antes de compartilhar**
>
> Este documento descreve o case em nível conceitual e operacional. Ele **não contém o link do Power BI, prints da tabela, nomes de destinatários, documentos, inscrições, endereços, números reais de autos ou qualquer outro dado identificável de terceiros**.
>
> A restrição é deliberada: diferente de um painel executivo agregado, este BI expõe registros individuais de notificação, entrega postal, vencimento e receita. Publicar a URL, uma captura de tela ou uma exportação da tabela poderia expor pessoas e estabelecimentos autuados. Por isso, a prova pública do case é a descrição do fluxo, das buscas, dos status e das colunas conceituais — nunca a base linha a linha.
>
> Em conversa profissional, o funcionamento pode ser explicado com exemplos fictícios ou com material previamente anonimizado e autorizado. Sem essa autorização, não se deve abrir, projetar, fotografar ou encaminhar a tela real.

---

## Sumário

1. [Onde foi feito e para quem](#1-onde-foi-feito-e-para-quem)
2. [Para que serve](#2-para-que-serve)
3. [O problema](#3-o-problema)
4. [Minha atuação](#4-minha-atuação)
5. [Arquitetura e stack — apenas o que está sustentado](#5-arquitetura-e-stack--apenas-o-que-está-sustentado)
6. [Funcionalidades](#6-funcionalidades)
7. [Fluxo: auto → AR digital → status Correios → gestão](#7-fluxo-auto--ar-digital--status-correios--gestão)
8. [Colunas conceituais da consulta](#8-colunas-conceituais-da-consulta)
9. [Status postais e leitura operacional](#9-status-postais-e-leitura-operacional)
10. [Indicadores possíveis — sem inventar números](#10-indicadores-possíveis--sem-inventar-números)
11. [Uso de dados e IA](#11-uso-de-dados-e-ia)
12. [Segurança, privacidade e governança](#12-segurança-privacidade-e-governança)
13. [Resultados qualitativos](#13-resultados-qualitativos)
14. [Pendências e limites desta documentação](#14-pendências-e-limites-desta-documentação)
15. [Como apresentar este case](#15-como-apresentar-este-case)
16. [Fontes utilizadas](#16-fontes-utilizadas)

---

## 1. Onde foi feito e para quem

Este case pertence ao período em que atuei no **IVISA-Rio**, por meio da **Rio Saúde**, no ecossistema do **SISVISA** — o sistema que apoia os processos da Vigilância Sanitária do Rio de Janeiro. Minha atuação nesse ambiente ocorreu de **dezembro de 2023 a dezembro de 2024**, como Analista de Sistemas e Desenvolvedor Full Stack.

O BI de Rastreio Postal atende, conceitualmente, às equipes que precisam responder perguntas operacionais sobre notificações de **multas e autos de infração**, como:

- A notificação foi efetivamente enviada?
- O aviso de recebimento — **AR digital** — retornou com qual status?
- A correspondência foi entregue, recusada pela ausência do destinatário, devolvida porque o destinatário mudou-se ou porque é desconhecido no endereço?
- Existe código de rastreio ou o registro está **sem rastreio**?
- Qual é a data de vencimento associada ao auto ou à multa?
- Qual é o valor da receita correspondente?
- Onde está determinado auto quando a busca começa por inscrição, documento, ano ou destinatário?

Portanto, o público principal não é uma diretoria em busca de um gráfico executivo. É a **operação**: quem atende, confere, cobra, corrige cadastro, reenvia correspondência, acompanha prazo ou precisa comprovar em que ponto está uma notificação específica.

Essa diferença define o desenho da tela. Ela é uma **consulta operacional linha a linha**, e não um painel de abertura com KPIs e gráficos agregados.

## 2. Para que serve

O BI serve para consultar o **envio e a entrega postal das notificações de multas e autos de infração**, reunindo em uma mesma leitura:

1. a identificação do auto e do estabelecimento ou destinatário;
2. o AR digital e o código ou referência de rastreio, quando existente;
3. o status retornado no processo postal dos Correios;
4. as datas relevantes, especialmente entrega e vencimento;
5. o valor da receita associada ao registro.

Na prática, ele transforma uma pergunta espalhada entre sistema, correspondência, retorno postal e controle financeiro em uma consulta única: **“o que aconteceu com a notificação deste auto?”**

As buscas previstas permitem chegar ao registro por diferentes portas de entrada:

- **número do auto**;
- **inscrição estadual**;
- **inscrição municipal**;
- **documento** do destinatário ou estabelecimento;
- **ano**;
- **destinatário**.

Isso é importante porque, no atendimento real, nem sempre quem pergunta tem o número do auto em mãos. Às vezes a informação disponível é o nome do estabelecimento; em outras, uma inscrição, um documento ou apenas o ano do fato. A consulta precisa aceitar o dado que a operação possui e conduzir ao registro correto.

## 3. O problema

Emitir um auto de infração ou uma multa não encerra o processo. Depois da emissão, a administração precisa notificar o interessado e acompanhar se essa notificação chegou ao destino. Quando a entrega falha, surgem consequências operacionais e administrativas: prazo pode correr sem ciência efetiva, cobrança pode ser questionada, endereço pode estar desatualizado, nova tentativa pode ser necessária e a equipe precisa saber se o problema está no cadastro, no envio, na entrega ou na ausência de retorno postal.

Sem uma consulta consolidada, esse acompanhamento tende a ficar fragmentado:

- o auto está em um sistema;
- o envio postal e o AR estão em outro controle;
- o status dos Correios precisa ser consultado separadamente;
- vencimento e receita podem estar em outra visão;
- o atendimento depende de cruzar informações manualmente;
- registros devolvidos ou sem rastreio podem ficar invisíveis até virarem reclamação, atraso ou retrabalho.

O problema, portanto, não é apenas “saber onde está uma carta”. É **dar rastreabilidade administrativa à notificação**: ligar auto, destinatário, AR, rastreio, status, vencimento e receita em uma linha consultável, para que a equipe decida o próximo passo com base no estado real de cada caso.

Há ainda um segundo problema, de governança: quanto mais útil a tela é para a operação, mais sensível ela se torna para divulgação. A mesma linha que ajuda o atendente contém dados identificáveis. O case precisa ser apresentado sem transformar a prova do trabalho em exposição de terceiros — ponto tratado nas seções de segurança e apresentação deste documento.

## 4. Minha atuação

Minha atuação deve ser descrita com precisão: trabalhei no **ecossistema SISVISA/IVISA que gera, sustenta e dá sentido a esses dados**, com análise de regras, correções, evolução e suporte à operação. Este documento não atribui a mim, isoladamente, a autoria de todas as telas ou de todos os componentes do ambiente; ele registra a atuação sustentada pelas fontes do portfólio e pelo período profissional no IVISA-Rio.

No ecossistema SISVISA, minhas atividades incluíram:

- desenvolver, corrigir e evoluir funcionalidades do SISVISA;
- analisar regras de negócio da Vigilância Sanitária e seus reflexos nos dados;
- investigar erros e inconsistências com consultas e análise em banco de dados;
- apoiar a operação na leitura de registros, status e pendências;
- levantar requisitos e acompanhar backlog e incidentes com as áreas envolvidas;
- construir e apoiar relatórios e dashboards em Power BI para transformar registros operacionais em informação de gestão;
- organizar a análise de problemas pendentes para priorizar correções.

Aplicado a este case, esse trabalho significa compreender a cadeia completa: como o auto nasce no fluxo sanitário, quais identificadores o acompanham, como a notificação postal se relaciona ao registro, o que cada status de retorno significa para a operação e como vencimento e receita devem ser lidos sem confundir **entrega da notificação** com **pagamento** ou com o desfecho administrativo do auto.

Essa é a diferença entre apenas montar uma tabela e sustentar o sistema por trás dela: quem conhece a regra consegue perceber quando um status está ausente, quando um vínculo entre auto e AR está quebrado, quando um cadastro gera devolução repetida e quando a tela está mostrando um dado tecnicamente presente, mas operacionalmente enganoso.

## 5. Arquitetura e stack — apenas o que está sustentado

Para não transformar documentação em chute técnico, esta seção separa o que as fontes sustentam do que não deve ser afirmado sem evidência adicional.

### 5.1 O que está sustentado

| Camada | Tecnologia / elemento | Base da afirmação |
|---|---|---|
| Consulta operacional | **Power BI** | O case é apresentado no portfólio como BI de Rastreio Postal de Multas e Autos de Infração — AR Digital. |
| Sistema de origem / ecossistema | **SISVISA / IVISA-Rio** | Atuação registrada no sistema da Vigilância Sanitária do Rio, no período de dez/2023 a dez/2024. |
| Desenvolvimento do ecossistema | **C#, ASP.NET Core, .NET 6/7 e APIs REST** | Stack registrada no case SISVISA do portfólio local. |
| Dados do ecossistema | **SQL Server** | Banco utilizado para análise de erros, validação de regras e apoio aos indicadores no ambiente SISVISA. |
| Processo externo refletido na consulta | **Envio postal com AR digital e status dos Correios** | Finalidade e fluxo descritos no portfólio: auto emitido → AR digital → status Correios → gestão. |
| Natureza da tela | **Tabela operacional linha a linha** | O portfólio registra expressamente que não há gráficos agregados na abertura. |

### 5.2 Leitura arquitetural conceitual

Sem expor nomes de tabelas, servidores, consultas, credenciais ou integrações internas, o fluxo de informação pode ser representado assim:

```text
Fluxo sanitário / SISVISA
        │
        ▼
Auto de infração ou multa emitido
        │
        ▼
Notificação postal com AR digital e referência de rastreio
        │
        ▼
Retorno do processo postal (status dos Correios)
        │
        ▼
Consolidação para consulta operacional em Power BI
        │
        ▼
Busca, conferência de status, vencimento, receita e decisão operacional
```

Essa é uma **arquitetura conceitual**, não um diagrama de implantação. Ela mostra a dependência lógica entre emissão, notificação, retorno postal e consulta.

### 5.3 O que este documento não afirma

As fontes consultadas não sustentam, para este BI específico, afirmações detalhadas sobre:

- frequência de atualização dos dados;
- existência de integração automática em tempo real com os Correios;
- nomes de tabelas, views, procedimentos ou consultas;
- uso de uma medida DAX específica;
- gateway, workspace, capacidade ou modelo de licenciamento do Power BI;
- regras internas de retenção, arquivamento ou expurgo;
- volume de registros, usuários ou consultas;
- percentual de entregas, devoluções ou arrecadação atribuível a este BI.

Se esses pontos forem necessários em uma entrevista ou proposta, devem ser confirmados com material autorizado antes de serem apresentados como fato. A força do case não depende de inventar bastidor: ela está na ligação entre regra sanitária, rastreabilidade postal e consulta operacional.

## 6. Funcionalidades

### 6.1 Consulta linha a linha

A funcionalidade central é a tabela operacional. Cada linha representa um registro consultável de notificação associada a multa ou auto de infração, permitindo inspecionar o caso individual em vez de apenas enxergar um total.

Isso atende ao trabalho de conferência: localizar um auto, verificar o status postal, comparar vencimento e receita e decidir se é preciso corrigir cadastro, aguardar retorno, reenviar, escalar ou apenas responder ao interessado.

### 6.2 Buscas por múltiplas chaves

A consulta pode ser iniciada por:

- **número do auto** — caminho direto quando o identificador administrativo é conhecido;
- **inscrição estadual** — útil quando a referência disponível é o cadastro estadual do estabelecimento;
- **inscrição municipal** — caminho equivalente pelo cadastro municipal, incluindo a leitura da IM associada;
- **documento** — busca pelo documento vinculado ao destinatário ou estabelecimento, sem que este documento reproduza qualquer número real;
- **ano** — recorte temporal para separar registros de exercícios diferentes;
- **destinatário** — busca pelo nome informado no atendimento ou na conferência interna.

A combinação de chaves reduz dependência de um único identificador e aproxima a tela da forma como a demanda chega à operação.

### 6.3 Acompanhamento do AR digital e do rastreio

A tela permite verificar a existência do **AR digital** e da referência de **rastreio** associada ao envio. Quando não há rastreio, o registro deve ser lido como **sem rastreio** — uma condição operacional própria, e não como sinônimo de “não entregue”.

Essa distinção evita conclusões erradas: ausência de código ou de retorno pode indicar etapa ainda não consolidada, envio sem referência rastreável ou falha de vínculo entre notificação e retorno. O tratamento correto depende da regra do processo e da conferência do caso.

### 6.4 Leitura do status dos Correios

O status postal é o sinal que orienta a próxima ação. Os estados contemplados neste case são:

- **entregue**;
- **ausente**;
- **mudou-se**;
- **desconhecido**;
- **não procurado**;
- **sem rastreio**.

A seção 9 detalha a interpretação operacional de cada um.

### 6.5 Vencimento e receita na mesma consulta

Além do destino postal, a linha apresenta **vencimento** e **valor da receita**. Isso permite relacionar a notificação ao compromisso financeiro e ao prazo, sem obrigar a operação a trocar de tela para responder se determinado auto está vencido, a vencer ou qual valor está associado.

É essencial manter a leitura correta: status de entrega informa o destino da correspondência; vencimento informa prazo; receita informa valor. São dimensões diferentes do mesmo registro e não devem ser confundidas entre si.

### 6.6 Ausência intencional de KPIs na abertura

Este BI **não abre com KPIs nem gráficos agregados**. A abertura é a própria consulta operacional.

Isso não é uma limitação a esconder; é uma característica do produto. Quem entra nessa tela normalmente já tem um caso para resolver. Obrigar essa pessoa a passar por cartões e gráficos antes de buscar o auto acrescentaria atrito. A prova visual pública, portanto, é o **fluxo do processo**, e não uma captura da tabela de destinatários.

## 7. Fluxo: auto → AR digital → status Correios → gestão

### Etapa 1 — Auto emitido

O processo começa no fluxo sanitário, com a emissão do auto de infração ou da multa. Nesse momento nascem os identificadores e vínculos que permitirão acompanhar o caso: auto, estabelecimento ou destinatário, inscrição, documento, ano, vencimento e receita.

**Pergunta operacional:** o registro existe e está corretamente vinculado ao destinatário?

### Etapa 2 — AR digital

A notificação é enviada por via postal rastreável, com **AR digital** — o aviso de recebimento em formato digital associado ao envio. A referência de rastreio passa a ser a ponte entre o registro administrativo e o evento postal.

**Pergunta operacional:** houve envio rastreável e o AR está vinculado ao auto correto?

### Etapa 3 — Status Correios

O retorno do processo postal informa o destino da correspondência: entregue, ausente, mudou-se, desconhecido, não procurado ou ainda sem rastreio.

**Pergunta operacional:** a notificação chegou, falhou por ausência, falhou por endereço/destinatário, aguarda retirada ou ainda não tem retorno rastreável?

### Etapa 4 — Gestão

Com status, vencimento e receita visíveis, a equipe decide o encaminhamento: responder à consulta, aguardar prazo, corrigir cadastro, promover nova tentativa pelos canais previstos, tratar devolução, acompanhar vencimento ou escalar inconsistência de dados.

**Pergunta operacional:** qual é o próximo passo deste caso específico — e ele é postal, cadastral, financeiro ou administrativo?

```text
[1. Auto emitido]
        ↓
[2. AR digital / envio postal rastreável]
        ↓
[3. Status Correios]
        ↓
[4. Gestão: conferência, prazo, receita e próximo passo]
```

## 8. Colunas conceituais da consulta

As colunas abaixo são **conceituais**: descrevem a informação que a consulta organiza, sem reproduzir nomes físicos de campos, registros reais ou valores de terceiros.

| Coluna conceitual | O que representa | Uso operacional |
|---|---|---|
| **IM** | Inscrição municipal associada ao estabelecimento ou registro. | Localizar e conferir o vínculo municipal do caso. |
| **Estabelecimento** | Nome do estabelecimento ou destinatário vinculado à notificação. | Confirmar se a linha encontrada é a do caso procurado. |
| **Auto** | Número ou identificação do auto de infração/multa. | Chave administrativa principal da consulta. |
| **AR digital** | Referência ao aviso de recebimento digital do envio postal. | Comprovar e acompanhar a notificação enviada. |
| **Rastreio** | Código ou referência de rastreamento postal, quando existente. | Ligar o registro administrativo ao evento de entrega. |
| **Status** | Situação postal retornada: entregue, ausente, mudou-se, desconhecido, não procurado ou sem rastreio. | Decidir o próximo passo operacional. |
| **Documento** | Documento vinculado ao destinatário ou estabelecimento. | Busca e conferência de identidade cadastral, com acesso restrito. |
| **Vencimento** | Data de vencimento associada ao auto/multa. | Acompanhar prazo e urgência do caso. |
| **Entrega** | Data ou marco de entrega/devolução registrado no retorno postal, quando aplicável. | Situar o evento postal no tempo. |
| **Receita** | Valor da receita associada ao registro. | Relacionar notificação, prazo e valor envolvido. |

Outros elementos de busca e contexto — como **inscrição estadual**, **ano** e **destinatário** — fazem parte da experiência de consulta e podem aparecer como filtro, campo de busca ou informação complementar da linha, conforme a organização da tela.

### Exemplo fictício de leitura

O exemplo abaixo é **inteiramente fictício** e serve apenas para demonstrar como uma linha seria interpretada. Nenhum dado real foi utilizado.

| IM | Estabelecimento | Auto | AR digital | Rastreio | Status | Documento | Vencimento | Entrega | Receita |
|---|---|---|---|---|---|---|---|---|---|
| IM-000000 | Estabelecimento Exemplo Ltda. | AUTO-0000/AAAA | AR-EXEMPLO | RASTREIO-EXEMPLO | Ausente | Documento omitido | DD/MM/AAAA | Sem entrega registrada | R$ 0,00 (exemplo) |

Leitura do exemplo: o auto foi localizado, existe AR e rastreio, mas a correspondência não foi entregue porque o destinatário estava ausente. A equipe ainda precisa considerar vencimento e receita antes de definir o encaminhamento. O status **ausente** não significa, por si só, que o endereço esteja errado nem que o valor tenha sido pago ou cancelado.

## 9. Status postais e leitura operacional

| Status | Significado operacional | Cuidado de interpretação | Próximo passo típico a avaliar |
|---|---|---|---|
| **Entregue** | A correspondência foi entregue no destino registrado. | Entrega postal não equivale automaticamente a pagamento, concordância ou encerramento do processo administrativo. | Conferir vencimento/receita e seguir o fluxo administrativo aplicável. |
| **Ausente** | A entrega não se completou porque não havia quem recebesse no momento da tentativa, conforme retorno postal. | Não prova endereço errado; pode ser apenas ausência temporária. | Avaliar nova tentativa ou canal previsto, observando prazo. |
| **Mudou-se** | O destinatário não se encontra mais no endereço utilizado. | Indica forte suspeita de cadastro desatualizado, mas a correção deve seguir fonte e procedimento oficiais. | Revisar endereço/cadastro antes de reenviar. |
| **Desconhecido** | O destinatário não foi reconhecido no endereço informado. | Pode envolver erro de nome, endereço, vínculo cadastral ou mudança não registrada. | Conferir identificação e endereço; não repetir envio sem saneamento. |
| **Não procurado** | A correspondência ficou aguardando retirada e não foi procurada dentro do fluxo postal aplicável. | Não é o mesmo que recusa expressa nem que endereço inexistente. | Avaliar comunicação alternativa e efeitos sobre prazo conforme regra vigente. |
| **Sem rastreio** | Não há referência ou retorno de rastreio consolidado para o registro consultado. | Não deve ser lido automaticamente como “não enviado” ou “não entregue”. | Verificar vínculo auto ↔ AR, etapa do envio e eventual falha de consolidação. |

A utilidade do BI está justamente em separar essas situações. Tratar toda não entrega como um único problema levaria a ações erradas: reenviar para endereço do qual o destinatário se mudou, corrigir cadastro de quem apenas estava ausente ou cobrar como se a notificação tivesse sido entregue quando ela nem foi procurada.

## 10. Indicadores possíveis — sem inventar números

A tela descrita é operacional e não apresenta KPIs ou gráficos agregados na abertura. Ainda assim, os campos conceituais permitiriam construir, em uma camada gerencial separada e devidamente autorizada, indicadores como os abaixo.

**Importante:** esta lista é uma proposta de leitura derivada das colunas e status. Ela **não afirma que esses indicadores já existam no BI**, nem apresenta valores, percentuais, metas ou comparações históricas.

### 10.1 Indicadores de entrega postal

- quantidade e proporção de notificações por status: entregue, ausente, mudou-se, desconhecido, não procurado e sem rastreio;
- taxa de entrega concluída sobre envios com retorno postal conhecido;
- taxa de devolução ou não entrega por motivo;
- volume de registros sem rastreio aguardando consolidação;
- tempo entre emissão/envio e entrega, quando as datas necessárias estiverem disponíveis e forem confiáveis.

### 10.2 Indicadores de qualidade cadastral

- concentração de status **mudou-se** e **desconhecido** por período, região ou origem cadastral, se esses recortes existirem na base autorizada;
- reincidência de não entrega para o mesmo estabelecimento ou endereço;
- proporção de registros que exigiram correção cadastral antes de nova tentativa;
- autos com vínculo incompleto entre destinatário, inscrição, documento, AR ou rastreio.

### 10.3 Indicadores de prazo e receita

- valor de receita associado a notificações entregues, não entregues e sem rastreio;
- registros vencidos ou a vencer por status postal;
- receita em risco operacional por falha de notificação, entendida apenas como valor associado a casos ainda não entregues — sem presumir perda, pagamento ou inexigibilidade;
- envelhecimento dos casos sem entrega em relação ao vencimento.

### 10.4 Indicadores de operação

- fila de casos que demandam ação, separada por motivo postal;
- tempo de permanência em cada status;
- reenvios necessários e reenvios concluídos, se o processo registrar tentativas;
- inconsistências entre auto, AR, rastreio e destinatário aguardando saneamento.

Qualquer evolução nessa direção deveria nascer agregada e anonimizada para gestão, preservando a tela linha a linha apenas para usuários autorizados. Indicador bom, neste contexto, não é o que expõe mais dados: é o que mostra onde a notificação falha sem revelar quem foi autuado.

## 11. Uso de dados e IA

### 11.1 Dados como instrumento de operação

O valor deste case está no uso disciplinado de dados estruturados: identificadores administrativos, cadastrais, postais, temporais e financeiros precisam estar vinculados corretamente para que uma linha responda ao caso real.

Três cuidados são centrais:

1. **Identidade do registro:** auto, IM, inscrição, documento e destinatário precisam apontar para o mesmo caso.
2. **Semântica do status:** cada retorno postal tem significado e consequência operacional próprios.
3. **Separação de dimensões:** entrega, vencimento, receita e desfecho administrativo não são sinônimos.

Quando esses cuidados falham, o BI pode até abrir rápido e mostrar uma tabela bonita, mas induzirá a operação ao erro. A atuação no ecossistema SISVISA — regras, correções e suporte — é parte do trabalho de dados, mesmo quando não aparece como gráfico.

### 11.2 IA neste case: limite do que pode ser afirmado

Não há, nas fontes utilizadas, evidência de que este BI utilize inteligência artificial, modelo preditivo, classificação automática ou assistente generativo em produção. Portanto, **este documento não apresenta IA como funcionalidade entregue neste case**.

Meus estudos e implementações em dados e IA fazem parte da minha trajetória mais ampla, mas não devem ser transplantados retroativamente para um painel operacional do IVISA sem prova. Essa separação protege a credibilidade do portfólio.

### 11.3 Possibilidades futuras, claramente hipotéticas

Se um órgão decidisse evoluir uma solução semelhante, usos possíveis de IA — sempre com governança, validação humana e base legal — poderiam incluir:

- classificar motivos textuais de devolução quando o retorno postal trouxer descrições livres;
- sugerir registros prováveis de duplicidade ou vínculo incorreto entre auto, AR e destinatário;
- priorizar fila de saneamento cadastral por recorrência de **mudou-se** e **desconhecido**;
- detectar padrões anômalos de ausência de rastreio por período ou origem;
- resumir, para usuário autorizado, o histórico operacional de um caso sem expor dados além do necessário.

Nenhum desses itens é descrito aqui como existente. São hipóteses de evolução, e qualquer adoção exigiria avaliação de privacidade, qualidade dos dados, explicabilidade e responsabilidade administrativa. Em processo sancionatório e cobrança, automação não pode substituir conferência humana nem presumir ciência do autuado.

## 12. Segurança, privacidade e governança

### 12.1 Por que este case exige restrição

A tabela operacional reúne, linha a linha, elementos que identificam ou podem identificar terceiros: estabelecimento/destinatário, documento, inscrições, auto, AR, rastreio, vencimento e receita. Mesmo que um campo isolado pareça inofensivo, a combinação permite reconstruir a situação administrativa e financeira de uma pessoa ou empresa.

Por isso:

- **não publicar a URL do Power BI**;
- **não publicar print, vídeo ou exportação da tabela real**;
- **não reproduzir nomes, documentos, inscrições, endereços ou números reais de autos**;
- **não usar dados reais em demonstração pública, rede social ou portfólio**;
- **não compartilhar acesso por link aberto** quando a tela contém registros individuais;
- apresentar o case por fluxo, finalidade, status e colunas conceituais.

### 12.2 Princípios de tratamento

Uma solução dessa natureza deve observar, no mínimo:

- **finalidade:** acesso apenas para executar tarefa operacional legítima;
- **necessidade:** mostrar somente os campos indispensáveis a cada perfil;
- **menor privilégio:** separar quem consulta caso individual de quem vê apenas agregados;
- **rastreabilidade de acesso:** saber quem consultou ou exportou registros sensíveis, conforme política do órgão;
- **controle de compartilhamento:** evitar link público ou repasse informal de acesso;
- **qualidade e correção:** permitir saneamento cadastral sem apagar o histórico necessário à auditoria;
- **retenção definida:** manter dados pelo prazo administrativo e legal aplicável, nem além dele sem fundamento;
- **anonimização para divulgação:** qualquer exemplo externo deve ser fictício ou irreversivelmente anonimizado e autorizado.

Este documento não afirma quais controles específicos estavam configurados no ambiente do IVISA, porque as fontes consultadas não detalham a configuração de segurança do painel. Ele registra a restrição de divulgação adotada no portfólio e os princípios que devem orientar apresentação e eventual evolução.

### 12.3 Pendência de governança registrada

As fontes do portfólio registram que links e materiais com tabelas de registros identificáveis foram retirados da exposição pública e que **restringir o compartilhamento dessas fontes no Drive/Power BI ficou como decisão/ação pendente do responsável**. Este documento não reproduz nenhum desses links e não deve ser usado como caminho para localizá-los.

A recomendação prática é simples: revisar permissões, substituir compartilhamento aberto por acesso nominal quando aplicável, remover cópias desnecessárias e manter no portfólio apenas a descrição agregada/conceitual.

## 13. Resultados qualitativos

As fontes não fornecem métricas específicas e auditáveis deste BI — como redução de tempo de consulta, percentual de entrega ou impacto financeiro isolado. Em vez de inventar um número, o resultado é descrito qualitativamente, a partir da finalidade e do desenho da tela.

### 13.1 Rastreabilidade do caso individual

A operação passa a enxergar, em uma consulta, a ligação entre auto, AR digital, rastreio, status, vencimento e receita. Isso reduz a fragmentação da resposta e facilita comprovar em que etapa a notificação se encontra.

### 13.2 Busca aderente ao atendimento real

Permitir busca por auto, inscrição estadual/municipal, documento, ano e destinatário reconhece que a demanda nem sempre chega com a chave ideal. A tela se adapta à informação disponível, em vez de exigir que o usuário volte com outro dado.

### 13.3 Decisão por motivo de não entrega

Separar **ausente**, **mudou-se**, **desconhecido**, **não procurado** e **sem rastreio** evita tratar falhas diferentes com a mesma resposta. Cada status aponta para uma causa provável e um encaminhamento distinto.

### 13.4 Leitura conjunta de prazo e valor

Ao colocar vencimento e receita ao lado do status postal, a consulta ajuda a priorizar casos pelo risco operacional e pelo valor envolvido, sem perder de vista que entrega e pagamento são eventos diferentes.

### 13.5 Ponte entre sistema e BI

O case demonstra atuação de ponta a ponta no ecossistema: regra do sistema sanitário, qualidade do dado, suporte à operação e leitura em Power BI. Quem sustenta a origem entende melhor o indicador — e quem ouve a operação percebe onde a regra ou o cadastro está gerando retrabalho.

### 13.6 Divulgação responsável

Retirar link e print da tabela pública e substituí-los por fluxo e descrição conceitual é, também, um resultado profissional: prova de trabalho sem exposição de terceiros. Em dados governamentais e sancionatórios, saber o que **não** mostrar faz parte da competência.

## 14. Pendências e limites desta documentação

1. **Restrição de compartilhamento das fontes originais:** confirmar e concluir a revisão de permissões de qualquer material do IVISA que contenha registros identificáveis, mantendo acesso apenas a quem tiver necessidade legítima.
2. **Sem métricas próprias do BI nas fontes:** não foram localizados, nas fontes autorizadas para este documento, números de volume, entrega, tempo de consulta ou impacto financeiro específicos deste painel. Nenhum foi estimado.
3. **Sem detalhamento interno de integração:** frequência de carga, origem física dos retornos postais, tabelas e procedimentos não estão descritos nas fontes e não foram presumidos.
4. **Sem prova visual pública da tela:** por sigilo, a evidência visual adequada é o fluxo conceitual. Print real só com anonimização robusta e autorização expressa — e, mesmo assim, avaliando se a tabela anonimizada ainda permite reidentificação por combinação de campos.
5. **Indicadores agregados são possibilidades:** a seção 10 não deve ser citada como lista de funcionalidades já entregues.
6. **IA não é funcionalidade comprovada deste BI:** qualquer uso futuro é hipótese e exige governança própria.
7. **Atuação descrita no nível sustentado:** o documento afirma atuação no ecossistema SISVISA/IVISA, regras, correções e suporte à operação; não reivindica autoria exclusiva de todos os componentes do ambiente.

Esses limites não enfraquecem o case. Eles delimitam o que pode ser dito com responsabilidade e o que precisaria de evidência ou autorização adicional.

## 15. Como apresentar este case

### 15.1 Em portfólio público

Use a fórmula curta:

> **BI de Rastreio Postal de Multas e Autos de Infração — AR Digital (IVISA-Rio).** Consulta operacional linha a linha para acompanhar envio/entrega postal de notificações, status dos Correios, vencimento e receita, com busca por número do auto, inscrição estadual/municipal, documento, ano e destinatário. Atuação no ecossistema SISVISA/IVISA, com análise de regras, correções e suporte à operação (dez/2023–dez/2024). Por conter registros individuais de terceiros, não publico link nem print da tabela; apresento o fluxo e o funcionamento em conversa.

Acompanhe com o fluxo visual:

```text
Auto emitido → AR digital → Status Correios → Gestão
```

E, se necessário, com a lista de status: **entregue, ausente, mudou-se, desconhecido, não procurado e sem rastreio**.

### 15.2 Em entrevista ou reunião

Roteiro sugerido, sem abrir a tela real:

1. **Contexto:** IVISA-Rio, SISVISA, Vigilância Sanitária, período de atuação.
2. **Problema:** emitir o auto não basta; é preciso comprovar e acompanhar a notificação postal.
3. **Solução:** consulta Power BI linha a linha, sem KPI de abertura, porque o uso é resolver caso individual.
4. **Buscas:** auto, inscrições, documento, ano e destinatário.
5. **Status:** explicar a diferença operacional entre entregue, ausente, mudou-se, desconhecido, não procurado e sem rastreio.
6. **Gestão:** relacionar status a vencimento e receita sem confundir entrega com pagamento.
7. **Atuação:** regras, correções, dados e suporte no ecossistema SISVISA.
8. **Governança:** explicar por que link e print não são públicos e como você apresentaria com dados fictícios ou anonimizados autorizados.
9. **Evolução possível:** indicadores agregados por status, qualidade cadastral e receita associada — deixando claro que são possibilidades, não números entregues.

### 15.3 O que não fazer

- Não abrir o link real em apresentação pública ou compartilhamento de tela sem autorização.
- Não mostrar print “só rapidinho”, mesmo com alguns campos borrados, se a combinação restante ainda identificar alguém.
- Não citar volume, taxa de entrega, economia ou arrecadação deste BI sem fonte verificável.
- Não afirmar integração em tempo real, IA ou automação que não esteja comprovada.
- Não atribuir a si autoria exclusiva de todo o ecossistema.
- Não transformar status postal em juízo sobre o autuado: **ausente** não é má-fé, **desconhecido** não é fraude e **sem rastreio** não é prova de não envio.

### 15.4 Frase de fechamento

> Este case mostra meu trabalho onde sistema, dado e operação se encontram: a regra sanitária gera o auto, o AR digital rastreia a notificação, o status dos Correios orienta o próximo passo e o BI coloca vencimento e receita na mesma consulta — com sigilo sobre os registros individuais.

---

## Ficha resumida do case

| Item | Descrição |
|---|---|
| **Nome** | BI de Rastreio Postal de Multas e Autos de Infração — AR Digital |
| **Onde** | IVISA-Rio / Rio Saúde, ecossistema SISVISA |
| **Período de atuação** | Dezembro de 2023 a dezembro de 2024 |
| **Usuário principal** | Operação que consulta notificação, entrega, prazo e receita de casos individuais |
| **Finalidade** | Acompanhar envio/entrega postal de multas e autos, status Correios, vencimento e receita |
| **Buscas** | Número do auto, inscrição estadual, inscrição municipal, documento, ano e destinatário |
| **Status** | Entregue, ausente, mudou-se, desconhecido, não procurado, sem rastreio |
| **Colunas conceituais** | IM, estabelecimento, auto, AR digital, rastreio, status, documento, vencimento, entrega, receita |
| **Formato** | Power BI operacional, tabela linha a linha, sem KPIs/gráficos agregados na abertura |
| **Atuação** | Ecossistema SISVISA/IVISA, análise de regras, correções, dados e suporte à operação |
| **Stack sustentada do ecossistema** | Power BI; SISVISA em C#, ASP.NET Core, .NET 6/7 e APIs REST; SQL Server |
| **Restrição de divulgação** | Sem URL, print, exportação ou dados identificáveis; apresentação por fluxo e conceitos |

## 16. Fontes utilizadas

Este documento foi construído somente a partir das fontes indicadas para a tarefa e das informações do case nelas registradas:

- `~/MEMORY.md` — período e contexto da atuação Rio Saúde/IVISA-Rio SISVISA, existência dos materiais de Power BI do IVISA, restrição por tabelas com registros identificáveis de terceiros e pendência de restringir compartilhamento das fontes.
- `~/workspace/powerbi-portfolio/powerbi-portfolio/README.md` — nome do case, finalidade, buscas e nota de que telas originais com registros individuais não são publicadas por print ou link direto.
- `~/workspace/powerbi-portfolio/powerbi-portfolio/index.html` — descrição pública do case, fluxo **auto emitido → AR digital → status Correios → gestão**, status exemplificados e registro de que se trata de tela operacional linha a linha, sem gráficos agregados na abertura.
- `~/workspace/powerbi-portfolio/powerbi-portfolio/projetos/sisvisa-vigilancia-sanitaria.md` — atuação no SISVISA, período, stack do ecossistema, análise de regras/dados, correções, suporte e dashboards em Power BI.

Nenhuma URL do Power BI e nenhum dado identificável de terceiros foram incluídos. Exemplos de linha, quando apresentados, são fictícios e marcados como tal.

---

*Documentação independente do case, preparada para apresentação profissional de Marcio Teles da Silva. Não publicar junto com link, print ou exportação da tabela real.*
