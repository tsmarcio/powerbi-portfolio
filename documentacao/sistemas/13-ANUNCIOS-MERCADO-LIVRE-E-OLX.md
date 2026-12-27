# 13 — Anúncios nos principais e-commerces: Enviar, popup pequeno e tudo mastigado

## Resumo em uma frase

Na guia **📣 Anúncios** do painel, cada produto mostra todos os
principais e-commerces como **caixinhas**, mas **só uma pode ficar
selecionada por vez**; um único botão **📤 Enviar** abre o fluxo
daquele canal somente, com **tudo mastigado para copiar** — título,
descrição, preço daquele canal, especificações e fotos — e o botão
de abrir o site oficial para o lojista só **colar, conferir e enviar
lá**. Sem interligação no caminho principal e sem fingir envio
direto: **a confirmação final é no e-commerce**, porque sem ligação
da conta o painel não publica sozinho.

![Guia Anúncios no computador — botão Enviar e popup pequeno de escolha](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/01-guia-anuncios-desktop.png)

*Tela de demonstração com dados fictícios, marcações numeradas.
Nenhum anúncio real foi publicado para esta documentação. O painel
real exige login; quando houver print real autorizado, as imagens
são trocadas mantendo as legendas.*

## O desenho final (decisão do lojista)

O pedido evoluiu em três passos, e o desenho final é o terceiro:

1. Primeiro: interligar Mercado Livre e OLX ao painel.
2. Depois: acrescentar Shopee, Amazon e os demais principais, um
   produto por vez, escolhendo onde anunciar.
3. **Final:** “não preciso que tenha interligação, só preciso que vá
   tudo mastigado para eu apenas enviar o anúncio; pode ser um botão
   enviar, só posso enviar para um local por vez, era só eu selecionar
   uma caixinha e enviaria para aquele e-commerce”.

Regras que o desenho respeita:

- **Um produto e um e-commerce por vez.** Marcar outra caixinha
  desmarca a anterior (comportamento de radio, visual de caixinha).
  Nada de enviar para vários, nada de seleção múltipla, nada de
  publicação em massa.
- **Um único botão Enviar por produto.** Sem seleção, ele pede para
  escolher um e-commerce. Com seleção, abre só o canal escolhido.
- **Tudo mastigado:** título pronto no limite do canal, descrição
  pronta, preço daquele canal editável, categoria, condição, marca,
  modelo, código de barras, peso/medidas e especificações quando
  existirem, fotos visíveis e baixáveis, botões **Copiar tudo
  mastigado**, **Copiar título**, **Copiar descrição** e **Abrir
  [e-commerce] para anunciar** (página oficial).
- **Honestidade na tela:** uma frase simples diz que o Enviar prepara
  e abre o site escolhido e que a confirmação final é lá.
- **Secundário discreto:** depois de anunciar, uma área recolhível do
  popup guarda link/código/status/data de expiração e permite marcar
  publicado/pausado/encerrado/vendido. Vendido baixa o estoque **uma
  única vez**, gera pedido com a origem do canal e aviso para
  pausar/encerrar nos outros canais se zerar.
- **Automático opcional/futuro:** as integrações oficiais de Mercado
  Livre, Shopee e Amazon continuam guardadas no código como opção
  secundária recolhível, sem poluir o fluxo principal e sem exigir
  ligar conta para anunciar.

![Só uma caixinha por vez](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/07-uma-caixinha-por-vez.png)

## Canais, requisitos e taxas

