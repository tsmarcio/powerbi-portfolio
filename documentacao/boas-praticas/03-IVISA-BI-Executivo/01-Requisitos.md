# Requisitos — BI Executivo IVISA

## Objetivo e escopo

O requisito central é dar à presidência e à alta gestão uma visão executiva, comparável entre anos, do licenciamento sanitário, das multas, da série histórica financeira associada ao licenciamento e das divergências SINAE × SISVISA. O escopo compreende quatro páginas de análise em Power BI alimentadas pela operação do SISVISA, sistema que registra licenciamento, multas, renovações e situação das inscrições. Ficam fora do escopo público registros individuais, páginas de detalhe, links de acesso e qualquer identificação de estabelecimento ou responsável.

## Perguntas que o painel deve responder

Quantos estabelecimentos estão licenciados e como o total evoluiu? Quantos foram multados em cada ano verificado? Dos multados em 2023, quantos tinham licença em 2024 e quantos seguiam sem? Qual é o tamanho do passivo, separado em inscrição ativa sem licença, quem nunca licenciou e quem não renovou? Como evolui a série histórica financeira do licenciamento, sem exposição de valores nesta documentação? Onde SINAE e SISVISA divergem, de modo que a correção da base entre na pauta de gestão?

## Regras de leitura

Cada indicador depende de definição explícita: quem conta como licenciado, em que ano, com qual situação; como o multado de um ano é cruzado com a licença do ano seguinte; o que caracteriza inscrição ativa sem licença, nunca ter licenciado e não ter renovado. Os recortes verificados — 100.498 licenciados em 2024, 37.788 multados em 2023, 10.981 multados de 2023 com licença em 2024, 32.539 sem licença, 393.889 inscrições ativas sem licença, 351.274 que nunca licenciaram e 16.307 que não renovaram — não são parcelas somáveis entre si sem conhecer a definição de cada cruzamento.

## Requisitos não funcionais

O painel deve ser legível em poucos minutos por público executivo, manter série histórica longa (licenciados desde 2016 nos agregados verificados), expor divergência de bases como indicador e não escondê-la atrás de total fechado, e separar visão agregada de detalhe restrito. Correção de divergência deve ocorrer na origem — regra, cadastro ou processo — e não por ajuste manual no relatório. Nenhum requisito autoriza publicar detalhe identificável, credencial, endereço interno de acesso ou valor financeiro nesta camada documental.
