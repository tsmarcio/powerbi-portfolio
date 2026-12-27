# Anúncios em Marketplaces — Arquitetura

## Visão geral
A guia Anúncios é parte do painel de administração da MTS e compartilha a mesma arquitetura da loja: código em repositório privado no GitHub, publicação no Cloudflare Pages no mesmo domínio do site e banco de dados Cloudflare D1 da loja, onde já vivem produtos, pedidos, clientes, avisos e documentos. Não há servidor separado, banco paralelo nem cadastro duplicado de produto para anunciar.

## Como o conteúdo do anúncio é montado
Ao escolher um produto e marcar a caixinha de um canal, a guia monta o pacote do anúncio a partir dos dados atuais daquele produto no painel: título, descrição, fotos e especificações. O botão Enviar entrega esse conteúdo pronto para copiar e abre o e-commerce escolhido, onde a pessoa cola, confere e envia. Como a fonte é o cadastro vivo do painel, corrigir a descrição ou trocar uma foto na guia Produtos reflete no próximo anúncio preparado, sem retrabalho em outro sistema.

## Canais e seleção única
Os canais contemplados são Mercado Livre, OLX, Shopee, Amazon, Magalu, Americanas, Casas Bahia, TikTok Shop, Shein, Facebook Marketplace, KaBuM, Carrefour e Enjoei (13 canais), apresentados como opções em popup em cada produto, com uma única seleção por vez. Essa restrição é arquitetural e de regra ao mesmo tempo: ela impede, por desenho, a publicação em massa e obriga a conferência anúncio a anúncio. O valor de venda pode ser guardado separadamente por canal, junto ao produto, porque as condições de cada e-commerce são diferentes.

## Interligação com estoque, pedido e aviso
A venda originada em canal externo deve se refletir no mesmo inventário da loja: estoque, baixa única, pedido e aviso interligados ao painel. Baixa única significa que o mesmo item não baixa duas vezes pelo mesmo fato, regra já aplicada nas vendas da loja própria e nos documentos comerciais, e que vale como princípio também aqui. Assim, o painel continua sendo o lugar onde o responsável enxerga o que tem, o que vendeu e o que precisa repor, independentemente do canal.

## Modo assistido e evolução possível
No estado atual, a arquitetura é assistida: o sistema prepara, a pessoa cola e envia no site do canal, usando a própria conta de vendedor em cada e-commerce. Nenhuma credencial de canal externo é guardada pelo painel nesse modo. A evolução desejada é a ligação direta onde houver caminho oficial de integração, canal a canal, com a situação de cada ligação visível; isso ainda não é o estado entregue e depende de autorização de conta em cada serviço. Um projeto público sanitizado no GitHub apresenta a solução sem expor o código privado da loja, dados de clientes ou segredos.