| Canal | Caminho principal | Quem pode vender / requisito | Taxa que afeta o preço (conferir no canal) | Página oficial |
|---|---|---|---|---|
| Mercado Livre | Assistido simples (automático opcional/futuro) | Conta de vendedor; sem ligar conta no painel para o assistido | Comissão por categoria/tipo de anúncio; frete pode sair do preço | mercadolivre.com.br/anunciar |
| OLX | Assistido | Conta na OLX; API oficial não cobre informática | Plano/limite/destaque por categoria e região | olx.com.br/anunciar |
| Shopee | Assistido simples (automático opcional/futuro) | Loja na Central do Vendedor; automático exigiria empresa aprovada + app Open Platform | Comissão e taxa de envio por categoria/faixa/campanha | seller.shopee.com.br |
| Amazon | Assistido simples (automático opcional/futuro) | Conta de vendedor; automático exigiria Professional + SP-API | Mensalidade Professional (se aplicável) + comissão por categoria | sellercentral.amazon.com.br |
| Magalu | Assistido, conta aprovada lá | CNPJ ativo há mais de 3 meses (MEI pode), NF-e em toda venda | Comissão de referência de 18% (promoção de novo pode baixar) + tarifa fixa por item | marketplace.magalu.com |
| Americanas | Assistido, conta aprovada lá | CNPJ com CNAE de varejista, NF-e, conta da empresa; confirmar MEI no cadastro | Comissão por categoria (referência 12%–19%), sem mensalidade | marketplace.americanas.com.br |
| Casas Bahia | Assistido, conta aprovada lá | CNPJ (MEI aceito), NF-e, conta da empresa; um cadastro vende em Casas Bahia, Ponto e Extra | Comissão por categoria (informática em torno de 18,5%; faixa 18,5%–21%) | marketplace.grupocasasbahia.com.br |
| TikTok Shop | Assistido, conta aprovada lá | CNPJ (MEI aceito), NF-e e análise; usado só para convidados em categorias específicas | Comissão por faixa de preço + programa de envio | seller-br.tiktok.com |
| Shein | Assistido, conta aprovada lá | Pré-cadastro de empresa com documentação e aprovação; eletrônicos são categoria secundária | Comissão por categoria sobre o preço final (demais categorias em torno de 18%) | seller-br.shein.com |
| Facebook Marketplace | Assistido | Conta pessoal; sem API oficial pública de anúncio; bom para usado/local | Venda local negociada com o comprador; conferir condições na tela | facebook.com/marketplace |
| KaBuM | Assistido, conta aprovada lá | CNPJ ativo há pelo menos 3 meses, NF-e, estoque físico, só novos de tecnologia/games | Comissão de 18% nos departamentos | kabum.com.br/hotsite/marketplace |
| Carrefour | Assistido, conta aprovada lá | CNPJ ativo, NF-e, entrega para todo o Brasil e aprovação | Comissão de 16% em todas as categorias (página oficial) | marketplace.carrefour.com.br |
| Enjoei | Assistido | Pessoa física 18+, CPF e conta bancária no mesmo CPF; novo e usado | Modo Grátis/Clássico/Turbinado muda comissão e exposição | enjoei.com.br |

> Taxas e regras mudam: os valores acima são referência consultada em
> dezembro de 2026 nas páginas oficiais/ajuda de cada canal e servem
> para montar o **preço separado de cada canal**. Antes de anunciar,
> confira a tabela vigente dentro da sua conta de vendedor.


![Canais e regras](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/03-canais-regras.png)

Critério de inclusão: os principais e-commerces/marketplaces do
Brasil para informática/eletrônicos. **KaBuM** entra pelo nicho de
tecnologia/games; **Carrefour**, pelo varejo generalista com
marketplace aprovado; **Enjoei**, para usado/desapego de pessoa
física. Produto **digital** (sistema, licença, IPTV, série) fica fora
desta etapa em todos os canais: as regras de categoria são outras.
Usado só onde o canal aceita (OLX, Facebook, Enjoei e, conforme a
categoria, Mercado Livre/Shopee/Amazon); nos varejistas aprovados o
painel bloqueia usado com explicação simples.

## Como funciona, passo a passo

1. Abra a guia **📣 Anúncios** (busca, filtro por canal/situação,
   12 produtos por página, foto, preço do site, estoque e situação
   de cada canal no card).
2. No produto, toque em **📤 Enviar**: abre um **popup pequeno** com os e-commerces. **Marque uma caixinha** — por exemplo Shopee. Marcar
   outra desmarca a anterior.
3. Toque em **📤 Enviar** dentro do popup pequeno. Sem caixinha marcada, o painel pede a
   escolha; com caixinha, abre o fluxo só daquele canal.
4. Confira o mastigado: fotos (com **Baixar foto**), título no limite
   do canal, descrição, **preço daquele canal** já pensando em taxa
   e frete, categoria/condição/marca/modelo/especificações e as
   regras/taxas do canal no topo do popup.
5. Toque em **📋 Copiar tudo mastigado** (ou copiar só título/
   descrição) e em **Abrir [e-commerce] para anunciar**.
6. No site oficial: escolha a categoria, cole, suba as fotos,
   confira preço/envio e **envie lá**. Essa é a confirmação final.
