# Cupons, Orçamentos e o MtsCupomWeb

## Do sistema local de documentos à guia Cupons do painel MTS

**Autor:** Marcio Teles da Silva  
**Empresa:** MTS Informática e Consultoria — Rio de Janeiro  
**Data:** dezembro de 2026

Documento completo e independente sobre o sistema original **MtsCupomWeb** e a **guia Cupons** integrada ao painel de administração do site da MTS, publicada em 27 de dezembro de 2026. Não contém senhas, chaves, documentos pessoais nem dados de clientes, e distingue o que foi verificado daquilo que ainda aguarda conferência em uso real.

---

## 1. O que é e para quem

“Cupons”, aqui, não significa cupom de desconto: significa **documentos comerciais** do atendimento da MTS — **nota de serviço**, **comprovante de venda** e, na fase integrada, **orçamento**.

O projeto teve duas fases. A primeira é o **MtsCupomWeb**, sistema desenvolvido por Marcio em ASP.NET Core/.NET 9 com SQLite, para rodar localmente e gerar, salvar e imprimir nota de serviço e cupom/comprovante de venda. A segunda é a **guia Cupons no painel MTS**, que reconstrói essa função dentro do painel da loja, reaproveitando login, clientes, banco de dados, estoque e e-mail já existentes.

O usuário principal é o próprio Marcio, no atendimento diário: registrar um serviço, formalizar uma venda, montar um orçamento, enviar o documento e manter histórico consultável. O cliente final recebe o documento impresso, em PDF, por WhatsApp, por e-mail ou por link seguro, sem criar conta.

## 2. O problema que resolve

Quem atende presencialmente, a domicílio ou remotamente precisa transformar conversa e serviço em registro claro: o que foi feito, o que foi vendido, quanto custou, qual desconto foi dado e qual a validade da proposta. Sem sistema, esse registro fica espalhado em mensagens, papel e memória — difícil de reencontrar e de reenviar.

O MtsCupomWeb organizava essa emissão no computador local. Com o site e a loja da MTS no ar, surgiu a pergunta maior: como **usar e enviar esses documentos aos clientes** sem manter um segundo sistema isolado, com outro login, outro banco e outra manutenção? A resposta, decidida por Marcio em 27 de dezembro de 2026, foi integrar a função ao painel usado todos os dias.

A guia Cupons resolve quatro problemas: **emitir** os três documentos em um só lugar, com vários itens e desconto; **encontrar** qualquer documento depois, em histórico com busca e filtro; **enviar** pelos canais que o cliente usa; e **manter o estoque coerente**, baixando apenas quando a venda é formalizada em comprovante emitido.

## 3. Evolução em duas fases

### 3.1 Fase 1 — MtsCupomWeb, o sistema original

Localizado e inspecionado em 27 de dezembro de 2026, a pedido de Marcio, o MtsCupomWeb é um sistema em **ASP.NET Core Razor Pages, .NET 9, Entity Framework Core, SQLite e Bootstrap**, com CSS próprio para tela e impressão, feito para rodar **localmente** (localhost).

Na **nota de serviço**, era possível preencher número da OS, data, cliente, endereço, serviço solicitado, descrição dos serviços executados, materiais utilizados, mão de obra inclusa, valor total e observações, além de consultar serviços prontos, editar e excluir registros.

No **cupom/comprovante de venda**, montava-se um documento com número, série, datas de emissão e autorização, protocolo, produto, quantidade, unidade, valor unitário, valor total, forma de pagamento, **QR Code Pix fixo** e texto de garantia e conferência da venda. Era um comprovante de **um item** por documento.

As duas telas tinham layout responsivo e estilo de impressão em A4, com foco em leitura clara para o cliente — preocupação de acabamento mantida na fase seguinte.

As **limitações** encontradas foram decisivas: sem login, sem campo de WhatsApp ou e-mail do cliente, sem PDF, sem envio, sem link para o cliente e sem histórico do cupom fiscal. Além disso, a API de cupons (`/cupons`) era aberta. Conclusão: **do jeito que estava, não podia ir para a internet**, pois exporia a emissão de documentos sem autenticação.

### 3.2 A decisão: integrar, não reviver

Marcio perguntou que melhoria seria necessária para usar o sistema e enviar cupons aos clientes. As alternativas eram endurecer e publicar o MtsCupomWeb como sistema separado — com login, envio, link e hospedagem próprios — ou **integrar a função ao painel do site MTS**, reaproveitando login, Clientes da loja, banco D1 e e-mail via Resend já existentes.

Marcio escolheu **integrar**, definindo as entregas de envio: **imprimir/PDF, WhatsApp/e-mail e link seguro**. A decisão evita duplicar cadastro de cliente e uma segunda senha, e coloca o documento ao lado de produtos, pedidos, clientes e estoque — onde ele é usado.

