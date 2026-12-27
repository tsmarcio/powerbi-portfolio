# Painel Administrativo MTS

## Gestão da loja, dos pedidos, dos clientes e do conteúdo do site

**Autor:** Marcio Teles da Silva — Analista de Sistemas Sênior e responsável pela MTS Informática e Consultoria

**Data:** dezembro de 2026

**Endereço:** www.mtsinforj.com.br/admin (acesso restrito, com senha) · **Site administrado:** [www.mtsinforj.com.br](https://www.mtsinforj.com.br/)

> Documento completo e independente sobre o Painel Administrativo MTS: o que é, o problema que resolve, como foi construído, o que cada guia faz, como operar, o que já foi verificado e o que ainda está pendente. Não contém senhas, chaves, dados de clientes nem detalhes internos de segurança. Onde algo não foi testado de ponta a ponta, isso está dito.

---

## 1. O que é e para quem

O Painel Administrativo MTS é a área restrita de gestão do site e da loja da MTS Informática e Consultoria (Rio de Janeiro, desde 2009; atendimento presencial, a domicílio ou remoto com agendamento).

Se o site é a vitrine, o painel é a empresa por dentro: produtos, estoque, pedidos, carrosséis, clientes, avisos, suporte, visitas, vendas e documentos comerciais num lugar só. Foi feito para um único operador, o próprio Marcio, que vende como pessoa física, com atendimento direto. Não é sistema de prateleira: foi construído sob medida — enxuto, compacto e didático, sem espaço ocioso nem rolagem horizontal, no computador e no celular — e a palavra final sobre o visual é dele.

## 2. O problema que resolve

Antes, o site vivia em plataformas de terceiros, onde cada ajuste dependia das limitações da ferramenta. Com a loja vendendo de verdade, era preciso uma operação própria e mensurável:

- **Catálogo e estoque:** cadastrar e destacar produtos sem código; baixa automática na venda aprovada; zerados e baixos visíveis.
- **Pedidos:** vendas por período, com filtros, totais e relatório imprimível.
- **Conteúdo e clientes:** carrosséis reaproveitando itens do site; clientes da loja e expressivos sem misturar bancos.
- **Contatos e audiência:** “avise-me” e suporte num lugar só; visitas sem robôs inflando o número.

## 3. Arquitetura e stack

Arquitetura simples de manter, barata de operar e sob controle do proprietário:

| Camada | Tecnologia | Papel |
|---|---|---|
| Código | GitHub (repositório privado) | Fonte única da verdade, histórico completo e retorno a qualquer ponto |
| Publicação | Cloudflare Pages | Publicação automática; site, loja e painel no mesmo projeto |
| Banco de dados | Cloudflare D1, banco `mtsinfo-loja` | Produtos, pedidos, clientes, carrosséis, avisos, visitas e documentos |
| Pagamento | Mercado Pago Checkout Pro | Pix, cartão e boleto da loja, em alto nível |
| E-mail | Resend, domínio verificado | Avisos de venda, suporte e “avise-me” |
| Domínio e e-mail | Registro.br e serviço de e-mail do domínio | Domínio próprio, e-mail corporativo preservado na migração |

A loja lê do mesmo banco que o painel administra; o fechamento da compra valida preço, estoque e produto ativo no servidor, e o mapa do site é gerado automaticamente a partir do banco.

**Acesso e sessão.** Entrar pelo botão “Admin” do site sempre pede senha. Atualizar a página não pede e volta exatamente de onde estava — guia, página, rolagem, filtros, campos e até popup aberto. Fechar a aba e abrir outra pede login de novo. **Trinta minutos (30 min) sem mexer encerram a sessão**; mexer renova o prazo, e só atualizar não o empurra. Tentativas repetidas de senha errada geram trava temporária.

**Padrão de tela.** **12 itens por página** em todo o painel, sem espaço ocioso; guias **centralizadas e do mesmo tamanho**; **Sair pequeno e amarelo no topo direito**; busca e filtro onde fazem sentido, com visualização lembrada no navegador. Desempenho é requisito: carga recente reaproveitada, números pesados só em Relatórios e listas sem puxar fotos inteiras.

## 4. Funcionalidades, guia a guia

O painel nasceu com sete guias e ganhou em 27 de dezembro de 2026 a oitava, Cupons.

### 4.1 Produtos

Guia central do catálogo: lista com busca por nome, filtro por departamento e modos **Linha, Quadradinho e Coluna**, lembrados no navegador.

- **Detalhe em campo único:** escreve-se a descrição num campo só e o sistema a organiza para o cliente em *o que é, para quem serve, especificações e por que vale a pena*.
- **Edição de foto no padrão dos carrosséis:** até cinco fotos; **ampliar, cortar e puxar** para enquadrar no quadrado, com **nitidez**. Foto sempre **inteira, sem corte nem fundo preto nas laterais**; se a principal falhar, o cartão usa a primeira da galeria.
- **Modo Linha:** foto principal **maior no canto, inteira e editável**, sem fotinhas minúsculas; contador “x de 5” com adicionar/trocar (ordenar e retirar fica nos outros modos); **Editar, Salvar e Baixar abaixo da foto**; linha o mais compacta possível **sem perder campos**. A palavra visual final do Marcio sobre esse modo ainda não foi registrada.
- **Botão 📦 Estoque:** popup com totais (produtos, itens, valor em estoque, zerados, baixos), lista de 12 por página com filtros e busca, **baixar planilha CSV** e **imprimir** folha limpa. Espelhado na guia Relatórios.
- **Destaques da semana:** modo **Automático** (só com estoque, gira sozinho) ou **Manual** (Marcio marca semana e promoções), guardado no banco; na loja, sempre respeitando o estoque.
- **Baixa de estoque:** automática e **uma única vez** em venda aprovada, registrada no pedido; **baixa manual** com quantidade e motivo opcional, zerando sai da venda; excluir pedido baixado devolve os itens uma única vez. Estoque baixo é avisado **por categoria**, sem nome de produto, só quando a categoria está realmente baixa.

### 4.2 Novo

Cadastro de produto novo, no mesmo padrão de Produtos. Separar “Novo” de “Produtos” é clareza: cadastrar é uma tarefa, administrar o existente é outra.

### 4.3 Pedidos

Relatório em estilo CRM: períodos **Dia, Quinzena, Mensal, Anual, intervalo livre e Todos**; filtros por origem, pagamento, status, ordenação e busca; **totais em cartões**; **Imprimir relatório** formatado. Clicar num pedido abre **cliente, pagamento e itens completos**; Editar e Excluir ficam discretos na linha. A baixa automática da venda aprovada é registrada aqui.

### 4.4 Carrosséis

Administra os **quatro espaços** do site, um de cada vez: **1 Principal**, ao lado do título; **2 Do meio**, abaixo dos Destaques; **3 Serviços realizados**, no rodapé à esquerda; **4 Montagens e manutenções**, no rodapé à direita — estes dois com título acima da foto e descrição abaixo, dentro do quadrado.

Cada espaço aceita **foto, comercial/slogan ou qualquer item do site** pelo seletor “O que vai aparecer”, puxando título, texto e foto atuais sem campos repetidos; só o comercial tem textos editáveis. Adicionar/editar por popup, aparecer ou não por item, sem voltar ao início da página.

Padrão igual em todos: **ampliar, cortar e puxar para enquadrar, com nitidez**. Principal, Serviços e Montagens pegam todo o quadrado, sem faixa preta. O do meio é a exceção: **quadrado padrão visível, foto inteira sem cortar nem deformar**, pausa pequena no canto; só ocupa tudo se o Marcio ampliar. Descrição sugerida pelo nome do arquivo/item, **sem apagar texto dele**; IA de imagem segue em aberto.

### 4.5 Clientes

Guia única **👥 Clientes**, com **duas áreas separadas** — duas guias por fora confundiam a operação:

- **Clientes da loja:** banco só do painel, alimentado quando o cliente **conclui a compra**, com os dados que ele preencheu para o frete. Guarda informações, **o que já comprou** e o **controle de convites recorrentes** (quem já foi convidado, quando e quem falta convidar de novo). Sem cadastro de conta no site: só compra concluída e cadastro manual.
- **Clientes Expressivos:** os **48 clientes** mostrados no site, editáveis em logo, anos, serviço, ordem e banner, em **banco à parte que não entra no banco da loja**.

No site, popup com banner girando e ordem do Marcio: “desde” do mais antigo ao mais recente, depois períodos encerrados do mais recente ao mais antigo; logos grandes, centralizadas e sem corte. Atendimento só a um profissional é escrito **“Profissional da...”**, sem inflar a relação.

### 4.6 Avisos

Junta **“Avise-me quando voltar/tiver”**, **sem duplicar contato**, e mensagens do **suporte** do site. Na reposição, quem deixou e-mail recebe **aviso automático**; quem deixou WhatsApp fica **marcado para o Marcio chamar**. Rotina: ler, marcar como lido e responder.

### 4.7 Relatórios

**Resumo de vendas e visitas em cartões**. Visitas: **pessoas únicas** por dia/semana/mês/ano, origem (Google, Instagram, WhatsApp, direto etc.), lugar, aparelho e navegador, com popup de **Detalhes**. **Robôs e suspeitos** (ex.: rede de servidor/VPN) ficam **separados e fora das contagens de pessoas**; visitas antigas, “sem classificação antiga”, sem inventar dado. O 📦 Estoque vive aqui também.

### 4.8 Cupons (resumo)

Oitava guia, **🎟️ Cupons**, integrada em 27 de dezembro de 2026 a partir do antigo MtsCupomWeb: **orçamento, nota de serviço e comprovante de venda**, com numeração automática por tipo, histórico com busca, status, cliente preenchido dos Clientes da loja, itens do estoque real, envio por WhatsApp e e-mail, imprimir/PDF, link seguro e baixa de estoque precisa no comprovante emitido. O detalhamento completo está no **documento próprio da guia Cupons**.

## 5. Fluxos principais, passo a passo

**Cadastrar produto.** 1) Entrar com senha e abrir **Novo**. 2) Preencher nome, departamento, preço e estoque; escrever o detalhe no campo único. 3) Adicionar até cinco fotos, ampliando, cortando e puxando para enquadrar, conferindo nitidez e foto principal inteira. 4) Salvar, conferir em **Produtos** e, se for da semana, marcar nos Destaques. 5) Abrir a loja e ver o produto no ar, com estoque visível.

