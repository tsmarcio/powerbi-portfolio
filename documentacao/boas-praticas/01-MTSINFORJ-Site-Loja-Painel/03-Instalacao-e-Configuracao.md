# Site, Loja e Painel MTS — Instalação e configuração

## Natureza deste documento
Este projeto já está publicado e em operação; não é um programa que o cliente instala. Este arquivo descreve, em nível alto e sem nenhum segredo, como a publicação e a configuração foram organizadas, para quem for manter o sistema entender onde cada coisa mora. Nenhuma senha, chave ou dado de acesso é registrado aqui, por decisão de segurança.

## Pré-requisitos de manutenção
Manter o sistema exige acesso autorizado ao repositório privado de código, ao projeto de publicação no Cloudflare Pages, ao banco de dados da loja, ao serviço de pagamento, ao serviço de e-mails automáticos e ao registro do domínio. Esses acessos pertencem ao responsável e são concedidos pelos canais oficiais de cada serviço, nunca por compartilhamento de senha em conversa ou documento.

## Como a publicação funciona
O código vive no repositório privado; ao enviar uma alteração aprovada para a branch de publicação, o Cloudflare Pages publica automaticamente a nova versão no domínio oficial. Como o histórico é completo, qualquer publicação pode ser revertida para um ponto anterior conhecido, procedimento já usado quando um ajuste não agradou. Antes de considerar uma mudança pronta, a conferência é feita no site publicado, como cliente, no computador e no celular.

## Configurações que precisam ser preservadas
Três cuidados são obrigatórios em qualquer manutenção. Primeiro, os registros do e-mail corporativo do domínio, inventariados antes da migração, não devem ser alterados; a autenticação do serviço de e-mails automáticos foi adicionada sem tocar nesses registros, e o e-mail da empresa nunca parou. Segundo, os segredos de operação ficam apenas no ambiente de publicação, fora do código. Terceiro, a integração de pagamento deve ser testada em produção após qualquer mudança que a envolva, porque é ela que confirma a venda, dispara o aviso e baixa o estoque.

## Configuração pelo painel
O uso diário não exige instalação: produtos, fotos, destaques, carrosséis, clientes, avisos, relatórios e documentos são configurados nas guias do painel, com o padrão de doze itens por página. A logo do site funciona também como ícone de aplicativo na tela inicial do celular, sem loja de aplicativos envolvida.

## Sistema local anterior
O antigo sistema de documentos comerciais rodava apenas no computador local, com banco local, e permanece como referência histórica. Ele não deve ser publicado na internet no estado em que está, por não ter login; o caminho oficial de uso é a guia Cupons do painel. Limite honesto: este documento não é um roteiro de reinstalação do zero, porque as credenciais e os acessos necessários não são — e não devem ser — descritos em documentação.
