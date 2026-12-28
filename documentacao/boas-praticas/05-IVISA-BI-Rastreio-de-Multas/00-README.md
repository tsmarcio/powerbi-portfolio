# BI de Rastreio Postal de Multas e Autos de Infração — AR Digital

## Visão geral

Este projeto documenta uma consulta operacional em Power BI, linha a linha, para acompanhar o envio e a entrega postal das notificações de multas e autos de infração no IVISA-Rio, no contexto da Rio Saúde e do ecossistema SISVISA. Diferente de painel executivo agregado, ele não abre com indicadores nem gráficos: abre com a própria tabela de consulta, porque quem entra normalmente já tem um caso para resolver e precisa responder o que aconteceu com a notificação daquele auto.

## Fluxo que o projeto organiza

O fluxo é auto emitido, AR digital, status dos Correios e gestão. A consulta reúne identificação do auto e do destinatário, AR digital e referência de rastreio quando existente, status postal, datas de entrega e vencimento e a dimensão financeira associada ao registro, sem reproduzir valores nesta documentação. As buscas previstas são por número do auto, inscrição estadual, inscrição municipal, documento, ano e destinatário, porque no atendimento real nem sempre a chave ideal está em mãos.

## Status e leitura

Os status contemplados são entregue, ausente, mudou-se, desconhecido, não procurado e sem rastreio. Cada um pede encaminhamento diferente: ausência temporária não é endereço errado; mudou-se e desconhecido pedem saneamento cadastral antes de reenviar; não procurado não é recusa expressa; sem rastreio não prova não envio nem não entrega; entregue não equivale a pagamento nem a encerramento administrativo.

## Limites e sigilo

A atuação documentada, de dezembro de 2023 a dezembro de 2024, foi no ecossistema SISVISA, com regras, correções, dados e suporte à operação, sem reivindicar autoria exclusiva de todos os componentes. Não há aqui link, captura, exportação, nome, documento, inscrição, endereço, número real de auto ou valor. Não há métricas próprias do BI nas fontes, e nenhuma é inventada.
