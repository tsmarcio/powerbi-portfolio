# Site, Loja e Painel MTS — Segurança e privacidade

## Princípios
Este documento descreve compromissos em nível alto, sem detalhe explorável. Nenhuma senha, chave, código ou dado pessoal consta desta pasta. A regra prática do projeto é simples: segredo mora no ambiente de publicação, dado de cliente mora na área restrita e documento público não carrega nenhum dos dois.

## Acesso ao painel
O painel é restrito e pede senha ao entrar pelo site e ao abrir nova aba. A sessão encerra após trinta minutos sem uso, é renovada pelo uso de verdade e não apenas por atualizar a página, e tentativas repetidas de senha errada geram trava temporária. Sem sessão válida, a área administrativa e suas operações recusam o acesso. A troca periódica da senha do painel pelo caminho seguro é recomendada como boa prática de higiene de acesso.

## Código, segredos e publicação
O repositório de código é privado e sob controle do responsável, com histórico completo e possibilidade de retorno a versões anteriores. Os segredos de operação ficam fora do código-fonte, no ambiente de publicação. O sistema local anterior de documentos, sem login e com operação aberta, foi justamente considerado inadequado para a internet; a função foi reconstruída atrás do login do painel, corrigindo essa fragilidade.

## Compra e pagamento
O fechamento da compra valida no servidor produto ativo, valor e estoque, de modo que adulterar a tela não altera o que é cobrado nem permite comprar acima do disponível. O pagamento acontece no ambiente do serviço especializado; o site não recebe nem guarda dados de cartão. A baixa de estoque de venda aprovada acontece uma única vez e fica registrada no pedido, evitando duplicidade.

## Dados de clientes e privacidade
Não há cadastro de conta no site: os dados informados na compra e no formulário de suporte ficam apenas no painel do responsável, para atender, entregar e responder. Clientes da loja e clientes expressivos ficam em áreas e bancos separados, para a vitrine pública nunca se misturar com o cadastro de quem comprou. O link de documento comercial enviado ao cliente abre somente aquele documento, sem login e sem acesso ao painel, e identificação inválida não revela nada. A política de privacidade está publicada no rodapé, ao lado das demais políticas. A venda é feita como pessoa física, com atendimento direto e sem exposição de documentos pessoais no site. Nas visitas, robôs e acessos suspeitos são separados das pessoas, sem inflar números. Registro opcional adicional de autenticação de e-mail ainda não foi adicionado e consta como pendência conhecida.
