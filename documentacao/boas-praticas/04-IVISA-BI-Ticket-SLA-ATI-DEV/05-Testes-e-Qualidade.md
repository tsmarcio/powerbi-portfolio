# Testes e Qualidade — BI de Tickets ATI/DEV IVISA

## Conferências que fecham

As somas principais do recorte verificado fecham. Por tipo: autodeclaração 93, outorga 32, comunicado de início de fabricação 8 e demais tipos agrupados 13 totalizam 146. As participações correspondentes são 63,7%, 21,9%, 5,48% e 8,9%, com arredondamentos próprios de exibição. Por status: resolvido 133, resolvido com observação 7 e em análise 6 também totalizam 146. A concentração de autodeclaração e outorga, 125 casos, equivale a cerca de 85,6% da fila e sustenta a leitura de prioridade.

## Ponto a confirmar: percentual de resolvidos

O painel exibe 98,9% de resolvidos, mas esse percentual não fecha com encerrados sobre total a partir da distribuição por status. Resolvidos e resolvidos com observação somam 140; 140 sobre 146 é aproximadamente 95,9%. Portanto, 98,9% deve ser registrado como percentual exibido pendente de confirmação de definição e denominador — por exemplo, eventual exclusão de categoria ou recorte diferente — sem afirmar qual explicação é a correta. Em teste de qualidade, essa divergência não é detalhe cosmético: cartão-síntese precisa reconciliar com a distribuição que o usuário vê, ou trazer sua definição visível.

## Validações recomendadas

Reconciliar total, tipos e status a cada recorte filtrado; testar filtro de mês, ano e status ATI contra contagens conhecidas; verificar se busca não altera universo sem aviso visual; conferir arredondamento de participações; e revisar casos resolvidos com observação para risco de reabertura. Também validar classificação de novos casos por tipo, porque erro de classificação desloca a prioridade de correção.

## Limites honestos

Não há nas fontes série histórica completa mês a mês, modelo interno, medidas, frequência de atualização ou prova de inteligência artificial neste BI. Os agregados valem para o recorte verificado. Qualidade aqui significa dizer o que fecha, marcar o que não fecha e não transformar percentual exibido em verdade fechada.
