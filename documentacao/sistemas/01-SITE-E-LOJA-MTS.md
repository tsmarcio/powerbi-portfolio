# Site e Loja MTS Informática e Consultoria

**Sistema:** site institucional, loja virtual e painel de administração da MTS
**Endereço público:** https://www.mtsinforj.com.br/
**Autor e responsável:** Marcio Teles da Silva
**Data:** dezembro de 2026
**Contato público:** marcio@mtsinforj.com.br · (21) 96983-7032

---

## 1. O que é e para quem

O site da MTS Informática e Consultoria é a presença digital completa da empresa de Marcio Teles da Silva, profissional de informática que atende desde 2009. Ele reúne, em um único endereço, três funções: a **vitrine institucional** dos serviços, a **loja virtual** com compra online e o **painel de administração** com que o próprio dono opera o negócio.

O público principal são pessoas físicas e pequenas empresas do Rio e do Grande Rio que precisam de manutenção, montagem de computadores, redes, CFTV, automação, recuperação de dados e suporte. Como a loja vende físicos para todo o Brasil e digitais sem frete, o alcance comercial é nacional; o presencial concentra-se no Rio e Grande Rio, com outras regiões sob consulta. Para o visitante, o site responde em segundos o que a MTS faz, quanto custa e como comprar; para o dono, concentra catálogo, pedidos, clientes, avisos e relatórios sem mensalidade de plataforma.

## 2. O problema que resolve

Antes, o site vivia em plataformas de terceiros (Wix e GPT Sites), com cada ajuste limitado pelo fornecedor. Faltavam loja com estoque, carrinho e pagamento; controle sobre código, dados e publicação; registro de pedidos e clientes; e provas de confiança — depoimentos conferíveis, clientes e políticas claras.

A decisão de dezembro de 2026 foi a de **independência**: sair das plataformas fechadas e colocar tudo em repositório próprio, sob controle do dono, sem perder o que já funcionava — em especial o e-mail corporativo do domínio, inventariado antes da migração e preservado intacto. O resultado é uma operação digital própria: o cliente compra, o pagamento é processado, o estoque baixa, o dono é avisado por e-mail e o pedido fica registrado.

## 3. Arquitetura e stack

A arquitetura é simples de manter, barata de operar e fácil de reverter: cada publicação tem histórico completo e pode voltar a um ponto anterior.

| Camada | Tecnologia | Papel |
|---|---|---|
| Código | GitHub, repositório privado `tsmarcio/mtsinfo-site`, branch `migracao-cloudflare` | Fonte única da verdade; histórico e rollback |
| Publicação | Cloudflare Pages (projeto `mtsinfo-site`) | Hospedagem e publicação automática |
| Banco de dados | Cloudflare D1 (`mtsinfo-loja`) | Produtos, pedidos, clientes, carrosséis, avisos e documentos |
| Pagamento | Mercado Pago Checkout Pro | Pix, cartão e boleto |
| E-mail transacional | Resend, domínio verificado | Avisos de venda, suporte e reposição |
| Domínio | Registro.br (`mtsinforj.com.br`) | Endereço oficial, com redirecionamento do domínio sem "www" |
| E-mail corporativo | Zoho | Caixa do domínio, preservada na migração |

Dois cuidados marcaram a migração: os registros de e-mail foram levantados antes de qualquer mudança, e a autenticação do serviço de e-mails transacionais foi adicionada sem alterar os registros do Zoho, de modo que o e-mail corporativo nunca parou. Os segredos de operação ficam no ambiente de publicação, fora do código-fonte, e o repositório é privado. A loja lê os produtos do banco, e o fechamento da compra valida preço, estoque e disponibilidade no servidor.

## 4. Funcionalidades detalhadas

### 4.1 Página inicial e serviços

A abertura traz "Serviços de informática" e "Solução? Nós temos!", com o texto do atendimento: presencial, a domicílio ou remoto, com agendamento; retirada por motoboy ou carro próprio, sem o equipamento sair com estranhos; montagem e manutenção personalizada; recuperação de dados com equipamentos próprios; redes cabeadas e Wi-Fi; suporte 24 horas agendado; Rio e Grande Rio e, sob consulta, todo o Brasil. Um chamado de empresa cinco estrelas no Google leva às avaliações.

A navegação reúne nove áreas em botões uniformes — Peças, Automação, CFTV, Redes, Gamer, Serviços, Sistemas, Quem somos? e Clientes —, cada uma em janela sobreposta (popup). Os serviços têm materiais clicáveis (Câmeras de Segurança, Soluções para Condomínio, Automação e Controle de Acesso, Reestruturação de Rack de Redes). Peças explica o que vende e como, com entrega por motoboy no Rio, Correios e marketplaces mediante consulta. O "Quem somos?" conta a trajetória desde 2009 e registra cliente desde 2008, sem total numérico que ficaria desatualizado.

