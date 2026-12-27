# Instalação e Configuração — BI de Rastreio de Multas

## Natureza do ambiente

Esta consulta é ferramenta operacional interna em ambiente institucional autorizado, com registros individuais de notificação. Não é produto de instalação pública. Este documento não fornece link, endereço interno, credencial, arquivo, exportação ou instrução para acessar o ambiente real. Descreve a configuração conceitual necessária, sem segredos, para entender o case e planejar solução equivalente com governança.

## Pré-requisitos conceituais

É preciso um sistema de origem que emita e vincule auto, destinatário, inscrições, documento, ano e vencimento — aqui, o ecossistema SISVISA —; processo postal com AR digital e referência de rastreio; retorno de status classificado como entregue, ausente, mudou-se, desconhecido, não procurado ou sem rastreio; ambiente de Power BI com acesso nominal; e regra clara de quem pode ver linha individual e quem só pode ver agregado. Sem vínculo confiável entre auto e AR, a tela mostra dado presente, mas operacionalmente enganoso.

## Configuração de publicação

Publicar apenas para operação com necessidade legítima, com menor privilégio e sem compartilhamento por link aberto. A abertura deve ir direto à consulta e às buscas por auto, inscrição estadual, inscrição municipal, documento, ano e destinatário, sem obrigar passagem por cartões agregados. Campos exibidos devem ser os indispensáveis ao perfil; documento e identificação exigem cuidado reforçado. Valores financeiros não são reproduzidos nesta documentação pública.

## Configuração para apresentação externa

Fora do ambiente autorizado, apresentar somente fluxo, buscas, status e colunas conceituais, com exemplo fictício marcado como fictício quando necessário. Nunca usar captura real, nem com borrões parciais, se a combinação restante ainda identificar alguém. Frequência de carga, origem física dos retornos e integração com os Correios não são configuradas nem afirmadas aqui por falta de sustentação nas fontes.