### 3.3 Fase 2 — Guia Cupons no painel MTS (27/12/2026)

A integração foi publicada em 27 de dezembro de 2026 como a **oitava guia do painel** (🎟️ Cupons), ao lado de Produtos, Novo, Pedidos, Carrosséis, Clientes, Avisos e Relatórios, em três passos no mesmo dia: primeiro a base (nota e comprovante, histórico, status e envios); depois, aprovados por Marcio, o botão **“Do estoque/site”** e o **orçamento**; por fim, também aprovada por ele, a **baixa automática de estoque**.

| Documento | Finalidade | Particularidades |
|---|---|---|
| **Nota de serviço** | Registrar o serviço prestado | Vários itens e desconto; não baixa estoque |
| **Comprovante de venda** | Formalizar a venda | Vários itens e desconto; emitido, baixa o estoque dos itens ligados à loja |
| **📋 Orçamento** | Apresentar proposta antes da venda/serviço | Validade padrão de **7 dias**, numeração própria, status **aprovado**, conversão em nota ou comprovante **mantendo o original** |

Recursos da guia:

- **Vários itens e desconto** por documento, superando o limite de um item do original.
- **Numeração automática por tipo**, cada documento com sua sequência.
- **Histórico único** dos três tipos, **12 itens por página** (padrão do painel), com **busca** e **filtro por tipo**.
- **Status**: rascunho, emitido, enviado, pago e cancelado, além de aprovado no orçamento.
- **Cliente preenchido a partir dos Clientes da loja**, sem redigitar dados conhecidos.
- **Botão 📦 “Do estoque/site”**: popup com busca, foto, preço e estoque dos produtos da loja, 12 por página; esgotado travado; repetir a escolha soma a quantidade até o limite do estoque. Montar o documento assim **não baixa estoque**.
- **Envio** por WhatsApp e e-mail, **imprimir/PDF** e **link seguro** `/cupom/<token>`, aberto pelo cliente sem login.
- **Armazenamento** na tabela `cupons_documentos`, no banco D1 da loja.

### 3.4 A regra de baixa automática de estoque

É a regra mais delicada, porque mistura documento e inventário. Aprovada por Marcio, vale sem exceção:

- Só o **comprovante emitido** baixa estoque, **uma única vez**, e só nos **itens ligados ao estoque** (escolhidos pelo “Do estoque/site”).
- **Item manual**, digitado livremente, **não baixa**.
- **Rascunho, nota e orçamento nunca baixam**; **converter orçamento em comprovante** baixa, mantendo o orçamento original.
- **Editar** comprovante já baixado ajusta apenas a **diferença**; **cancelar ou excluir** devolve **uma única vez**.
- **Sem estoque suficiente**, a emissão é **bloqueada por inteiro**: sem baixa parcial, sem estoque negativo.
- Documento antigo, emitido antes da regra, **não é alterado retroativamente**.
- O histórico mostra o selo **“📦 Estoque baixado”** para conferência visual.

## 4. Arquitetura e stack

**Fase 1 — MtsCupomWeb**

| Camada | Tecnologia | Papel |
|---|---|---|
| Interface/servidor | ASP.NET Core Razor Pages (.NET 9) | Telas de nota e cupom |
| Acesso a dados | Entity Framework Core | Persistência dos registros |
| Banco | SQLite local | Arquivo local, sem servidor de banco |
| Visual | Bootstrap + CSS próprio | Tela responsiva e impressão A4 |
| No documento | QR Code Pix fixo | Facilitar o pagamento |
| Execução | Localhost | Uso no computador, fora da internet |

A estrutura segue o padrão da plataforma: `Data/`, `Migrations/`, `Models/`, `Pages/` e `wwwroot/`. Banco local, logs e pastas de compilação não vão ao repositório.

**Fase 2 — Guia Cupons integrada**

| Camada | Tecnologia | Papel |
|---|---|---|
| Código | GitHub privado do site MTS | Fonte única, histórico e retorno a versões anteriores |
| Publicação | Cloudflare Pages | Site, loja e painel no mesmo domínio |
| Banco | Cloudflare D1, tabela `cupons_documentos` | Documentos junto a produtos, pedidos e clientes |
| Acesso | Login do painel | Mesma sessão e proteções das demais guias |
| E-mail | Resend, domínio verificado | Envio do documento ao cliente |
| WhatsApp | Link `wa.me` | Abertura da conversa para envio |
| Link do cliente | `/cupom/<token>` | Documento sem login, por endereço não óbvio |

