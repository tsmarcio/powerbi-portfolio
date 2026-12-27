# Vivo Rio — Sistemas COLIBRI e OMIE — Arquitetura

## Visão geral

A arquitetura é descrita em nível conceitual, a partir de apoio de Marcio Teles aos sistemas COLIBRI e OMIE na Vivo Rio, com suporte de segundo e terceiro níveis em operação de alta demanda e compromisso de prazo de atendimento (SLA). O desenho abaixo mostra como as partes se relacionam para sustentar a operação da casa de espetáculos: o COLIBRI cuida de caixa, vendas, fechamento e relatórios, e o OMIE cuida de gestão, financeiro, contas a pagar e receber e fluxo de caixa; o suporte mantém os dois utilizáveis, tratando incidentes e apoiando os usuários.

## Componentes e camadas

- Sistema de caixa e vendas da casa: o COLIBRI concentra caixa, vendas, fechamento e relatórios, sendo a ferramenta do dia a dia da operação comercial.
- Sistema de gestão: o OMIE concentra gestão e financeiro — contas a pagar e receber e fluxo de caixa — dando a visão administrativa do negócio.
- Camada de suporte: atendimento N2 e N3 faz o diagnóstico aprofundado dos incidentes que o primeiro nível não resolve, com apoio direto aos usuários.
- Camada de base: hardware, software e redes da casa sustentam o acesso aos dois sistemas; falha nessa camada aparece para o usuário como “sistema fora do ar”.
- Relação entre os sistemas: a venda registrada na operação e o financeiro controlado na gestão precisam conversar na rotina da empresa; divergência entre caixa, relatórios e fluxo de caixa é sinal de incidente a investigar.
- Limite de evidência: a fonte não detalha integrações, infraestrutura interna ou fornecedores dos sistemas; esta arquitetura descreve papéis e frentes de suporte, sem inventar desenho técnico interno.

## Decisões e limites

A fonte deste case é curta e esta documentação declara o limite: não há dados comprovados sobre período da atuação, quantidade de pontos de venda ou usuários, volumes de vendas, ferramentas de chamado ou resultados numéricos, e nada disso é inventado. As telas dos sistemas exibidas no portfólio são ilustrativas públicas, identificadas como ilustrativas, e não reproduzem telas internas da operação. O que se afirma é o sustentado: suporte N2 e N3 ao COLIBRI e ao OMIE na Vivo Rio, com diagnóstico, apoio a usuários, hardware, software e redes, em alta demanda e SLA.

Onde a fonte não detalha um componente, esta arquitetura declara a ausência em vez de desenhar o que não foi comprovado.
