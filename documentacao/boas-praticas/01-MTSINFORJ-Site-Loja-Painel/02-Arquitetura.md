# Site, Loja e Painel MTS — Arquitetura

## Visão geral
A arquitetura foi escolhida para ser simples de manter, barata de operar e fácil de reverter: cada publicação tem histórico completo e pode voltar a um ponto anterior. Site, loja e painel vivem no mesmo projeto de publicação e leem e escrevem no mesmo banco de dados, de modo que o que o painel administra é exatamente o que a loja vende, sem cópias desencontradas.

## Componentes
O código-fonte fica em repositório privado no GitHub, que é a fonte única da verdade e guarda o histórico de versões. A publicação é feita no Cloudflare Pages, com hospedagem e atualização automática a partir do repositório. O banco de dados é o Cloudflare D1 da loja, onde ficam produtos, pedidos, clientes, carrosséis, avisos, visitas e documentos comerciais, incluindo a tabela própria dos documentos da guia Cupons. O pagamento é processado pelo Mercado Pago Checkout Pro, em ambiente do próprio serviço, sem o site tocar em dados de cartão. Os e-mails automáticos de venda, suporte e reposição saem pelo Resend, com domínio verificado. O domínio é registrado no Registro.br, com redirecionamento do endereço sem o prefixo para o endereço oficial, e o e-mail corporativo do domínio é mantido no serviço de e-mail já existente, preservado intacto na migração.

## Fluxo de dados da compra
A loja lê os produtos do banco. No fechamento, o servidor valida produto ativo, valor e estoque antes de criar a cobrança, recusando quantidade acima do disponível. Com o pagamento aprovado, o pedido fica registrado, o estoque baixa uma única vez e o responsável recebe aviso por e-mail. O cliente confirma pelo canal de mensagens da empresa com um toque após pagar. O mapa do site é gerado automaticamente a partir do banco: produto novo entra, produto alterado atualiza a data e produto excluído sai.

## Painel e sessão
O painel é uma área restrita do mesmo site. Entrar pelo botão de administração sempre pede senha; atualizar a página mantém guia, página, rolagem, filtros e até janela aberta; fechar a aba e abrir outra pede login de novo; trinta minutos sem uso encerram a sessão e tentativas repetidas de senha errada geram trava temporária. As listas carregam de forma enxuta, reaproveitando carga recente e deixando números pesados para a guia de relatórios, para o painel continuar rápido no celular.

## Documentos comerciais
A guia Cupons reconstrói, dentro do painel, a função de um sistema local anterior em ASP.NET Core com banco local, que não podia ir para a internet por não ter login. Na arquitetura atual, nota de serviço, comprovante de venda e orçamento compartilham login, clientes, estoque e e-mail do painel, com numeração automática por tipo e link seguro para o cliente abrir apenas o próprio documento.

## Decisões e limites
Cada integração tem função única e substituível. Segredos de operação ficam no ambiente de publicação, fora do código-fonte e fora desta documentação. A descrição automática de fotos dos carrosséis vem hoje do nome do arquivo e do item escolhido; o uso de inteligência artificial de imagem para isso segue sem decisão do responsável.