**Tratar pedido.** 1) Ao chegar o aviso de venda por e-mail, abrir **Pedidos**. 2) Filtrar por período, pagamento e status; ler os totais em cartões. 3) Clicar e abrir cliente, pagamento e itens; a baixa da venda aprovada já estará registrada, uma única vez. 4) Ajustar com Editar se preciso; excluir pedido baixado devolve os itens uma única vez. 5) Fechar o período com **Imprimir relatório**.

**Responder aviso.** 1) Abrir **Avisos** e ver se é “avise-me” ou suporte. 2) Em suporte, responder pelo canal que o cliente deixou. 3) Em “avise-me”, conferir se o produto voltou: e-mail recebe aviso automático; WhatsApp marcado é chamado pessoalmente. 4) Marcar como lido.

## 6. Integrações

- **Banco de dados (D1):** mesma base para painel e loja, com validação no servidor e baixa única na venda aprovada.
- **E-mail (Resend):** aviso de venda, suporte com resposta direta ao cliente e “produto voltou” para quem deixou e-mail, sem alterar o e-mail corporativo do domínio.
- **Pagamento (Mercado Pago Checkout Pro), em alto nível:** Pix, cartão e boleto; parcelamento com taxas e juros embutidos para o Marcio receber o valor integral, exibindo só “12x de R$ X”. O resultado aparece em Pedidos e na baixa de estoque.
- **Site público:** catálogo, destaques, carrosséis, clientes e mapa automático refletem o painel.

