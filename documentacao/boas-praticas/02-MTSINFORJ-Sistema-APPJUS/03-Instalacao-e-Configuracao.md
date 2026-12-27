# APPJUS — Instalação e configuração

## Natureza deste documento
O APPJUS é um sistema web já publicado; o usuário final não instala nada, apenas acessa pelo navegador, cria o acesso e entra. Este arquivo descreve, em nível alto e sem nenhum segredo, como publicação e configuração estão organizadas para quem mantém o sistema. Nenhuma senha, chave, código ou dado de acesso é registrado aqui.

## Acesso do usuário
A pessoa chega pela tela pública do sistema ou pela loja parceira, lê as condições de acesso vitalício sem mensalidade, cria o acesso com confirmação de e-mail e paga no ambiente do serviço de pagamento, ou usa o acesso de cortesia caso o tenha recebido em conversa direta com o responsável. Pagamento aprovado por Pix ou cartão libera automaticamente; boleto fica registrado aguardando compensação e liberação manual. O manual de treinamento pode ser baixado na tela de entrada e o treinamento clicável fica dentro do sistema, na base da tela.

## Publicação e manutenção
O código vive em repositório privado e a publicação é automática a partir da branch que está no ar, no Cloudflare Workers. Manter o sistema exige acessos autorizados ao repositório, ao ambiente de publicação, ao banco e autenticação, ao serviço de pagamento e ao serviço de e-mails, todos pertencentes ao responsável e concedidos pelos canais oficiais de cada serviço. Segredos de configuração ficam nos ambientes próprios de cada serviço, fora do código-fonte e fora desta documentação. O sistema foi feito para fechar sem login se faltar configuração essencial, em vez de abrir de forma insegura.

## Configurações sensíveis ao funcionamento
Quatro pontos merecem atenção em qualquer manutenção. A cobrança deve continuar forçando o valor no servidor. A liberação automática deve continuar valendo para pagamento aprovado, mantendo o boleto como exceção manual. O isolamento de dados por usuário, aplicado no banco, não pode ser relaxado em nenhuma alteração. E toda publicação precisa ser conferida no cadastro e no caminho logado, não só na tela de entrada, lição registrada depois de uma reorganização que travou quem já estava dentro.

## Limites e pendências de configuração
O segundo fator de autenticação da administração está pronto, mas pendente de ativação pelo responsável, portanto não deve ser descrito como proteção já ativa. Há pontos técnicos conhecidos em aberto, como permissões do fluxo de publicação, sincronização da chave pública do captcha, auditoria de dependências e peso da imagem do logotipo. Colocar o sistema para rodar bem nos buscadores e decidir sobre aplicativo em loja de aplicativos são decisões ainda sem resultado. Este documento não é roteiro de reinstalação do zero, porque as credenciais necessárias não são — e não devem ser — descritas em documentação.