A diferença essencial não é a linguagem, é o **contexto**: antes, o documento vivia sozinho em banco local; agora vive dentro da operação, conhecendo cliente, foto, preço e estoque, e usando o e-mail já configurado no domínio.

## 5. Fluxos passo a passo

### 5.1 Emitir um comprovante de venda

1. Entrar no painel e abrir a guia **🎟️ Cupons**.
2. Criar um **comprovante de venda** e selecionar o cliente dos **Clientes da loja**.
3. Adicionar itens pelo botão **“Do estoque/site”** (produtos reais, com foto, preço e estoque) ou manualmente, para itens fora do catálogo.
4. Ajustar quantidades e desconto, conferir o total e salvar como **rascunho**, se ainda não for emitir.
5. Ao **emitir**, o sistema numera automaticamente e baixa o estoque dos itens ligados, uma única vez; sem saldo suficiente, bloqueia a emissão por inteiro.
6. Conferir o documento no histórico, com status e selo de estoque baixado quando aplicável.
7. Enviar ao cliente e acompanhar o status: enviado, pago ou cancelado (com devolução do estoque).

### 5.2 Fazer um orçamento e converter

1. Criar um **📋 Orçamento** com cliente, itens e desconto.
2. O orçamento nasce com **validade padrão de 7 dias** e **numeração própria**, e é enviado **sem baixar estoque**.
3. Com a aprovação do cliente, o status passa a **aprovado**.
4. **Converter** em nota de serviço ou comprovante de venda, **mantendo o orçamento original** no histórico.
5. Se virar comprovante emitido, vale a regra de baixa: item ligado baixa uma vez; item manual, não.

### 5.3 Enviar o documento ao cliente

1. Com o documento emitido, escolher o canal na própria guia.
2. **WhatsApp:** abre a conversa pelo link `wa.me`.
3. **E-mail:** envia pelo serviço de e-mail do domínio (Resend).
4. **Imprimir/PDF:** gera a versão para papel ou arquivo, em leitura clara.
5. **Link seguro:** compartilhar `/cupom/<token>`; o cliente abre só aquele documento, sem login e sem acesso ao painel.
6. Marcar **enviado** e, após o pagamento, **pago**, mantendo o histórico fiel ao atendimento.

## 6. Integrações

- **Clientes da loja:** cadastro do painel alimentado ao concluir compra na loja ou manualmente; preenche o documento sem redigitação. Não há conta de cliente no site.
- **Produtos e estoque:** o “Do estoque/site” lê produtos disponíveis com foto, preço e estoque; a emissão do comprovante movimenta esse estoque pela regra de baixa.
- **E-mail (Resend):** reaproveita o domínio já verificado para envio transacional, configurado sem alterar o e-mail corporativo existente.
- **WhatsApp:** envio iniciado por `wa.me`, no canal em que a MTS já atende.
- **Painel e sessão:** a guia herda login, tempo de sessão e padrão visual das demais — 12 itens por página e operação compacta no computador e no celular.
- **Banco único da loja:** documentos no mesmo D1 de produtos, pedidos e clientes, consultáveis em conjunto no futuro.

## 7. Como a inteligência artificial foi usada

A IA atuou como **execução supervisionada**, não como decisora do negócio. No **levantamento**, localizou e inspecionou o MtsCupomWeb, resumindo o que ele fazia e o que lhe faltava para ir à internet. Na **formulação**, apresentou as alternativas — reviver o sistema separado ou integrar ao painel — e o que seria reaproveitado em cada uma; a escolha foi de Marcio. Na **implementação**, construiu a guia Cupons, o botão “Do estoque/site”, o orçamento com conversão e a baixa automática, publicando cada passo com ponto de retorno conhecido. Nos **testes**, executou o fluxo local com banco simulado e as conferências em produção sem login, relatando também o que não foi testado. Na **documentação**, registrou regras, limites e pendências, incluindo este texto.

O que a IA não fez: não decidiu integrar ou reviver, não definiu a regra de estoque, não aprovou o visual e não tratou como testado o que só o uso logado real pode provar. Preço, regra e palavra final são de Marcio.

## 8. Decisões e regras de Marcio

1. **Integrar ao painel, não reviver** o sistema separado, reaproveitando login, Clientes da loja, D1 e Resend.
2. **Envio completo desde o início:** imprimir/PDF, WhatsApp, e-mail e link seguro.
3. **Três documentos, um histórico**, com filtro por tipo e numeração automática própria.
4. **Orçamento com validade padrão de 7 dias**, status aprovado e conversão mantendo o original.
5. **Documento montado com produto real**, pelo “Do estoque/site”, com esgotado travado e quantidade limitada ao saldo.
6. **Baixa só no comprovante emitido**, uma vez, só em item ligado, com bloqueio total sem saldo, ajuste por diferença e devolução ao cancelar/excluir.
7. **Padrão do painel respeitado:** 12 itens por página, operação enxuta e didática, um ajuste por vez.
8. **Atendimento como pessoa física**, sem expor documentos pessoais.

