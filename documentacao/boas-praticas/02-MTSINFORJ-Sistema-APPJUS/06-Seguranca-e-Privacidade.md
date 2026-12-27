# APPJUS — Segurança e privacidade

## Princípios e sigilo
O sistema guarda dados financeiros de clientes de cada usuário e é tratado como crítico. Para cliente e público, a apresentação é de um desenvolvedor autônomo, com atendimento direto pelos canais públicos de suporte indicados na própria tela do sistema. Nenhum dado pessoal do responsável, nenhuma senha, chave ou código consta desta documentação, e detalhes internos de segurança não são publicados.

## Auditoria e correções
Em dezembro de 2026, a pedido do responsável, foi feita uma auditoria completa de segurança, em leitura e sem acessar dados de clientes. Falhas graves da base antiga e uma segunda leva de pontos foram corrigidas no banco online e no código, publicadas e verificadas. O repositório, que esteve público por um período, foi tornado privado, e código e estrutura passaram a ser tratados como conhecidos por princípio, ou seja, a segurança não depende de ninguém conhecer o desenho do sistema.

## Proteções de acesso
A senha mínima exigida tem dez caracteres, com maiúsculas, minúsculas e dígitos. Há confirmação de e-mail no cadastro, captcha nas telas de entrada, cadastro, recuperação e administração, recuperação de senha por e-mail, troca segura de senha e mensagens de erro em português. Existe freio contra cadastro em massa e auditoria de liberações e bloqueios. Se faltar configuração essencial, o sistema fecha sem login em vez de abrir inseguro. O segundo fator de autenticação está pronto, pendente de ativação pelo responsável, e não é descrito como proteção já ativa. Senhas que já passaram por conversa devem ser trocadas pelo caminho seguro, sem valores repetidos ou guardados em documento.

## Isolamento e pagamento
Cada usuário enxerga apenas a própria base, com regras de acesso aplicadas no próprio banco de dados, e não só escondidas na tela. O valor cobrado é forçado no servidor, sem depender do navegador. O pagamento acontece no ambiente do serviço especializado, sem o sistema tocar em dados de cartão. O boleto aguarda liberação manual após a compensação, como proteção contra fraude. O acesso de cortesia é único, controlado pelo responsável, pode ser alterado ou desligado quando ele quiser e nunca é divulgado publicamente.

## Privacidade
Os registros de acesso ao sistema não guardam o endereço de rede do visitante e são apagados após noventa dias. Material de demonstração, manual e treinamento usam somente dados fictícios. Termos e privacidade ficam em página própria, em linguagem simples, em conformidade com a lei geral de proteção de dados. Pontos de mascaramento e retenção de dados pessoais constam entre as melhorias técnicas conhecidas, declarados em vez de omitidos.