7. Volte ao popup, abra **📌 Depois de anunciar** e guarde link/
   código/status/expiração como publicado.
8. Vendeu lá? Na mesma área, informe a quantidade e toque em
   **Marcar vendido e baixar estoque**: baixa uma vez, entra em
   Pedidos com a origem do canal e gera aviso.

![Popup mastigado no computador](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/02-popup-mastigado-desktop.png)

![Copiar tudo e abrir o site](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/08-copiar-tudo-e-abrir.png)

![Depois de anunciar: link, status e vendido](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/04-vendido-baixa-pedido-aviso.png)

No celular é o mesmo desenho, popup pequeno com caixinhas em 2 colunas, sem
rolagem horizontal:

![Guia Anúncios no celular](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/05-guia-anuncios-celular.png)

![Popup mastigado no celular](https://raw.githubusercontent.com/tsmarcio/mts-painel-anuncios-marketplaces/main/docs/imagens/06-popup-celular.png)

## Estoque, pedidos e avisos

- O estoque é **um só**, o do painel. Estoque zerado bloqueia o
  anúncio; preço inválido e título acima do limite do canal são
  recusados com explicação simples.
- **Vendido** em qualquer canal: confirmação antes, baixa uma única
  vez por chave da venda (clique duplo não baixa de novo), sem baixa
  parcial (venda maior que o estoque é recusada sem pedido órfão),
  pedido registrado com **origem do canal** (filtros novos em
  Pedidos/Relatórios para todos os canais) e aviso na guia Avisos.
- Se o estoque zera, o aviso pede pausar/encerrar nos outros canais
  e conferir o site — sem interligação, essa pausa é manual e o
  painel diz isso em vez de fingir sincronização.

## Dos dois jeitos: assistido pronto e o que falta para interligar

Prioridade do lojista: **inicialmente o modo mais simples, e
continua**. O assistido está pronto para todos os canais e não
depende de API. O direto é a segunda camada: no popup de cada canal
aparece a situação da ligação, o botão **🚀 Postar direto** quando a
conta estiver ligada e **🔗 Ligar conta** ou o que falta exatamente
quando não estiver — sem travar o assistido.

| Canal | Assistido pronto? | Direto possível? | O que falta exatamente para interligar | Depende só do lojista? |
|---|---|---|---|---|
| Mercado Livre | Sim | Sim, código pronto | Criar aplicação no DevCenter, guardar `ML_CLIENT_ID`/`ML_CLIENT_SECRET` no Cloudflare, cadastrar redirect/webhook, autorizar a conta uma vez, testar com 1 produto | Autorizar a conta; aplicação/credenciais são configuração do servidor |
| OLX | Sim | Não para informática | Nada a ligar: API oficial não cobre computadores/acessórios; fica só assistido | Conta na OLX para anunciar lá |
| Shopee | Sim | Sim, código pronto | Loja de empresa aprovada (documentos da empresa, ao menos 1 pedido em 30 dias), app Seller In-house no Open Platform, `SHOPEE_PARTNER_ID`/`SHOPEE_PARTNER_KEY` no Cloudflare, redirect/push, autorizar a loja, testar com 1 produto | Ter a loja aprovada e autorizar; app/credenciais são configuração |
| Amazon | Sim | Sim, código pronto | Conta Professional (plano pago), aplicação privada SP-API, `AMAZON_LWA_CLIENT_ID`/`AMAZON_LWA_CLIENT_SECRET`/`AMAZON_REFRESH_TOKEN`/`AMAZON_SELLER_ID` no Cloudflare, testar com 1 produto | Assinar/ter o plano e gerar as credenciais na conta dele |
| Magalu | Sim | Depois da aprovação | Conta aprovada (CNPJ há mais de 3 meses, NF-e) e credencial de integração liberada pelo Magalu/integrador | Pedir aprovação da conta |
| Americanas | Sim | Depois da aprovação | Conta aprovada (CNPJ, CNAE de varejista, NF-e) e credencial liberada pela Americanas/integrador | Pedir aprovação da conta |
| Casas Bahia | Sim | Depois da aprovação | Conta aprovada no grupo (CNPJ, NF-e) e credencial liberada pelo grupo/integrador | Pedir aprovação da conta |
| TikTok Shop | Sim | Depois da aprovação | Loja aprovada (CNPJ/MEI, NF-e, análise) e app revisado no Partner Center com credenciais no servidor | Pedir aprovação da loja |
| Shein | Sim | Só via parceiro | Empresa aprovada e ERP/hub parceiro homologado; sem API pública direta localizada | Pedir aprovação; parceiro é contratação à parte |
| Facebook Marketplace | Sim | Não | Nada a ligar: sem API oficial pública para o Marketplace comum; só assistido | Conta pessoal para anunciar lá |
| KaBuM | Sim | Depois do contrato | Contrato aprovado (CNPJ há pelo menos 3 meses, NF-e, estoque físico) e chave de API da loja (Mirakl) no servidor | Pedir aprovação/contrato |
| Carrefour | Sim | Depois da aprovação | Conta aprovada (CNPJ, NF-e, entrega nacional) e credencial de conexão direta/integrador no servidor | Pedir aprovação da conta |
| Enjoei | Sim | Não | Nada a ligar: sem API pública oficial de vendedor; só assistido | Conta de pessoa física para anunciar lá |

Nenhuma conta foi criada, nenhum termo aceito, nenhum plano assinado
e nenhum anúncio real publicado. Quando uma conta for ligada, o
primeiro teste do direto é sempre com **1 produto**, com revisão e
confirmação, antes de usar no dia a dia.

## Direto já implementado (segunda camada)

Para quem um dia quiser publicar direto pelo painel, o código mantém:

- **Mercado Livre oficial:** OAuth com PKCE e state de uso único,
  tokens criptografados (AES-GCM), publicar/atualizar/pausar/
  reativar/encerrar, vincular anúncio existente, categoria sugerida
  e atributos obrigatórios, webhooks de pedidos/anúncios/perguntas/
  envios com baixa/cancelamento uma única vez e sincronização de
  estoque.
- **Shopee Open Platform:** assinatura HMAC-SHA256, autorização da
  loja, tokens criptografados com renovação sob trava, publicar/
  atualizar preço e estoque, pausar/reativar/encerrar, vincular
  existente, pedidos por push assinado + reconciliação idempotente.
- **Amazon SP-API:** credenciais LWA + refresh token só em variáveis
  do servidor, access token criptografado, publicar/atualizar oferta,
  pausar por quantidade zero, encerrar, vincular por SKU e pedidos
  por reconciliação idempotente.

Sem credencial/autorização, essas áreas mostram ligação pendente e
**não travam nada**: o assistido simples continua sendo o caminho.
Nenhuma conta de vendedor foi criada, nenhum termo aceito, nenhum
plano assinado e nenhum anúncio real publicado nesta etapa.

## Segurança e limites honestos

- Segredos só em variáveis do servidor; tokens criptografados em
  repouso; nada de senha/código/chave em chat, código ou documentação.
- Link guardado é validado por domínio do canal; código de anúncio
  duplicado em outro produto é recusado.
- Popup só fecha no × (para copiar texto dentro), padrão do painel.
- Sem scraping nem automação escondida em nenhum canal.
- O que depende da mão do lojista: ter conta nos canais que exigem
  aprovação (CNPJ/NF-e na maioria dos varejistas), colar/conferir/
  enviar no site oficial, guardar o link depois e marcar vendido
  quando vender. O painel prepara tudo mastigado para isso ser
  rápido, mas não substitui a confirmação no e-commerce.

## Testes

Testes locais com banco SQLite e APIs simuladas cobrem: cada canal
assistido publicado/vendido sem duplicar, estoque insuficiente sem
baixa parcial, digital bloqueado, estoque zerado, link de domínio
errado, usado bloqueado onde o canal é só de novos, título acima do
limite, filtros por canal/situação, Mercado Livre assistido sem
ligar conta, OAuth/publicação/pedidos simulados de Shopee e Amazon
com cancelamento devolvendo uma vez, assinatura de push da Shopee e
o desenho final na tela (popup pequeno com caixinha radio de seleção única, botão
Enviar, Enviar sem seleção pedindo escolha, Enviar abrindo só o
canal marcado, copiar tudo mastigado e fotos baixáveis).

## Estado e próximos passos

Publicado no painel de produção e conferido sem login (home, painel,
script novo e API recusando sem sessão). Falta a palavra visual do
lojista no fluxo logado e o primeiro anúncio real pelo caminho
assistido. Publicação desta documentação no portfólio aguarda a
escolha dele; o projeto público sanitizado acompanha este documento.
