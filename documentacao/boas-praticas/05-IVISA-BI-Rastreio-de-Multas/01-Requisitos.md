# Requisitos — BI de Rastreio de Multas e Autos

## Objetivo e escopo

O requisito central é dar rastreabilidade administrativa à notificação: ligar auto, destinatário, AR digital, rastreio, status postal, vencimento, entrega e dimensão financeira associada em uma linha consultável, para a operação decidir o próximo passo de cada caso. O escopo é consulta operacional linha a linha em Power BI no ecossistema SISVISA do IVISA-Rio. Ficam fora da abertura indicadores e gráficos agregados, por desenho do produto, e fora de qualquer divulgação pública os registros individuais.

## Perguntas que a consulta deve responder

A notificação foi enviada? O AR digital retornou com qual status? Foi entregue, ficou ausente, o destinatário mudou-se, é desconhecido no endereço, não procurou a correspondência ou o registro está sem rastreio? Qual é o vencimento associado? Onde está determinado auto quando a busca começa por inscrição, documento, ano ou destinatário, e não pelo número do auto? A tela precisa aceitar o dado que a operação possui e conduzir ao registro correto.

## Buscas e colunas conceituais

Buscas requeridas: número do auto, inscrição estadual, inscrição municipal, documento, ano e destinatário. Colunas conceituais: inscrição municipal, estabelecimento, auto, AR digital, rastreio, status, documento, vencimento, entrega e receita associada, esta última sem valores nesta documentação. São conceitos de consulta, não nomes físicos de campos nem registros reais.

## Regras de interpretação

Entrega, vencimento, dimensão financeira e desfecho administrativo são dimensões diferentes e não podem ser confundidas. Sem rastreio é condição própria, não sinônimo de não entregue. Ausente não prova endereço errado; mudou-se e desconhecido exigem conferência cadastral; não procurado não é recusa; entregue não é pagamento. Nenhum requisito autoriza publicar linha real, presumir integração em tempo real, afirmar volume ou taxa de entrega, ou tratar status postal como juízo sobre a pessoa autuada.
