# Anúncios em Marketplaces — Segurança e privacidade

## Princípios
A guia Anúncios vive dentro do painel restrito da MTS e herda as proteções dele: acesso com senha, sessão que encerra após período sem uso, novo login ao abrir outra aba e trava temporária após tentativas repetidas de senha errada. Nenhuma senha, chave, código ou dado pessoal consta desta documentação, e nenhum detalhe interno explorável é descrito aqui.

## Credenciais dos canais externos
No modo assistido atual, o painel não pede, não recebe e não guarda senha de nenhum e-commerce. O botão Enviar apenas entrega o conteúdo do anúncio para copiar e abre o site do canal escolhido; o login na conta de vendedor acontece diretamente naquele site, pela pessoa responsável, fora do painel. Isso reduz a superfície de risco: mesmo que alguém visse a tela de preparação do anúncio, não teria acesso às contas dos canais. Se um dia houver ligação direta com algum canal, ela deverá usar o caminho oficial de autorização daquele serviço, canal a canal, sem compartilhamento de senha, e a situação de cada ligação deverá ficar visível no painel.

## Dados envolvidos
O conteúdo preparado para o anúncio é o do produto já público na loja: título, descrição, fotos e especificações, além do valor definido para o canal. Dados de clientes da loja não fazem parte do pacote do anúncio e não são enviados a canal algum por esta guia. Quando uma venda de canal externo é tratada no painel, pedido e aviso seguem as mesmas regras da loja própria, com dados de quem comprou restritos à área administrativa.

## Código e projeto público
O código da loja e do painel fica em repositório privado, com segredos fora do código-fonte, no ambiente de publicação. O projeto público sanitizado no GitHub, que apresenta a solução de anúncios, foi preparado justamente para poder ser mostrado sem expor o código privado, dados de clientes ou qualquer segredo; sanitizado significa que o que é sensível foi retirado antes da publicação, e essa conferência faz parte da entrega. A seleção única de canal e a ausência de publicação em massa também são medidas de segurança operacional: impedem disparo acidental de muitos anúncios errados de uma só vez e mantêm conferência humana em cada envio. Como nenhum anúncio real foi publicado ainda, também não há histórico de exposição a relatar; a primeira publicação deve ser conferida campo a campo antes de concluir o envio no canal.
