# Arquitetura — BI de Rastreio de Multas e Autos

## Camadas sustentadas pelas fontes

A camada de consulta é o Power BI, em tabela operacional linha a linha, sem indicadores nem gráficos agregados na abertura. O sistema de origem e ecossistema é o SISVISA, no IVISA-Rio e na Rio Saúde, onde o fluxo sanitário emite o auto e sustenta identificadores, vínculos e regras. O desenvolvimento do ecossistema é registrado em C#, ASP.NET Core, .NET 6/7 e APIs REST, com SQL Server para dados, análise de erros e validação de regras. O processo externo refletido na consulta é o envio postal com AR digital e o retorno de status dos Correios.

## Fluxo de informação

O auto de infração ou a multa nasce no fluxo sanitário com auto, destinatário, inscrições, documento, ano, vencimento e dimensão financeira associada. A notificação segue por via postal rastreável com AR digital, e a referência de rastreio faz a ponte entre registro administrativo e evento postal. O retorno informa entregue, ausente, mudou-se, desconhecido, não procurado ou sem rastreio. A consolidação para consulta permite buscar por auto, inscrição estadual ou municipal, documento, ano e destinatário, conferir status e decidir encaminhamento postal, cadastral, financeiro ou administrativo.

## Qualidade do vínculo

A arquitetura só funciona se identidade do registro, semântica do status e separação de dimensões estiverem corretas. Auto, inscrição, documento e destinatário precisam apontar para o mesmo caso; cada status tem consequência própria; entrega não se mistura com vencimento nem com pagamento. Vínculo quebrado entre auto e AR, cadastro que gera devolução repetida e ausência de retorno são falhas que a leitura operacional precisa revelar, não esconder.

## Não afirmado

Frequência de atualização, integração automática em tempo real com os Correios, tabelas, consultas, medidas específicas, gateway, workspace, licenciamento, retenção, volume de registros e percentuais de entrega não constam das fontes e não são presumidos. Esta é arquitetura conceitual, não diagrama de implantação nem exposição de infraestrutura institucional.
