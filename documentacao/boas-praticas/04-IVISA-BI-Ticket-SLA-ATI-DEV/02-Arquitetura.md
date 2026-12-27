# Arquitetura — BI de Tickets ATI/DEV IVISA

## Camadas sustentadas

A camada de apresentação é o Power BI, com indicadores de volume, gráficos por tipo e por status, percentual de resolução exibido e filtros de mês, ano, status ATI e busca. O sistema de contexto é o SISVISA, cujos fluxos de licenciamento geram os casos atendidos pela equipe ATI/DEV. O desenvolvimento e a sustentação desse sistema ocorrem em C#/.NET, e os dados do contexto estão em SQL Server, base das regras e da investigação de inconsistências. Essa é a arquitetura que as fontes sustentam; o restante é limite declarado, não lacuna a preencher com chute.

## Fluxo conceitual

Um fluxo de licenciamento trava ou diverge — complexidade e risco, cadastro, CEP ou etapa do processo — e nasce um ticket ou requerimento. O caso é ligado a um tipo, como autodeclaração, outorga ou comunicado de início de fabricação, e entra em análise. A equipe corrige bug, ajusta regra ou dado, ou destrava o processo. O encerramento é registrado como resolvido ou resolvido com observação; o que não encerrou permanece em análise. O Power BI agrega esse conjunto e devolve à equipe a leitura de concentração e estágio, que orienta a próxima correção.

## Leitura dos componentes

No recorte verificado, a arquitetura precisa sustentar 146 casos classificados sem perder a distinção entre 93 de autodeclaração, 32 de outorga, 8 de comunicado de início de fabricação e 13 de demais tipos, nem entre 133 resolvidos, 7 resolvidos com observação e 6 em análise. Filtro temporal e filtro de status são componentes de investigação, não enfeite: permitem comparar períodos e isolar a fila aberta.

## Não afirmado

Modelo de dados interno do painel, tabelas e relacionamentos, fórmulas específicas, modo de conexão, gateway, frequência de atualização e estrutura exata das tabelas de origem não constam das fontes. Também não se afirma classificação automática de tickets. A força arquitetural do case está na ligação entre sistema sustentado, classificação consistente e leitura agregada da fila, com detalhe individual restrito ao uso interno autorizado.