## 7. Como a inteligência artificial foi usada

A IA atuou como **execução supervisionada**: o Marcio definiu problema, regra, padrão visual e palavra final; a IA pesquisou, codificou, testou e publicou dentro desses limites.

- **Inventário antes da mudança**, preservando o e-mail corporativo na migração.
- **Regra em linguagem simples virando código:** frete por região, parcelamento integral, 12 itens por página, popup que só fecha no X, foto inteira sem corte — como decidido.
- **Construção das guias**, da sessão com restauração de estado e da edição de foto com enquadramento e nitidez.
- **Conferência em produção** após cada publicação, comparando com a tela do Marcio no computador, celular e monitor grande; o que não estava visível voltava e era reconferido. Compra real fechou a validação.
- **Auditoria estimada e documentação**, distinguindo verificado de pendente.

A IA não decidiu preço, regra de estoque nem visual, e não falou com cliente. Essa fronteira é parte do método.

## 8. Decisões e regras do Marcio

- **Compacto sem perder campos:** enxugar a tela, sim; esconder campo necessário, não.
- **Popup só fecha no X** (e nos botões internos), sem clique fora nem Esc, para copiar texto de dentro sem perdê-lo. O × é pequeno e preto, em bolinha amarela menor, em todo o site e no painel.
- **Foto inteira, sem corte:** produto inteiro no quadrado, sem fundo preto nas laterais; carrossel acomodado sem esticar, moldura ou fundo desfocado. Clicar abre o detalhe; foto não amplia em tela cheia.
- **Um ajuste por vez, só o pedido,** sobre a base aprovada; integrar o novo ao existente, não substituir; rollback imediato quando não agrada. Padrão definido “para todo o site” vale para tudo e para os próximos itens.
- **Honestidade de redação e de número:** “Profissional da...” quando foi uma pessoa da instituição; visitas sem robô inflando a conta; venda como pessoa física sem expor documento.
- **O que foi removido:** em **26 de dezembro de 2026**, **Banco de imagens** e **Foto pronta** foram criados, testados e **excluídos no mesmo dia por ordem do Marcio**, com rollback ao fim do dia anterior preservando produtos, pedidos e carrosséis. **Não recriar sem novo pedido dele.** Ficou só a edição de enquadramento dentro de Produtos e Carrosséis.

