# Instalação e Configuração — BI de Tickets ATI/DEV IVISA

## Natureza do ambiente

Este BI é ferramenta interna de equipe em ambiente institucional autorizado, não produto de instalação pública. Este documento não fornece link, endereço interno, credencial, arquivo de painel ou instrução para reproduzir acesso ao ambiente real. Descreve-se a configuração conceitual de publicação e uso, sem segredos, para que o case possa ser entendido e uma solução equivalente possa ser planejada com governança.

## Pré-requisitos

É necessária uma fonte de casos classificados por tipo de requerimento e status, com período identificável para filtros de mês e ano; definições fechadas para resolvido, resolvido com observação e em análise; ambiente de Power BI com acesso nominal da equipe; e separação entre visão agregada compartilhável em apresentação e tabela de registros individuais de uso interno. No contexto original, o sistema de fundo é o SISVISA, sustentado em C#/.NET e SQL Server, e os casos nascem de divergências de complexidade e risco, cadastro, CEP e fluxo de licenciamento.

## Configuração de publicação

Publicar somente para o público de trabalho, com menor privilégio: quem atende a fila pode precisar do detalhe autorizado; quem lê gestão precisa dos agregados por tipo e status. Não compartilhar por link aberto. Antes de divulgar recorte, conferir total, soma dos tipos e soma dos status: no recorte verificado, 93 mais 32 mais 8 mais 13 igual a 146, e 133 mais 7 mais 6 igual a 146.

## Configuração do percentual e da apresentação pública

O percentual de resolvidos exibido, 98,9%, deve ficar marcado como ponto a confirmar até que definição e denominador sejam validados, pois os encerrados por status são 140 de 146, cerca de 95,9%. Configurar apresentação pública significa recriar gráficos dos agregados, omitir captura e link, e não expor solicitante, processo ou contato. Atualização, gateway e agendamento reais não são descritos porque não estão sustentados nas fontes públicas.