### 4.2 Carrosséis

São quatro espaços editáveis pelo painel: o principal, ao lado do título; o do meio, abaixo dos destaques; e dois no rodapé, "Serviços realizados" e "Montagens e manutenções", com título acima da foto e descrição abaixo. Cada espaço aceita foto, peça comercial ou qualquer item do próprio site, reaproveitando título, texto e foto atuais. As fotos aparecem inteiras e acomodadas ao quadro, sem corte nem fundo desfocado, com setas pequenas e pausa discreta. Clicar abre o detalhe do item; foto não amplia em tela cheia.

### 4.3 Catálogo, departamentos e produto

O catálogo reúne 20 produtos nos departamentos Desktops, Peças em geral, Monitores, Smartwatch, Audiovisual e Sistemas, além de SSDs e Armazenamento. Há itens físicos (notebooks, SSDs, kits de rede mesh, cabos) e digitais, entre eles o sistema APPJUS, de valor único e vitalício no departamento Sistemas, um serviço de TV por streaming mensal e uma série digital com envio imediato.

Cada produto tem detalhe com link direto, descrição em "o que é", "para quem serve", especificações e "por que vale a pena", relacionados ("Quem viu também viu") e até cinco fotos inteiras no quadrado, sem corte nem faixas pretas. O compartilhamento é logozinha discreta na foto. Os **Destaques da semana** têm setas laterais e dentro da janela do produto, em modo automático (só com estoque) ou manual, marcado pelo dono.

### 4.4 Busca, estoque e "avise-me"

A busca sugere enquanto o cliente digita e tolera erros de digitação. O estoque é visível e honesto: quantidade disponível, "Últimas unidades" com três ou menos e "Esgotado" ao zerar. A quantidade escolhida trava no estoque, e o servidor recusa fechamento acima do disponível.

Produto zerado oferece **"Avise-me quando voltar"** e departamento vazio, **"Avise-me quando tiver"**. O pedido cai na guia Avisos do painel, sem duplicar contato. Ao repor o item ou entrar o primeiro produto do departamento, quem deixou e-mail deve receber aviso automático, e quem deixou WhatsApp fica marcado para o dono chamar. Com honestidade: esse envio foi implementado, mas **ainda não foi testado de ponta a ponta com envio real**.

### 4.5 Carrinho, endereço, frete e parcelamento

Ao adicionar um item, abre-se painel lateral com a quantidade e, para produto físico, o endereço completo, obrigatório antes do pagamento; o CEP preenche rua, bairro, cidade e estado. Produto digital usa formulário simplificado, sem frete. O carrinho é interligado à tela de quantidade, guarda os itens por 60 minutos da última alteração e pode ser limpo nas duas telas. Um aviso informa que, no boleto, o envio só ocorre após a confirmação do pagamento.

O **frete é fixo por região**, definido pelo dono, com prazo exibido e margem de segurança:

| Região | Frete | Prazo estimado |
|---|---|---|
| Rio de Janeiro | R$ 35 | 3 a 6 dias úteis |
| Sudeste | R$ 45 | 4 a 8 dias úteis |
| Sul e Centro-Oeste | R$ 55 | 6 a 11 dias úteis |
| Nordeste | R$ 65 | 8 a 15 dias úteis |
| Norte | R$ 80 | 12 a 21 dias úteis |

No **parcelamento**, o dono recebe o valor integral do produto e do frete, sem desconto de taxas: taxas e juros são embutidos no cálculo e a tela mostra apenas "12x de R$ X". Como há uma única preferência de checkout, quem paga no Pix, no boleto ou em uma vez também paga o valor assim calculado — decisão consciente e registrada do dono.

### 4.6 Pagamento

O pagamento é do **Mercado Pago Checkout Pro** (Pix, cartão e boleto), com a marca oficial no botão de fechar o pedido. A integração foi testada em produção e validada com **compra real concluída com sucesso**, confirmada pelo dono em dezembro de 2026. Cada venda gera aviso por e-mail aos endereços comerciais do dono; após pagar, o cliente confirma com um toque e a mensagem chega ao WhatsApp da MTS. A baixa de estoque de venda aprovada é automática, uma única vez, registrada no pedido.

### 4.7 Confiança: depoimentos, clientes, selos e políticas

Os **depoimentos** giram em bloco compacto, um por vez: 25 no total, sendo três recomendações do LinkedIn pessoal do dono e 22 avaliações do Google com texto. O título, "Depoimentos publicados no meu LinkedIn e no Google", tem as fontes clicáveis, levando às páginas originais. Cada cartão mostra nome e cargo primeiro, origem, estrelas douradas e texto, com leitura completa em janela própria. Depoimento bom é depoimento conferível.