## 9. Segurança e privacidade, em nível alto

Sem detalhe explorável, os compromissos são: acesso restrito com senha, sessão com encerramento por inatividade e trava temporária após erros repetidos; segredos fora do código e de documentos, guardados no ambiente de publicação; código de produto em repositório privado sob controle do proprietário; dados de quem comprou apenas na área restrita, nunca em material público, com os clientes expressivos em banco separado; validação no servidor de preço, estoque e produto ativo; e e-mail corporativo preservado durante a migração.

## 10. Como operar, guia a guia

- **Produtos:** buscar/filtrar, editar texto e fotos, 📦 Estoque (totais/CSV/imprimir), destaques no Manual.
- **Novo:** cadastrar completo e conferir na loja.
- **Pedidos:** filtrar, ler totais, abrir o pedido, imprimir o relatório.
- **Carrosséis:** escolher o espaço, “o que vai aparecer”, enquadrar e ligar/desligar itens.
- **Clientes:** compras e convites na loja; logo/anos/serviço/ordem nos expressivos.
- **Avisos:** ler, responder, chamar marcados no WhatsApp, marcar como lido.
- **Relatórios:** vendas e visitas em cartões; Detalhes e 📦 Estoque.
- **Cupons:** conforme o documento próprio da guia.

Após qualquer mudança, **olhar o site como cliente**, no computador e no celular, antes de considerar pronto.

## 11. Resultados e provas

**Verificado:** painel no ar ligado ao banco da loja, com as oito guias; loja vendendo com pagamento funcionando e **compra real concluída com sucesso**, confirmada pelo Marcio em 26 de dezembro de 2026; catálogo com **20 produtos**, estoque visível travando a compra no limite, busca com sugestões, “avise-me” caindo em Avisos, carrinho interligado e parcelamento como “12x de R$ X”; **48 clientes expressivos** e **25 depoimentos** conferíveis no site; aviso de venda por e-mail e baixa automática registrada em Pedidos; visitas separando pessoas, robôs e suspeitos.

Uma **auditoria estimada em 26 de dezembro de 2026 apontou o painel em 92%** de maturidade (site em 88%). Deixando claro: é **estimativa interna de trabalho**, para orientar melhoria contínua — **não é medição oficial**, certificação nem nota de terceiros.

**Não verificado de ponta a ponta:** o envio real do aviso automático de “produto voltou” em fluxo completo e parte dos fluxos logados novos, que aguardam a primeira conferência visual do Marcio no uso real — incluindo o fluxo completo de Cupons e o e-mail real do documento, tratados no documento próprio da guia.

## 12. Pendências honestas e próximos passos

- **Palavra visual final** do Marcio sobre o modo Linha de Produtos, o rodapé alinhado, a logo flutuante/ícone e os depoimentos; até lá, nada disso é dado como aprovado em definitivo.
- **Conferências no uso real:** fluxo logado completo de Cupons com e-mail real e envio real do “avise-me quando voltar”.
- **IA de imagem nos carrosséis:** hoje a descrição vem do nome do arquivo e do item; a IA “de verdade” segue sem decisão.
- **Ideias de guias sem decisão:** **Serviços editáveis**, **Cópia de segurança** e **Cupom de desconto**, apresentadas em 26 de dezembro de 2026 e aguardando o Marcio decidir se, quando e como entram — nada implementado nem prometido.
- **Higiene de acesso:** troca, pelo caminho seguro, de senhas que já passaram por conversa.
- **Não recriar** Banco de imagens nem Foto pronta sem novo pedido expresso.

## 13. Links públicos

- Site e loja MTS: [https://www.mtsinforj.com.br/](https://www.mtsinforj.com.br/)
- Painel administrativo (restrito): www.mtsinforj.com.br/admin
- Portfólio e cases: [https://tsmarcio.github.io/powerbi-portfolio/](https://tsmarcio.github.io/powerbi-portfolio/)
- Cartão de visita único: [https://linktr.ee/marcioteles01](https://linktr.ee/marcioteles01)
- LinkedIn: [https://www.linkedin.com/in/marcio-teles-63191387/](https://www.linkedin.com/in/marcio-teles-63191387/)
- GitHub: [https://github.com/tsmarcio](https://github.com/tsmarcio)
- Instagram da MTS: @mtsinforj · E-mail comercial: marcio@mtsinforj.com.br

---

*Marcio Teles da Silva — Analista de Sistemas Sênior e responsável pela MTS Informática e Consultoria. Transformo dados operacionais em decisão — e sustento o sistema por trás deles.*
