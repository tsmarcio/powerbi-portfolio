# Documentação de Desenvolvimento — Marcio Teles da Silva

**Analista de Sistemas Sênior · Power BI, Dados, Sistemas e Inteligência Artificial aplicada**
Rio de Janeiro, Brasil · marcio@mtsinforj.com.br · [LinkedIn](https://www.linkedin.com/in/marcio-teles-63191387/) · [GitHub](https://github.com/tsmarcio) · [MTS Informática e Consultoria](https://www.mtsinforj.com.br/) · [Portfólio](https://tsmarcio.github.io/powerbi-portfolio/) · [Linktree](https://linktr.ee/marcioteles01)

*Documento consolidado em 27 de dezembro de 2026. Reúne, de forma profissional e verificável, o que foi pesquisado, projetado, desenvolvido, testado, publicado e divulgado com apoio de inteligência artificial — em especial a partir de 22 de dezembro de 2026, quando o trabalho passou a ser conduzido de forma intensiva com o assistente Muse — somado à trajetória profissional e aos estudos que sustentam esse trabalho.*

---

## Sumário

1. [Apresentação](#1-apresentação)
2. [Como a inteligência artificial foi utilizada](#2-como-a-inteligência-artificial-foi-utilizada)
3. [Linha do tempo — de 22 a 27 de dezembro de 2026](#3-linha-do-tempo--de-22-a-27-de-dezembro-de-2026)
4. [Site e loja MTS Informática](#4-site-e-loja-mts-informática)
5. [Painel de administração da MTS](#5-painel-de-administração-da-mts)
6. [APPJUS — produto digital](#6-appjus--produto-digital)
7. [MtsCupomWeb e a integração de cupons](#7-mtscupomweb-e-a-integração-de-cupons)
8. [Conteúdo e divulgação — Instagram e Threads](#8-conteúdo-e-divulgação--instagram-e-threads)
9. [Portfólio Power BI e Linktree](#9-portfólio-power-bi-e-linktree)
10. [Estudos de dados e inteligência artificial](#10-estudos-de-dados-e-inteligência-artificial)
11. [Stack completa](#11-stack-completa)
12. [Método de trabalho](#12-método-de-trabalho)
13. [Resultados e provas](#13-resultados-e-provas)
14. [Pendências honestas e próximos passos](#14-pendências-honestas-e-próximos-passos)

---

## 1. Apresentação

Sou **Marcio Teles da Silva**, Analista de Sistemas Sênior com **mais de 17 anos de experiência** conectando negócio e tecnologia: desenvolvimento **C#/.NET**, sustentação de aplicações críticas, infraestrutura, **Business Intelligence com Power BI** e, mais recentemente, **inteligência artificial aplicada a dados e a produtos digitais**.

Minha trajetória combina três mundos que raramente aparecem juntos no mesmo profissional:

- **Operação crítica pública** — ponto focal técnico no projeto **CIVITAS**, da Prefeitura do Rio, atuando em mais de quatro sistemas integrados de operação urbana, com melhorias associadas a uma redução aproximada de **95% no tempo de indisponibilidade operacional** reportado no projeto; e desenvolvimento full stack do **SISVISA**, sistema da Vigilância Sanitária do Rio (IVISA-Rio), com dashboards de indicadores por região.
- **Empresa própria desde 2009** — a **MTS Informática e Consultoria**, que atende presencialmente, a domicílio ou remotamente com agendamento, em todo o Rio e Grande Rio e, sob consulta, em todo o Brasil: montagem e manutenção personalizada, recuperação de dados com equipamentos próprios, redes cabeadas e Wi-Fi, câmeras e suporte agendado.
- **Produto digital e IA aplicada** — o **APPJUS**, sistema de organização de caixa, empréstimos e CRM para pessoa física, vendido online; a loja e o painel de gestão da MTS, construídos sob medida; e estudos formais de Ciência de Dados e IA na PUC-Rio e no Instituto Federal.

A frase que resume meu posicionamento é a mesma que abre meu portfólio: **transformo dados operacionais em decisão — e sustento o sistema por trás deles.** Quem constrói o indicador conhece também o código, o banco de dados e a operação que geram o dado. É essa combinação que este documento comprova, frente a frente.

### O que este documento é — e o que ele não é

Este é um documento de **desenvolvimento**: ele descreve o que foi construído, como foi construído, com quais tecnologias, quais regras de negócio foram decididas, o que foi testado e o que ainda está pendente. Ele foi escrito para ser baixado, compartilhado e lido por recrutadores, clientes e parceiros.

Por responsabilidade profissional, ele **não** contém senhas, chaves, dados pessoais de clientes, nem detalhes internos de segurança. Onde algo ainda não foi testado de ponta a ponta, isso está dito explicitamente. A credibilidade de um portfólio nasce dessa honestidade: cada afirmação aqui pode ser conferida nos endereços públicos citados.

---

## 2. Como a inteligência artificial foi utilizada

A inteligência artificial, no meu trabalho, não é um enfeite de marketing nem um substituto do julgamento profissional. Ela é uma **ferramenta de execução supervisionada**: eu defino o problema, a regra de negócio, o padrão visual e a palavra final; a IA pesquisa, escreve código, produz conteúdo, testa e publica dentro desses limites. Abaixo, o papel da IA em cada tipo de atividade realizada no período documentado.

### 2.1 Pesquisa e levantamento

Antes de qualquer mudança, a IA foi usada para **inventariar o estado atual**: ler o site antigo e seus serviços, mapear repositórios, conferir registros de domínio e e-mail antes da migração (para não derrubar o e-mail corporativo), auditar o portfólio público contra o currículo e identificar inconsistências — inclusive o achado mais importante dessa fase: links públicos antigos que expunham dados identificáveis de terceiros, removidos do portfólio e sinalizados para restrição na fonte.

### 2.2 Requisitos e regra de negócio

Cada funcionalidade nasceu de uma decisão minha, registrada em linguagem simples e depois traduzida em código. Exemplos: o frete fixo por região do Brasil com prazo e folga definidos por mim; a regra de parcelamento em que recebo o valor integral, com taxas embutidas no preço exibido; as regras de cálculo de juros do APPJUS (atraso proporcional ao dia, contrato pausado congelando juros, relatório igual ao painel); e a regra de baixa de estoque dos cupons (só o comprovante emitido baixa, uma única vez, com devolução ao cancelar). A IA ajudou a **formular, confrontar cenários e documentar** essas regras — a decisão, sempre, foi minha.

### 2.3 Código e arquitetura

A IA escreveu e reorganizou código em várias frentes: a reconstrução do site da MTS em repositório próprio com publicação automática; o painel de administração completo ligado a banco de dados; a reorganização do código do APPJUS em padrão *clean code*, com otimização de desempenho; a integração do sistema de cupons ao painel; e a reconstrução do portfólio público. Em todos os casos, o código mora em **repositórios meus**, sob meu controle — independência de plataforma fechada foi um requisito desde o primeiro dia.

### 2.4 Testes e conferência em produção

Publicar não bastava: era preciso **conferir no ar**. O método incluiu testes locais de ponta a ponta (inclusive com banco simulado), verificação em produção sem login, leitura da página pública depois de cada publicação e comparação com o que eu via na minha tela — no computador, no celular e em monitor grande. Quando algo anunciado como pronto não estava visível ou estava desalinhado, o trabalho voltava, era corrigido e reconferido. Compras reais e testes de pagamento em produção fecharam o ciclo de validação da loja.

### 2.5 Conteúdo, artes e divulgação

A IA produziu **artes e legendas** para dezenas de posts e stories dos perfis da MTS e do APPJUS, sempre a partir de fotos e textos meus, com preços e informações conferidos contra o site antes de publicar. Também apoiou a redação de descrições de produtos e serviços, textos institucionais, políticas da loja, manual do usuário e treinamento do APPJUS — tudo revisado por mim antes de ir ao ar.

### 2.6 Automação de operação

Parte do ganho veio de automatizar o repetitivo: aviso de venda por e-mail a cada pedido, aviso automático para quem pediu “avise-me quando voltar”, baixa de estoque por venda aprovada, sitemap gerado a partir do banco, liberação automática de acesso após pagamento aprovado no APPJUS e relatórios imprimíveis gerados dos próprios dados da operação.

### 2.7 Auditoria e segurança

A IA foi usada para **auditar** o que já existia: auditoria completa de segurança do APPJUS (com correções aplicadas no banco e no código e verificadas depois), auditoria estimada de qualidade do site e do painel, e a auditoria do portfólio que resultou na sua reconstrução. Auditoria, aqui, significa encontrar o problema, corrigir e provar a correção — não apenas apontar.

### 2.8 O que a IA não fez

A IA não decidiu preço, não definiu regra de cálculo, não aprovou visual e não falou com cliente em meu nome sem meu roteiro. O padrão visual de tudo que é público — alinhamento, botões, enquadramento de fotos, textos ao lado dos títulos — foi definido por mim, item a item, e a palavra final sobre cada tela continua sendo minha. Esse equilíbrio é, em si, uma competência: **usar IA com velocidade sem abrir mão de controle, qualidade e responsabilidade**.

---

## 3. Linha do tempo — de 22 a 27 de dezembro de 2026

Em seis dias, o trabalho saiu de “site em plataforma de terceiros” para uma operação digital própria, com loja, painel, produto digital vendido online, conteúdo publicado e portfólio reconstruído. A tabela resume a sequência; as seções seguintes detalham cada frente.

| Data | Marco |
|---|---|
| **22/12/2026** | Início do trabalho intensivo com o Muse. Decisão de independência: sair das limitações de Wix/GPT Sites e ter tudo em repositório próprio. Migração do site da MTS para GitHub + Cloudflare, preservando o e-mail do domínio. |
| **23/12/2026** | Refinamento visual e de conteúdo do site sobre a “versão 1” aprovada: carrosséis, clientes, serviços, padrões de foto e de popup definidos por mim. |
| **25/12/2026** | Loja funcionando com Mercado Pago, frete por região e parcelamento integral; aviso de venda por e-mail. APPJUS: auditoria de segurança completa e correções, reorganização do código, pagamento e liberação, manual e treinamento. Conteúdo de Instagram produzido e publicado para MTS e APPJUS. |
| **26/12/2026** | Depoimentos do LinkedIn e do Google no site; clientes expressivos consolidados; painel otimizado; compra real confirmada na loja. APPJUS: mais conteúdo publicado e divulgação direcionada iniciada. Decisões de rollback respeitadas onde o resultado não agradou. |
| **27/12/2026** | MtsCupomWeb analisado e integrado ao painel como guia de Cupons (nota, comprovante e orçamento, com baixa de estoque). Portfólio Power BI auditado (32%) e reconstruído; Linktree em atualização como cartão de visita único, incluindo estudos e implementações de IA. Esta documentação consolidada. |

Vale registrar o ritmo: não foi um projeto único, e sim **quatro frentes em paralelo** — site/loja, painel, produto digital e divulgação — todas convergindo para o mesmo objetivo comercial: vender serviços, produtos e sistema com operação própria e mensurável.

---

## 4. Site e loja MTS Informática

**Endereço:** [www.mtsinforj.com.br](https://www.mtsinforj.com.br/)

### 4.1 O ponto de partida e a decisão de independência

O site da MTS vivia em plataformas de terceiros (Wix/GPT Sites), onde cada ajuste dependia das limitações da ferramenta. Minha decisão, no primeiro dia de trabalho, foi clara: **tudo em repositório meu, sob meu controle**, sem perder o que já funcionava — em especial o **e-mail do domínio**, que foi inventariado antes da migração (registros de correio e verificação) e preservado intacto durante todo o processo.

A arquitetura resultante é simples de manter e barata de operar:

| Camada | Tecnologia | Papel |
|---|---|---|
| Código | GitHub (repositório privado) | Fonte única da verdade; histórico completo e rollback a qualquer ponto |
| Publicação | Cloudflare Pages | Deploy automático a partir do repositório |
| Banco de dados | Cloudflare D1 | Produtos, pedidos, clientes, carrosséis, avisos e cupons |
| Pagamento | Mercado Pago Checkout Pro | Pix, cartão e boleto |
| E-mail transacional | Resend (domínio verificado) | Avisos de venda, suporte e “avise-me” |
| Domínio | Registro.br | mtsinforj.com.br, com e-mail corporativo preservado |

### 4.2 Identidade e estrutura da página

O visual segue a **“versão 1” que eu aprovei** e que é a base de tudo: um ajuste por vez, só o que foi pedido, integrando conteúdo novo ao existente em vez de substituir. A abertura apresenta “Serviços de informática — Solução? Nós temos!”, com o texto completo do atendimento: presencial, a domicílio ou remoto com agendamento; retirada de equipamentos por motoboy ou carro próprio, sem o equipamento sair com estranhos; montagem e manutenção personalizada; recuperação de dados com equipamentos próprios; redes cabeadas e Wi-Fi; suporte 24 horas agendado; todo o Rio e Grande Rio e, sob consulta, todo o Brasil.

A navegação principal reúne nove áreas em botões uniformes — Peças, Automação, CFTV, Redes, Gamer, Serviços, Sistemas, Quem somos? e Clientes — cada uma abrindo seu conteúdo próprio em popup. Clicar em um item abre o **detalhe** dele; foto não amplia em tela cheia. Esse padrão, definido por mim, vale para carrosséis, produtos, serviços e clientes.

### 4.3 Catálogo e compra

A loja vende como **pessoa física, com atendimento direto e sem intermediários**, sem expor documentos pessoais. O catálogo reúne **20 produtos** nos departamentos Desktops, Peças em geral, Monitores, Smartwatch, Audiovisual e Sistemas, incluindo produtos digitais (APPJUS vitalício, IPTV mensal, série digital) e itens físicos de informática.

Recursos da experiência de compra, todos implementados e conferidos:

- **Estoque visível e honesto**: quantidade em estoque, alerta de últimas unidades e “Esgotado” ao zerar; a quantidade escolhida trava no estoque e o servidor recusa checkout acima do disponível.
- **Até cinco fotos por produto**, sempre inteiras dentro do quadrado, sem corte e sem fundo preto nas laterais, no card e no detalhe.
- **Busca com sugestões**, tolerante a erro de digitação; produtos relacionados (“Quem viu também viu”); link direto e compartilhamento discreto dentro da foto.
- **“Avise-me quando voltar”** em produto zerado e **“Avise-me quando tiver”** em departamento vazio: o pedido cai na guia Avisos do painel, sem duplicar contato; quando o produto entra ou é reposto, quem deixou e-mail recebe aviso automático e quem deixou WhatsApp fica marcado para eu chamar pessoalmente.
- **Carrinho interligado** com a tela de quantidade, guardando os itens por 60 minutos da última alteração.
- **Endereço com CEP** preenchendo rua, bairro, cidade e UF automaticamente; aviso claro de que boleto só libera o envio após a baixa.
- **Destaques da semana** com navegação lateral e dentro do popup do produto.

### 4.4 Frete, parcelamento e pagamento

Duas regras comerciais foram definidas por mim e implementadas exatamente como decididas:

- **Frete fixo por região**, com prazo de entrega exibido junto e margem de segurança: Rio de Janeiro R$ 35, Sudeste R$ 45, Sul e Centro-Oeste R$ 55, Nordeste R$ 65 e Norte R$ 80.
- **Parcelamento integral**: eu recebo o valor cheio do produto e do frete, sem desconto de taxa. Para o cliente, a tela mostra apenas “12x de R$ X”, com taxas e juros já embutidos no cálculo — sem informação a mais para confundir a compra.

O pagamento é feito pelo **Mercado Pago Checkout Pro**. A integração foi testada em produção e validada com **compra real concluída com sucesso**. Cada venda gera aviso por e-mail para meus endereços comerciais, e o cliente confirma o pedido com um toque, com a mensagem chegando ao meu WhatsApp.

### 4.5 Confiança: depoimentos, clientes e políticas

- **Depoimentos**: 25 avaliações girando em bloco compacto — 3 recomendações do meu LinkedIn pessoal e 22 avaliações do Google com texto — com nome e cargo primeiro, estrelas douradas dentro do cartão e leitura completa em popup. Os títulos são clicáveis para as fontes originais: depoimento bom é depoimento conferível.
- **Clientes**: 48 clientes expressivos em popup próprio, ordenados como defini (primeiro os “desde”, do mais antigo ao mais recente; depois períodos encerrados, do mais recente ao mais antigo), com logos grandes, centralizadas e sem corte. Quando o atendimento foi a um profissional de uma instituição, o texto diz **“Profissional da...”** — para nunca dar a entender que atendi a empresa inteira quando atendi uma pessoa dela. Essa honestidade de redação é regra minha.
- **Políticas separadas** no rodapé: Troca e devolução, Garantia, Entrega e prazos e Privacidade, além de mapa do site clicável.
- **Selos clicáveis** que fazem algo de verdade: suporte abre formulário que cai nos meus e-mails; montagem abre as opções gamer e escritório; “Fale com a MTS” vai ao WhatsApp.

### 4.6 Bastidores que o cliente não vê, mas sente

Foto de capa ao compartilhar o link, sitemap gerado automaticamente a partir do banco (produto novo entra, alterado atualiza, excluído sai), redirecionamento para o endereço oficial, dados estruturados para buscadores, proteções do navegador, fotos pesadas comprimidas sem mudar o enquadramento e **PWA básico** — a logo da MTS como ícone de aplicativo no celular do cliente. É o tipo de acabamento que separa uma página de uma operação.

---

## 5. Painel de administração da MTS

**Endereço:** www.mtsinforj.com.br/admin (acesso restrito, com senha)

Se o site é a vitrine, o painel é a **empresa por dentro**. Ele foi construído sob medida para o meu jeito de trabalhar: enxuto, compacto, didático, com **12 itens por página** em todas as guias, guias centralizadas do mesmo tamanho e tudo ajustado à tela, no computador e no celular — sem espaço ocioso e sem rolagem horizontal.

A sessão foi pensada para segurança sem atrito: entrar pelo site sempre pede senha; atualizar a página não pede e volta exatamente de onde estava (guia, página, rolagem, filtros e até popup aberto); fechar e abrir outra aba pede login de novo; 30 minutos sem mexer encerra a sessão. Há trava temporária após tentativas repetidas de senha errada.

### 5.1 Guia a guia

| Guia | O que faz |
|---|---|
| **Produtos** | Lista, busca e filtra o catálogo; detalhe em campo único que o sistema organiza em “o que é, para quem serve, especificações e por que vale a pena”; edição de fotos no mesmo padrão dos carrosséis (ampliar, cortar e puxar para enquadrar, com nitidez); botão de estoque com totais, lista, planilha CSV e impressão; modos de visualização Linha, Quadradinho e Coluna. |
| **Novo** | Cadastro de produto novo no mesmo padrão visual e de foto. |
| **Pedidos** | Relatório estilo CRM por dia, quinzena, mês, ano ou intervalo livre; filtros por origem, pagamento e status; totais em cartões; relatório imprimível; cada pedido abre cliente, pagamento e itens completos. Baixa de estoque automática uma única vez em venda aprovada, baixa manual com motivo e devolução ao excluir pedido baixado. |
| **Carrosséis** | Quatro espaços do site editáveis um a um (principal, do meio, serviços realizados e montagens/manutenções). Cada um aceita foto, comercial ou **qualquer item do site** pelo seletor “O que vai aparecer”, puxando título, texto e foto atuais sem retrabalho. Mesmo padrão de edição e nitidez em todos. |
| **Clientes** | Duas áreas separadas numa guia só: **Clientes da loja** (banco próprio do painel, alimentado ao concluir a compra, com histórico de compras e controle de convites recorrentes) e **Clientes Expressivos** (os 48 mostrados no site, editáveis em logo, anos, serviço e ordem). Sem cadastro de conta no site: só compra concluída e cadastro manual. |
| **Avisos** | Junta os pedidos de “avise-me” e as mensagens do formulário de suporte, para ler, marcar como lido e responder — inclusive a lista de quem espera WhatsApp quando um produto volta. |
| **Relatórios** | Resumo de vendas e visitas em cartões, separando pessoas de robôs e acessos suspeitos, com origem (Google, Instagram, WhatsApp, direto), cidade, aparelho e navegador — número limpo, sem inflar audiência. |
| **Cupons** | Nota de serviço, comprovante de venda e orçamento, detalhados na seção 7. |

### 5.2 Decisões de produto dentro do painel

- **Destaques Automático ou Manual**: no automático, só entra produto com estoque e gira sozinho; no manual, eu marco os da semana e as promoções. O modo fica guardado no banco.
- **Estoque baixo por categoria**, sem expor nome de produto em aviso, e só quando a categoria está realmente baixa.
- **Descrição automática de foto** pelo nome do arquivo e pelo item escolhido, sem apagar texto que eu escrevi. IA de imagem “de verdade” nos carrosséis ficou como decisão em aberto — registrada como tal, não vendida como pronta.
- **O que foi removido**: um “Banco de imagens” e um recurso de “Foto pronta” foram criados, testados e **excluídos por minha ordem** no mesmo dia, com retorno ao estado anterior preservando produtos, pedidos e carrosséis. Saber remover o que atrapalha faz parte do método.

Uma auditoria estimada em 26/12/2026 apontou o site em 88% e o painel em 92% de maturidade — estimativa interna de trabalho, não medição oficial, registrada aqui como referência do processo de melhoria contínua.

---

## 6. APPJUS — produto digital

**Endereço:** [mtsappjus.mtsappjus.workers.dev](https://mtsappjus.mtsappjus.workers.dev/) · Também vendido na loja da MTS, departamento Sistemas

### 6.1 O produto

O **APPJUS** é um sistema de **organização de caixa, empréstimos e CRM para pessoa física**: quem empresta dinheiro de forma recorrente e informal ganha controle de clientes, contratos, vencimentos, juros, recebimentos e relatórios — em linguagem simples, pensada para o usuário comum entender sozinho, sem manual técnico.

O modelo comercial é direto: **R$ 99,00 uma única vez, uso vitalício**, sem mensalidade. O usuário comum enxerga apenas o próprio painel (Dashboard, Contratos, Relatório e Calculadora); a administração completa é restrita a mim.

### 6.2 Arquitetura

| Camada | Tecnologia |
|---|---|
| Interface | Aplicação web moderna (TypeScript), reorganizada em padrão *clean code* e otimizada para carregar leve |
| Publicação | Cloudflare Workers, com publicação automática a partir do repositório |
| Banco e autenticação | Supabase (Postgres), com isolamento de dados por usuário e regras de acesso no banco |
| Pagamento | Mercado Pago Checkout Pro (mesma conta da loja MTS) |
| E-mail | Resend, para aviso de compra e recuperação de senha |
| Proteção de acesso | Captcha, confirmação de e-mail, senha forte e segundo fator disponível |

O código vive em repositório privado meu, com documentação de arquitetura e mapa de manutenção. A reorganização do código foi feita com trava de desempenho e lição aprendida registrada: nenhuma publicação sem testar o caminho logado e o cadastro, não só a tela de entrada.

### 6.3 Regras de cálculo decididas por mim

O coração de um sistema financeiro é a regra de cálculo — e cada uma foi decidida por mim e aplicada exatamente como decidida:

- **Atraso proporcional**: cada dia de atraso soma o juros mensal dividido por 30. Exemplo da regra: juros de R$ 300 vencendo dia 10 e pago dia 15 custa R$ 350; no mês seguinte, volta ao normal.
- **Contrato pausado congela o juros**: durante a pausa não nascem vencimentos nem atraso; ao reativar, retoma de onde parou, sem cobrar o tempo parado.
- **Relatório igual ao painel**: os mesmos números, com os mesmos nomes, nos dois lugares — quitação filtrada por mês mostra só o recebido naquele mês.
- **Calculadora comum**: 200 + 10% = 220; 200 − 10% = 180, como qualquer pessoa espera.
- **Reabrir contrato** volta ao status anterior ao fechamento, e o tempo fechado não gera juros.
- **Métricas em linguagem simples**: “Juros que já entrou”, “Falta receber neste mês”, “Dinheiro na rua”, com frase explicativa e legenda de cores — o cliente novo entende sem treinamento.

No uso diário, os botões **Pagou** e **Pagou atrasado** ficam pequenos ao lado do nome do cliente: um clique registra a baixa sem duplicar, descontando parcial anterior. O nome é clicável e abre o contato completo editável.

### 6.4 Pagamento, liberação e cortesia

- Pagamento aprovado **libera o acesso automaticamente**, com uma exceção deliberada: **boleto** aprovado apenas registra e aguarda minha liberação manual após a compensação — proteção contra fraude sem travar quem paga por Pix ou cartão.
- Estorno e chargeback são registrados sem bloqueio automático, para eu decidir caso a caso.
- Existe um **código de cortesia** controlado por mim, com prazo que eu defino e posso alterar ou desligar a qualquer momento; cortesia não entra nos valores de venda. O código é divulgado apenas em conversa direta, nunca publicamente — inclusive na estratégia de teste gratuito para divulgação.
- Cada compra gera **aviso por e-mail** para mim, com assunto identificável, separado dos avisos da loja.

O fluxo foi testado com geração real de Pix e aprovação simulada, com limpeza completa dos dados de teste depois. A confirmação definitiva da liberação automática acontecerá na **primeira compra real** — registrada aqui como pendência honesta, não como fato consumado.

### 6.5 Segurança

Em 25/12/2026, pedi uma **auditoria completa de segurança** do sistema. O resultado prático: falhas graves da base antiga e uma segunda leva de pontos foram **corrigidas no banco e no código, publicadas e verificadas**; o repositório, que esteve público por um período, foi tornado privado; e as proteções de acesso foram reforçadas (senha mínima forte, captcha nas telas sensíveis, confirmação e recuperação de e-mail, segundo fator pronto para ativação, cabeçalhos de segurança e isolamento de dados entre usuários).

Os detalhes internos dessa auditoria não são publicados neste documento — por princípio. O que se publica é o compromisso: **sistema que guarda dado financeiro de cliente é tratado como sistema crítico**, com o mesmo rigor que apliquei em operação pública.

### 6.6 Manual, treinamento e apresentação

- **Manual em Word** para o usuário comum, bem explicado e com imagens de dados fictícios, disponível para baixar na tela de entrada.
- **Treinamento clicável** dentro do sistema, atualizado junto com as telas.
- **Mapa do site** público, termos e privacidade em linguagem simples (LGPD), tela de compra profissional com preço e acesso vitalício em destaque e botão de pagamento com o logotipo original do Mercado Pago, proporcional e sem desenho recriado — exigência minha de acabamento.

### 6.7 Divulgação

A divulgação foi construída como operação, não como improviso: perfil de Instagram próprio (@mts.appjus) com **30 publicações e 25 stories** com link para o sistema, foto de perfil dedicada, perfil no Threads e **interações genuínas** em páginas dos nichos de crédito e finanças — seguindo, curtindo e comentando sobre o conteúdo, sem contato em massa e sem spam, chamando para a conversa direta quem demonstra interesse. O ritmo é controlado e para imediatamente diante de qualquer aviso da plataforma. A primeira venda real é a meta imediata; colocar o sistema para rodar no Google e avaliar a conversão em aplicativo para a Play Store são os próximos passos registrados.

---

## 7. MtsCupomWeb e a integração de cupons

### 7.1 O sistema original

O **MtsCupomWeb** é um sistema que desenvolvi em **ASP.NET Core / .NET 9 com SQLite**, feito para rodar localmente: gera, salva e imprime **nota de serviço** e **cupom/comprovante de venda**, com QR Code Pix fixo e layout de impressão em A4 pensado para leitura clara do cliente.

Na análise feita em 27/12/2026, ficou claro o limite dele: sem login, sem envio ao cliente, sem PDF, sem link do cliente e com API aberta — ou seja, **não podia ir para a internet do jeito que estava**. A pergunta certa não era “como publicar isso”, e sim “onde isso rende mais”.

### 7.2 A decisão: integrar ao painel, não reviver o sistema separado

Minha escolha foi **integrar a função ao painel da loja MTS**, reaproveitando login, clientes, banco de dados e e-mail já existentes. No mesmo dia, entrou no ar a **oitava guia do painel: 🎟️ Cupons**, com três documentos:

| Documento | Uso |
|---|---|
| **📋 Orçamento** | Validade padrão de 7 dias, numeração própria, status de aprovado e conversão em nota ou comprovante mantendo o original |
| **Nota de serviço** | Registro formal do serviço prestado |
| **Comprovante de venda** | Vários itens, desconto, baixa de estoque e envio ao cliente |

Recursos implementados: numeração automática por tipo; histórico com busca e 12 itens por página; status (rascunho, emitido, enviado, pago, cancelado e aprovado no orçamento); cliente preenchido a partir dos Clientes da loja; botão **“Do estoque/site”** para montar o documento com produtos reais da loja (busca, foto, preço e estoque, com esgotado travado); envio por **WhatsApp e e-mail**; **imprimir/PDF**; e **link seguro** para o cliente abrir o documento sem login.

### 7.3 A regra de baixa de estoque

A parte mais delicada foi a regra de estoque, definida e implementada com precisão:

- Só o **comprovante emitido** baixa estoque, **uma única vez**, e só nos itens ligados ao estoque da loja; item manual não baixa.
- Rascunho, nota e orçamento **nunca** baixam; converter orçamento em comprovante baixa.
- Editar ajusta apenas a **diferença**; cancelar ou excluir **devolve** uma única vez.
- Sem estoque suficiente, a emissão é **bloqueada por inteiro** — nada de baixa parcial ou estoque negativo.
- Documento antigo, emitido antes da regra, não é mexido retroativamente; o histórico mostra o selo de estoque baixado.

Os testes locais de ponta a ponta (com banco simulado) e as conferências em produção sem login passaram; o fluxo logado completo e o e-mail real aguardam minha primeira conferência visual — pendência registrada, não escondida.

---

## 8. Conteúdo e divulgação — Instagram e Threads

Conteúdo, para mim, é **material de venda**, não enfeite de rede social. Todo o conteúdo abaixo foi produzido a partir das minhas fotos, dos meus serviços e dos preços reais do site, com artes e legendas preparadas com apoio de IA e conferidas antes de publicar.

### 8.1 Instagram da MTS — @mtsinforj

- **20 posts preparados** em 25/12/2026: 10 de venda a partir dos stories e 10 novos do trabalho (site novo, APPJUS, câmeras, rede Wi-Fi, recuperação de dados, manutenção, gamer, automação, sites/sistemas e atendimento), em formato vertical com foto inteira, sem corte.
- **20 stories** correspondentes, além de uma série anterior de stories da MTS.
- Publicação em andamento dentro do limite diário da plataforma: parte já entrou, o restante aguarda liberação, sem duplicar nada.
- Preços conferidos contra o site antes de publicar — inclusive a correção do kit Mesh para os valores atuais, com o preço antigo oculto na arte.
- Comentários positivos respondidos; avaliações do Google eu respondo pessoalmente, como sempre fiz.

### 8.2 Instagram e Threads do APPJUS — @mts.appjus

- Perfil convertido e dedicado à venda do sistema, com nome, bio de preço vitalício, link direto para o sistema e foto de perfil dourada com símbolo e nome APPJUS.
- **30 publicações no feed e 25 stories** com link, artes geradas com números fictícios — nenhum dado real de cliente em material de divulgação.
- Threads criado com bio, link e primeiras publicações.
- Divulgação ativa e controlada nos nichos de crédito e finanças, conforme a seção 6.7.

### 8.3 O que o conteúdo prova

Prova capacidade de **produzir em volume com consistência visual**: mesma identidade, foto inteira sem corte, preço certo, legenda de venda e chamada para ação — em dois perfis com públicos diferentes (serviço local e produto digital nacional), sem misturar as mensagens.

---

## 9. Portfólio Power BI e Linktree

### 9.1 A auditoria: 32%

Em 27/12/2026, pedi uma avaliação honesta do meu portfólio público no GitHub, cruzando o que estava lá com meu currículo. A nota foi **32%** — e os motivos importam mais que o número:

- Texto genérico, que poderia ser de qualquer pessoa; nenhuma prova do currículo (17+ anos, CIVITAS, SISVISA) aparecia.
- Descrições trocadas entre os projetos e imagens genéricas de banco de fotos no lugar de trabalho real.
- O problema mais grave: links públicos antigos expunham **dados identificáveis de terceiros**. Foram removidos do portfólio no ato e a restrição na fonte ficou como ação pendente minha.

### 9.2 A reconstrução

No mesmo dia, o portfólio foi reconstruído e publicado em [tsmarcio.github.io/powerbi-portfolio](https://tsmarcio.github.io/powerbi-portfolio/), com repositório público em [github.com/tsmarcio/powerbi-portfolio](https://github.com/tsmarcio/powerbi-portfolio):

- Abertura com posicionamento sênior e a frase de venda; provas em números logo de cara (17+ anos, 4+ sistemas críticos, ~95% de redução de indisponibilidade, MTS desde 2009).
- **Cases completos** de CIVITAS, SISVISA, MTS e IA — contexto, problema, atuação, resultado e tecnologias, sem expor dado de terceiro.
- Seção de **IA — estudos e implementações**, trajetória, método de trabalho, stack, formação e contato direto.
- Descrição e tópicos do repositório atualizados para ser encontrado por quem procura Power BI, DAX, SQL Server e .NET.

Na apresentação, o portfólio chegou ao máximo que o material permite sem inventar nada. O que ele ainda pode ganhar — e está registrado como próximo passo — é uma demonstração pública de dashboard com dados fictícios ou anonimizados, substituindo os links antigos removidos.

### 9.3 Linktree — o cartão de visita único

O [Linktree](https://linktr.ee/marcioteles01) é meu cartão de visita digital. Ele estava desatualizado — bio genérica, botão da empresa apontando para o site antigo e dois portfólios se sobrepondo. A atualização em curso reúne tudo num cartão só, nesta ordem: **APPJUS, site e loja MTS, portfólio Power BI, IA (estudos e cases), Instagram da MTS, Instagram do APPJUS, LinkedIn, WhatsApp da MTS, e-mail e GitHub**, com bio de Analista de Sistemas Sênior. Um link para mandar em qualquer conversa, proposta ou currículo.

---

## 10. Estudos de dados e inteligência artificial

Estudo formal sustenta a prática. Meu percurso recente, descrito com exatidão:

### 10.1 PUC-Rio — Ciência de Dados e Analytics

Estudos de pós-graduação lato sensu (360 horas, ingresso em 2023), com **disciplinas aprovadas** em Machine Learning, Analytics descritivo e preditivo, Advanced Analytics, Banco de Dados, Data Warehouse e Data Lake, Gestão e Governança de Dados, projetos/MVP de Machine Learning, Analytics e Engenharia de Dados, e sprints de Machine Learning & Analytics e Engenharia de Dados.

Registro de honestidade: há disciplinas ainda pendentes/matriculadas no histórico. Elas **não** são apresentadas como aprovadas, e a pós **não** é apresentada como concluída. O que se vende aqui é o que já foi cursado e aprovado — que já é base sólida de ML, analytics e engenharia de dados.

### 10.2 Instituto Federal — IA Aplicada a Dados Corporativos

Inscrição realizada no processo seletivo 33/2026 para a pós-graduação lato sensu em **Inteligência Artificial Aplicada a Dados Corporativos** — o próximo passo da especialização, voltado ao uso corporativo da IA: exatamente onde pretendo aplicar o que já construo em produto e operação.

### 10.3 Formação complementar

- Especialização em **Ciência de Dados e Big Data** — FAAL (2024)
- **AWS Planning a Generative AI Project**
- Tecnólogo em **Análise e Desenvolvimento de Sistemas** — Estácio/UNESA
- Certificações e cursos: HxGN dC3 Video System Administrator; Scrum Master Professional Certificate (CertiProf); Gestão de Projetos e fundamentos PMP (VEDUCA/USP); IoT e microcontroladores; Monitor IT

### 10.4 Implementação de IA além do estudo

- **Visão computacional em Python**: script de desafio técnico que extrai imagem de página web, envia para modelo de IA analisar e submete a resposta — código público no GitHub ([tsmarcio/axur_desafio_scraping](https://github.com/tsmarcio/axur_desafio_scraping)).
- **Produtos e operação com apoio de IA**: APPJUS, loja e painel da MTS, automações de e-mail, avisos, relatórios e conteúdo — desenvolvidos e evoluídos com IA supervisionada, conforme a seção 2.
- **Base de dados para IA corporativa**: modelagem, ETL, governança e indicadores (Power BI, SQL Server) — a fundação sem a qual nenhum projeto de IA se sustenta.

---

## 11. Stack completa

| Área | Tecnologias |
|---|---|
| Dados e BI | Power BI · DAX · Power Query · ETL · modelagem de dados · KPIs · SQL Server · MySQL · MariaDB · MongoDB · Cloudflare D1 · SQLite |
| Desenvolvimento | C# · .NET 6/7/9 · ASP.NET Core · Razor Pages · Web API · APIs REST · TypeScript/JavaScript · Python · PHP · HTML/CSS · Bootstrap · Entity Framework |
| Produto e publicação | Git/GitHub/GitLab · Docker · Cloudflare Pages e Workers · Supabase (Postgres/Auth) · Mercado Pago · Resend · GitHub Pages |
| Infraestrutura e sustentação | Windows Server · Active Directory · DNS · DHCP · redes LAN/Wi-Fi · VMware · storage · Zabbix · Grafana · HxGN dC3/VMS · SENTRY · CFTV · backup · troubleshooting N2/N3 |
| Cloud e gestão | Azure · AWS · CI/CD · DevOps · requisitos · backlog · incidentes · Scrum · Kanban · ITIL · PMBOK |
| IA e dados avançados | Machine Learning · Analytics preditivo · Data Warehouse/Data Lake · governança de dados · visão computacional · integração de APIs de IA · IA generativa aplicada |

---

## 12. Método de trabalho

O que foi construído em seis dias só foi possível por método. Estes são os princípios que aplico — com ou sem IA — e que qualquer cliente ou empregador pode esperar de mim:

1. **Um ajuste por vez, só o pedido.** Nada de redesenho por conta própria sobre o que já foi aprovado. Integrar conteúdo novo ao existente, não substituir.
2. **Rollback imediato quando o resultado não agrada.** Cada publicação tem ponto de retorno conhecido; voltar atrás é parte do processo, não derrota.
3. **Conferir em produção, na tela real.** Computador, celular e monitor grande; alinhamento, enquadramento e rolagem verificados antes de dizer “pronto”. Print do cliente é evidência, não opinião.
4. **Padrão visual definido e repetido.** Botões uniformes, foto inteira sem corte, popup que só fecha no X, nada de espaço vazio ou rolagem horizontal. Quando um padrão é definido “para todo o site”, ele vale para tudo e para os próximos itens.
5. **Regra de negócio decidida por quem responde pelo negócio.** Preço, frete, juros, estoque: a decisão é registrada em linguagem simples e o código obedece.
6. **Segurança e sigilo por padrão.** Repositório privado para código de produto, segredo fora do chat e do código, dado de cliente fora de material público, atendimento a profissional descrito como “Profissional da...”.
7. **Honestidade de status.** O que foi testado, o que foi só publicado e o que ainda falta são coisas diferentes — e são ditas como diferentes.
8. **Linguagem simples e didática.** Explicar sem jargão, um passo de cada vez, e só pedir ação do outro lado quando ela é indispensável.

---

## 13. Resultados e provas

| Prova | Onde conferir |
|---|---|
| Loja no ar vendendo, com compra real concluída | [mtsinforj.com.br](https://www.mtsinforj.com.br/) |
| Painel de gestão completo (8 guias, cupons com baixa de estoque) | Acesso restrito; descrito na seção 5 |
| APPJUS no ar, vendido a R$ 99 vitalício | [mtsappjus.mtsappjus.workers.dev](https://mtsappjus.mtsappjus.workers.dev/) |
| 48 clientes expressivos e 25 depoimentos conferíveis | Site da MTS, popups Clientes e Depoimentos |
| Portfólio reconstruído com cases | [tsmarcio.github.io/powerbi-portfolio](https://tsmarcio.github.io/powerbi-portfolio/) |
| Conteúdo publicado: MTS e APPJUS | @mtsinforj e @mts.appjus no Instagram |
| Código público: portfólio, cupons, visão computacional | [github.com/tsmarcio](https://github.com/tsmarcio) |
| Trajetória e recomendações | [LinkedIn](https://www.linkedin.com/in/marcio-teles-63191387/) |
| Cartão de visita único | [linktr.ee/marcioteles01](https://linktr.ee/marcioteles01) |

Em números do período: **1 site migrado e reconstruído, 1 loja com 20 produtos vendendo, 1 painel com 8 guias, 1 produto digital auditado e divulgado, 3 documentos comerciais integrados com regra de estoque, dezenas de posts e stories produzidos, 1 portfólio auditado e reconstruído** — tudo em repositórios e contas sob meu controle.

---

## 14. Pendências honestas e próximos passos

Transparência também é entregar a lista do que falta:

**Validações aguardando o mundo real**
- Primeira compra real do APPJUS para confirmar a liberação automática de ponta a ponta (o teste foi com aprovação simulada).
- Fluxo logado completo da guia Cupons e envio real de e-mail do documento, na minha primeira conferência visual.
- Envio real do “avise-me quando voltar” de ponta a ponta.

**Conteúdo e divulgação**
- Publicar os posts e stories restantes do @mtsinforj quando o limite diário da plataforma liberar.
- Colocar o APPJUS para rodar no Google; decidir sobre aplicativo na Play Store.
- Demonstração pública de dashboard Power BI com dados fictícios/anonimizados para o portfólio.

**Acabamento e decisões**
- Minha palavra visual final sobre rodapé alinhado, modo Linha de Produtos, logo flutuante/ícone e depoimentos.
- Decidir sobre IA de imagem de verdade nos carrosséis do site.
- Ideias de guias futuras do painel ainda sem decisão: serviços editáveis, cópia de segurança e cupom de desconto.
- Restringir o compartilhamento das fontes antigas (planilha e dashboard) que expunham dados de terceiros, já removidas do portfólio.
- Troca de senhas que passaram por conversa, pelo caminho seguro, e ativação do segundo fator onde já está pronto.

**Estudos**
- Concluir as disciplinas pendentes da PUC-Rio e acompanhar o processo seletivo do IFRJ para a pós em IA Aplicada a Dados Corporativos.

---

*Marcio Teles da Silva — Analista de Sistemas Sênior. Transformo dados operacionais em decisão — e sustento o sistema por trás deles.*
*Contato: marcio@mtsinforj.com.br · WhatsApp comercial da MTS: (21) 96983-7032 · [mtsinforj.com.br](https://www.mtsinforj.com.br/) · [Portfólio](https://tsmarcio.github.io/powerbi-portfolio/) · [Linktree](https://linktr.ee/marcioteles01)*