Os **clientes expressivos** são 48, em janela com paginação e em faixa giratória. A ordem é do dono: primeiro os "desde" determinado ano, do mais antigo ao mais recente; depois ano único ou período encerrado, do mais recente ao mais antigo. Logos grandes, centralizadas e sem corte.

Os **selos clicáveis** fazem algo de verdade: suporte abre formulário de sugestões, dúvidas e reclamações que chega aos e-mails do dono; montagem abre as opções gamer e escritório; "Fale com a MTS" vai ao WhatsApp; o de formas de pagamento é informativo. O rodapé, em grade alinhada, traz **políticas separadas** — Troca e devolução, Garantia, Entrega e prazos e Privacidade —, **mapa do site** clicável e a frase de Walt Disney escolhida pelo dono, em tamanho pequeno no site e no painel.

### 4.8 Bastidores: PWA, sitemap e compartilhamento

A logo funciona como **ícone de aplicativo (PWA básico)** na tela inicial do celular; o **sitemap é gerado automaticamente** do banco — produto novo entra, alterado atualiza a data, excluído sai —; há redirecionamento para o endereço oficial, dados estruturados para buscadores, proteções do navegador, foto de capa ao compartilhar o link e compressão de fotos pesadas sem mudar o enquadramento.

## 5. Fluxos principais

### 5.1 Comprar

1. O cliente navega pelos departamentos, usa a busca ou clica em um destaque.
2. No detalhe, confere fotos, descrição, estoque e a parcela em 12 vezes.
3. Adiciona, escolhe a quantidade travada no estoque e pode seguir comprando; o carrinho guarda os itens por 60 minutos.
4. Para produto físico, informa o CEP, o endereço é preenchido e ele confere frete e prazo da região.
5. Fecha o pedido e paga no Mercado Pago, com Pix, cartão ou boleto.
6. Confirma com um toque pelo WhatsApp; o dono recebe aviso por e-mail, o estoque baixa uma vez e o pedido fica no painel.

### 5.2 Pedir orçamento ou suporte

1. O cliente clica no selo de suporte, no botão "Não encontrou o seu equipamento ou serviço? Entre em contato" ou em uma área de serviço.
2. No formulário, informa tipo de mensagem, nome completo, e-mail, WhatsApp, cidade, estado e o que deseja — tudo obrigatório, para a resposta ser possível.
3. A mensagem chega aos e-mails do dono e fica na guia Avisos, para leitura e resposta direta. Quem prefere conversa imediata usa o WhatsApp.

### 5.3 Pedir para ser avisado

1. Diante de produto esgotado ou departamento vazio, o cliente clica em "Avise-me quando voltar" ou "Avise-me quando tiver".
2. Deixa e-mail, WhatsApp ou ambos, sem criar conta e sem duplicar o pedido.
3. Na reposição ou na entrada do primeiro item, o sistema avisa por e-mail e marca no painel quem chamar no WhatsApp — fluxo ainda aguardando teste real, como registrado na seção 4.4.

## 6. Integrações

Serviços especializados, sem reinventá-los: **Mercado Pago** (cobrança); **Resend** (e-mails de venda, suporte e avisos); **Zoho** (e-mail corporativo); endereço a partir do CEP; **WhatsApp** (confirmação e contato); **Google** e **LinkedIn** (fontes dos depoimentos); **Instagram** @mtsinforj (divulgação); **Cloudflare** (hospedagem, banco e segredos). Cada integração tem função única e substituível.

## 7. Como a inteligência artificial foi usada

A IA atuou como **ferramenta de execução supervisionada**: o dono definiu problema, regras, padrão visual e palavra final; a IA pesquisou, codificou, produziu conteúdo, testou e publicou nesses limites. Incluiu inventariar site antigo e registros de domínio e e-mail; traduzir regras ditadas em linguagem simples em código; construir loja, painel e automações; produzir artes e legendas a partir de fotos e textos do dono; e conferir cada publicação em produção.

O que a IA **não** fez: não definiu preço, não aprovou visual, não decidiu regra comercial nem falou com cliente sem roteiro do dono. Quando um resultado não agradou, voltou-se ao estado anterior por ordem dele — inclusive removendo por completo dois recursos criados e testados no mesmo dia, um banco de imagens e um recurso de foto pronta, que atrapalhavam a operação.

## 8. Decisões e regras do dono

