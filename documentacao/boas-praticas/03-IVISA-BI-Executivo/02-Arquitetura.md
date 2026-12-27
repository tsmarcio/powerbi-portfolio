# Arquitetura — BI Executivo IVISA

## Camadas

A arquitetura conceitual começa na operação de vigilância sanitária, registrada no SISVISA. Esse sistema operacional, sustentado em C#/.NET com SQL Server, guarda licenciamento, multas, renovações e situação das inscrições. Sobre essa base atuam as regras dos indicadores: definições de licenciado, multado, não renovado, nunca licenciado e inscrição ativa sem licença, além do cruzamento temporal entre multa em um ano e licença no ano seguinte. Em paralelo, a base SINAE é comparada ao SISVISA e as divergências são expostas como tema próprio do painel. A camada de apresentação é o Power BI, com quatro páginas de análise para a presidência e a gestão, e páginas de detalhe de uso restrito à operação autorizada.

## Stack sustentada pelas fontes

Power BI na visualização executiva; SISVISA como sistema de origem; C#/.NET no desenvolvimento e sustentação do sistema; SQL Server nos dados, consultas e investigação de consistência; SINAE como base comparada. O repertório geral de BI do profissional envolvido inclui modelagem, tratamento de dados e indicadores, mas esta documentação não atribui técnica específica de modelagem, medida ou atualização a este painel em particular, porque as fontes descrevem o case pelo sistema, pelas regras e pelos indicadores.

## Fluxo de informação

Operação gera registro no SISVISA; regra de negócio classifica o registro; agregação por ano e por recorte produz o indicador; divergência com o SINAE sinaliza problema de qualidade; painel apresenta tendência e passivo; gestão decide prioridade de fiscalização e regularização; efeito é medido no período seguinte, por exemplo no cruzamento multados em 2023 por situação de licença em 2024 (10.981 com e 32.539 sem).

## O que não é descrito

Servidores, rede, agendamentos, credenciais, endereços de acesso, nomes físicos de tabelas e implementação interna do arquivo de BI não constam das fontes públicas e não são presumidos. Siglas SINAE, LSF e IM permanecem sem expansão inventada. Essa contenção é intencional: descreve-se a dependência lógica entre sistema, regra, dado e decisão, sem expor infraestrutura institucional nem detalhe identificável.