## 9. Segurança e privacidade

Em nível alto, sem detalhes internos: a guia fica **atrás do login do painel** e, sem sessão, a API recusa o acesso — corrigindo a maior fragilidade do original, cuja API aberta inviabilizava a internet. O painel encerra a sessão após período sem uso, pede senha ao entrar pelo site e ao abrir nova aba, e bloqueia temporariamente após tentativas repetidas de senha incorreta.

O **link do cliente** usa token no endereço: quem o recebe abre apenas aquele documento, sem login e sem acesso ao painel; token inválido não revela documento algum. Dados de clientes ficam no banco do painel, para preencher documentos e atender, e **não são publicados** aqui nem em divulgação. Segredos ficam no ambiente de publicação, fora do código e desta documentação. O repositório do site/painel é **privado**; público é apenas o do sistema original, sem dados de clientes.

## 10. Como operar e usar

**Uso diário (fase 2):** entrar no painel, abrir **🎟️ Cupons**, criar o documento, escolher o cliente, montar os itens — preferencialmente pelo “Do estoque/site”, para manter preço e estoque fiéis —, aplicar desconto, salvar como rascunho ou emitir, e enviar pelo canal preferido do cliente. O histórico serve para reencontrar, reenviar, converter orçamento, marcar pago ou cancelar.

Cuidados: item que deve movimentar inventário precisa entrar pelo “Do estoque/site” (item manual é só texto e valor); conferir quantidades antes de emitir, pois sem saldo a emissão é bloqueada; cancelar/excluir comprovante baixado devolve o estoque uma vez, sem ajuste manual; orçamento não reserva estoque.

**Sistema original (fase 1):** permanece como repositório público e referência histórica. Para rodar localmente, instalar o SDK do .NET 9, restaurar e executar o projeto e abrir o endereço local do README. **Não publicar na internet** sem login e sem fechar a API aberta; para uso real, o caminho oficial é a guia Cupons.

## 11. Resultados, provas e limites de teste

**Verificado:** o MtsCupomWeb foi lido e inspecionado (stack, telas, campos, impressão A4, QR Pix fixo e limitações confirmados no código e no README). A guia Cupons foi **publicada em produção** em 27 de dezembro de 2026, em três passos com ponto de retorno registrado. **Testes locais de ponta a ponta**, com banco simulado, cobriram emissão, orçamento com conversão e regras de baixa. **Conferências em produção sem login** confirmaram a guia no ar, a API **recusando acesso sem sessão** (401), **token falso retornando não encontrado** (404) e a página inicial e a loja funcionando.

**Não testado, com clareza:** o **fluxo logado completo em produção** — entrar no painel real, emitir cada documento e conferir a tela — **não foi testado** pela implementação, por não haver a senha do painel nesse ambiente; a **primeira conferência visual é de Marcio**. O **envio real de e-mail não foi testado** de ponta a ponta. Por consequência, envio real por WhatsApp, impressão/PDF e abertura do link pelo cliente, no ambiente logado, também aguardam a primeira conferência de uso real. A função está publicada e passou nos testes locais e nas barreiras de acesso; a prova final é o primeiro uso logado completo.

## 12. Pendências e próximos passos

1. **Primeira conferência visual logada** de Marcio, no computador e no celular.
2. **Teste controlado em produção:** emitir nota, comprovante e orçamento de teste, converter o orçamento e conferir numeração, status e histórico.
3. **Envio real** por e-mail e WhatsApp, abertura do link pelo lado do cliente e impressão/PDF conferida.
4. **Baixa em uso real controlado:** emitir, editar quantidade e cancelar, confirmando baixa, diferença e devolução no inventário.
5. **Decisões futuras sem definição:** guias cogitadas para o painel — serviços editáveis, cópia de segurança e **cupom de desconto** (função diferente destes documentos, não implementada) — aguardam decisão de Marcio.
6. **Destino do MtsCupomWeb:** referência pública e histórica em .NET, sem publicação na internet no estado atual.

## 13. Links públicos

- **Site e loja MTS:** https://www.mtsinforj.com.br/
- **Painel de administração (restrito, com senha):** www.mtsinforj.com.br/admin — guia 🎟️ Cupons
- **Repositório público do MtsCupomWeb:** https://github.com/tsmarcio/MtsCupomWeb
- **GitHub de Marcio Teles da Silva:** https://github.com/tsmarcio