- **Versão 1 como base:** o visual aprovado é mantido; um ajuste por vez, só o pedido, integrando o novo ao existente em vez de substituir; rollback imediato quando ele manda.
- **Padrões visuais:** tudo enquadrado e alinhado, sem espaço vazio nem rolagem horizontal, inclusive em monitor grande; botões amarelos do mesmo tamanho, texto preto em negrito e uma palavra quando possível; clicar abre o detalhe, sem ampliar foto em tela cheia; janelas só fecham no botão de fechar, para copiar o texto dentro; foto sempre inteira, sem corte.
- **Venda como pessoa física:** rodapé e políticas identificam o vendedor pessoa física, com atendimento direto e sem intermediários, sem expor documentos pessoais.
- **"Profissional da...":** quando o atendimento foi a um profissional de uma instituição, e não à empresa inteira, o texto diz exatamente isso, caso a caso. Não inflar a relação com clientes é regra do dono.
- **Honestidade de números:** estoque real visível, visitas separando pessoas de robôs e nenhum total de clientes que ficaria defasado.

## 9. Segurança e privacidade

Em nível alto: repositório privado e segredos fora do código; painel com senha, sessão expirando após 30 minutos sem uso, novo login ao reabrir a aba e trava após senhas erradas repetidas; validação de preço, estoque e disponibilidade no servidor; pagamento em serviço especializado, sem o site tocar em dados de cartão; privacidade publicada e coleta limitada ao necessário. Sem cadastro de conta: dados do cliente ficam só no painel do dono. Detalhes internos não são publicados.

## 10. Como operar e usar

**Cliente:** navega, busca, compra e pede suporte sem criar conta, pagando no ambiente do Mercado Pago e confirmando pelo WhatsApp, no celular ou no computador, sem rolagem lateral.

**Dono:** o painel, restrito com senha, reúne oito guias do mesmo tamanho — Produtos, Novo, Pedidos, Carrosséis, Clientes, Avisos, Relatórios e Cupons —, 12 itens por página. Nele, edita produtos e fotos, acompanha pedidos com relatório imprimível, gerencia carrosséis, mantém separados clientes da loja e expressivos, responde avisos, consulta vendas e visitas e emite nota, comprovante e orçamento, sem conhecimento técnico.

## 11. Resultados e provas

Fatos verificados até dezembro de 2026: site no ar no domínio próprio, com loja, catálogo de 20 produtos e painel sobre banco de dados; pagamento testado em produção e **compra real concluída com sucesso**, confirmada pelo dono; e-mail corporativo preservado na migração; depoimentos e clientes publicados com fontes clicáveis; conteúdo do Instagram produzido e parcialmente publicado, com o restante aguardando liberação do limite diário da plataforma.

Uma auditoria interna de 26 de dezembro de 2026 estimou o site em **88%** e o painel em **92%** de maturidade. Deixando claro: é **estimativa de trabalho, não medição oficial** — termômetro de melhoria contínua, não selo externo.

## 12. Pendências honestas e próximos passos

- **Palavra visual final do dono** sobre rodapé realinhado, modo de lista de produtos do painel, logo flutuante e ícone de aplicativo e bloco de depoimentos, já entregues.
- **Teste real do "avise-me"** de ponta a ponta, ainda não exercitado com envio de verdade; o mesmo vale para o fluxo logado completo da guia de Cupons e o e-mail do documento emitido.
- **Instagram:** concluir posts e stories restantes do @mtsinforj quando o limite diário liberar.
- **Logo original da BVR Seguros** em boa qualidade, para substituir a recriação publicada, se o dono a tiver.
- **Decisões em aberto:** usar ou não IA de imagem de verdade na descrição automática de fotos dos carrosséis (hoje vem do nome do arquivo e do item); novas guias do painel sem decisão, como serviços editáveis e cópia de segurança.
- **Higiene de acesso:** troca da senha do painel recomendada como boa prática; registro opcional de autenticação de e-mail (DMARC) ainda não adicionado.
- **Aviso antigo** sobre vinculação do Mercado Pago, visto pelo dono e nunca localizado — testes e compra real indicam a integração funcionando.

Próximos passos: fechar as aprovações visuais, exercitar os fluxos não testados com casos reais e só então decidir ampliações — um ajuste por vez.

## 13. Links públicos

- Site e loja: https://www.mtsinforj.com.br/
- Instagram da MTS: https://www.instagram.com/mtsinforj/
- LinkedIn do responsável: https://www.linkedin.com/in/marcio-teles-63191387/
- Avaliações no Google: https://g.page/r/Cef_g2fkKJnZEAE/review
- E-mail: marcio@mtsinforj.com.br

---

*Documento independente, consolidado em dezembro de 2026 a partir do estado verificado do sistema, com fatos, estimativas e pendências identificados como tais.*
