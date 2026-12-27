# APPJUS — Sistema de Organização de Caixa, Empréstimos e CRM

## Documentação completa do produto

**Autor:** Marcio Teles da Silva
**Data:** dezembro de 2026 (estado consolidado em 27 de dezembro de 2026)
**Endereço público:** https://mtsappjus.mtsappjus.workers.dev/

> Documento independente: o que o APPJUS é, como funciona, regras do autor, construção, operação, verificações e pendências. Sem senhas, chaves, código de cortesia, dados de clientes ou detalhes internos de segurança.

**Sumário:** 1. O que é e para quem · 2. Problema que resolve · 3. Arquitetura e tecnologias · 4. Funcionalidades · 5. Regras de cálculo · 6. Modelo de venda · 7. Fluxos passo a passo · 8. Integrações · 9. Uso de IA · 10. Decisões e sigilo · 11. Segurança e privacidade · 12. Como operar · 13. Resultados e provas · 14. Pendências · 15. Links públicos

---

## 1. O que é o APPJUS e para quem ele foi feito

O **APPJUS** é um sistema web de **organização de caixa, empréstimos e CRM para pessoa física**. Foi criado para quem empresta dinheiro de forma recorrente e informal — para clientes conhecidos, com acordos mensais — e precisa controlar, sem planilha confusa e sem depender da memória, quem deve, quanto deve, quando vence, quanto de juros já entrou, o que está atrasado e quanto ainda está “na rua”.

O público é o usuário comum, não o especialista. Por isso os indicadores têm nomes diretos — “Juros que já entrou”, “Falta receber neste mês”, “Juros que entrou no ano”, “Juros desde o começo” e “Dinheiro na rua” — com frase explicativa e legenda de cores (verde, amarelo e vermelho).

Cada usuário enxerga apenas a própria base; a administração completa é restrita ao responsável. Quem já fez login começa pelo painel; quem não tem acesso cai na tela de entrada ou de compra; pagamento pendente não entra na área de uso até a liberação. O produto também é vendido na loja da MTS, departamento Sistemas.

## 2. O problema que ele resolve

Quem empresta de forma recorrente costuma controlar a operação em caderno, conversa de aplicativo, planilha improvisada ou memória. Isso quebra em pontos previsíveis: vencimento esquecido; juros “de cabeça”, com uma conta diferente a cada atraso; pagamento parcial sem registro de quanto falta e a qual vencimento pertence; falta de visão do caixa — sabe quanto emprestou, mas não quanto de juros entrou no mês, no ano ou desde o começo; histórico perdido ao pausar, fechar ou reabrir contrato; e contato do cliente disperso.

O APPJUS reúne clientes, contratos, vencimentos, recebimentos e relatórios num só lugar, com regras fixas (seção 5) e pagamento em um clique (seção 4). Não substitui a relação pessoal com o cliente: tira dela o peso da conta e da memória.

## 3. Arquitetura e tecnologias

Leve, sempre no ar e sob controle total do autor, sem plataforma fechada: código em repositório privado, publicação automática.

| Camada | Tecnologia e papel |
|---|---|
| Interface | Aplicação web moderna em TypeScript, reorganizada em padrão *clean code*, com tela de entrada leve e área logada carregando sob demanda após o login |
| Código-fonte | Repositório privado no GitHub, `tsmarcio/mts_appjus`; a versão no ar é a branch `continuidade-mts-appjus` |
| Publicação | Cloudflare Workers, com publicação automática pelo Workers Builds a partir da branch no ar |
| Banco e autenticação | Supabase (Postgres e autenticação), com isolamento de dados por usuário e regras de acesso aplicadas no próprio banco |
| Pagamento | Mercado Pago Checkout Pro, na mesma conta usada pela loja da MTS |
| E-mail | Resend, para aviso de compra; recuperação de senha pelo fluxo de autenticação |
| Proteção de acesso | Captcha Cloudflare Turnstile, confirmação de e-mail, senha forte e segundo fator disponível para o administrador |

Preço, contatos públicos e textos centrais ficam num lugar só do código; o desempenho é protegido por trava automática de tamanho do pacote inicial (o maior peso restante é a imagem do logotipo); e há mapa de manutenção documentado junto ao código. Lição de operação registrada: nenhuma publicação é pronta testando só a tela de entrada — cadastro e caminho logado são testados antes, pois foi aí que uma reorganização inicial travou a página de quem já estava dentro, exigindo retorno à versão anterior.

## 4. Funcionalidades detalhadas

**Painel principal (Dashboard).** Indicadores em linguagem simples, com frase explicativa e legenda de cores; para quem ainda não tem contrato, mostra os primeiros passos em vez de tela vazia. Entradas abrem no mês atual e “Falta receber” separa vencido de a vencer, com “Atrasado hoje” e “Próximos 30 dias”.

**Clientes e CRM.** Ficha completa e editável por cliente. O **nome é clicável** e abre a ficha — sem botão separado de “Contato”. Ao lado do nome ficam só as ações rápidas, incluindo WhatsApp.

**Contratos.** Cards compactos em duas faixas, sem rolagem horizontal no celular: valor, juros mensal, vencimento e situação (ativo, pausado, fechado, reaberto), pelas regras da seção 5.

**Pagamento em um clique.** Na lista de próximos contatos, três botões pequenos ficam ao lado do nome: **Pagou** (baixa o vencimento em aberto mais antigo, na data certa, pelo valor mensal), **Pagou atrasado** (só aparece com atraso; baixa na data do clique, já com o juros proporcional aos dias) e **Editar** (lançamento manual, para valor ou data fora do padrão). Um clique registra **sem confirmação extra e sem duplicar**; pagamento parcial anterior é descontado primeiro e o sistema completa só o que falta. Recebimentos sempre abatem o vencimento mais antigo.

**Caixa e relatórios.** O relatório mensal usa **os mesmos nomes e números do painel**. Quitação por mês mostra só o recebido naquele mês; a previsão de 30 dias é idêntica nos dois lugares, só com contratos ativos. Exigência do autor: número que muda conforme a tela destrói a confiança.

**Calculadora.** Como a comum: **200 + 10% = 220** e **200 − 10% = 180**.

**Manual e treinamento.** **Manual em Word** bem explicado, com imagens de dados fictícios e sem conteúdo administrativo, para baixar na tela de entrada; e **treinamento clicável dentro do sistema**, na base da tela. Publicação informada como feita, sem conferência visual do download ao vivo — consta nas pendências.

**Administração restrita.** O usuário comum vê só o próprio painel, contratos, relatório e calculadora. O responsável entra digitando apenas **“master”**, sem exigir formato de e-mail. Três painéis: **Números** (usuários, bases, acessos ativos, aguardando liberação, vendas, recebido total e em 30 dias, Pix/cartão/boleto e boletos aguardando liberação manual); **Usuários** (linha compacta por usuário com situação, origem, desde quando, último acesso, contratos e clientes, busca e contadores; exclusão com confirmação simples Sim/Não, só daquele usuário, preservando o histórico do meio de pagamento e protegendo a base do administrador); e **Acessos** (visitas hoje/7/30 dias, celular versus computador, cidades e origem, **sem guardar IP**, apagando visitas com mais de 90 dias). Métricas adicionais de Usuários foram preparadas localmente sem implantação confirmada.

## 5. Regras de cálculo decididas pelo autor

Cada regra foi decidida pelo autor em linguagem simples, confrontada com exemplos e só então codificada:

1. **Atraso proporcional ao dia.** Vencimento no mesmo dia de cada mês; cada dia de atraso soma o juros mensal dividido por 30. Exemplo: juros de R$ 300 vencendo dia 10 e pago dia 15 custa R$ 350. No mês seguinte volta ao normal, sem bola de neve.
2. **Contrato pausado congela o juros.** Na pausa não nascem vencimentos nem atraso; ao reativar, retoma de onde parou, sem cobrar o tempo parado.
3. **Relatório igual ao painel.** Mesmos indicadores, nomes e valores nos dois lugares; quitação por mês só com o recebido naquele mês; previsão de 30 dias só com contratos ativos.
4. **Calculadora como a comum.** 200 + 10% = 220; 200 − 10% = 180.
5. **Reabrir volta ao status anterior.** Contrato reaberto retorna à situação anterior ao fechamento, e o tempo fechado não gera juros.
6. **Recebimento abate o vencimento mais antigo**, inclusive parcial, descontado antes de completar a baixa.

Todas são explicáveis ao cliente em uma frase — num negócio de confiança, a conta precisa ser defensável na conversa.

## 6. Modelo de venda e liberação de acesso

Sem mensalidade: **R$ 99,00 uma única vez, uso vitalício**, em destaque na entrada/compra e na loja da MTS (Sistemas). Assinaturas antigas ficam só no histórico.

A compra é pelo **Mercado Pago Checkout Pro** — Pix, cartão com parcelamento ou boleto — com preço forçado no servidor, sem depender do valor que chega do navegador. O botão de pagamento usa o **logotipo azul original do Mercado Pago**, enviado pelo autor e aplicado proporcionalmente, sem desenho recriado; a palavra visual final dele sobre esse botão ainda não foi registrada.

A liberação segue regra deliberada: **pagamento aprovado libera automaticamente**; **boleto é a exceção** — mesmo aprovado, apenas registra e aguarda **liberação manual** do responsável após a compensação, proteção contra fraude que não trava quem paga por Pix ou cartão. Estorno e contestação são registrados sem bloqueio automático, para decisão caso a caso.

Existe um **código de cortesia único, escolhido e controlado pelo autor**, para teste e divulgação: ele define o prazo concedido (dias, meses, anos ou sem prazo), pode alterar ou desligar quando quiser, e a cortesia não entra nos valores de venda. O código **não é divulgado publicamente** — só em conversa direta, para quem demonstra interesse — e seu valor não consta deste documento nem de material público. Em dezembro de 2026 o autor definiu teste gratuito para divulgação e confirmou o código já cadastrado; a tela foi informada como publicada, sem teste logado ao vivo de salvar, resgatar e desligar.

Cada compra gera **aviso por e-mail ao responsável**, com assunto começando por “[APPJUS] Nova compra”, separado dos avisos da loja, para venda nova nunca passar despercebida.

## 7. Fluxos passo a passo

**Comprar e liberar.** 1) A pessoa chega pela tela pública, pela loja da MTS ou pelo link dos perfis de divulgação. 2) Vê preço único, condição vitalícia e opções de entrar, comprar e criar acesso, além de baixar o manual. 3) Cria o acesso e paga no Mercado Pago (Pix, cartão ou boleto) — ou informa o código de cortesia, se o recebeu em conversa direta. 4) Pix ou cartão aprovado libera automaticamente e a pessoa entra no próprio painel. 5) Boleto fica registrado aguardando compensação e liberação manual. 6) O responsável recebe o aviso por e-mail e acompanha em Números.

**Lançar um empréstimo.** 1) Cadastra o cliente ou abre a ficha clicando no nome. 2) Lança o contrato com valor, juros mensal e dia de vencimento. 3) O contrato entra nos cards e na lista de próximos contatos, na ordem dos vencimentos. 4) Painel e relatório passam a refletir o novo contrato na hora, com os mesmos números.

**Registrar um pagamento.** 1) Localiza o cliente na lista de próximos contatos. 2) Em dia, clica **Pagou**; com atraso, **Pagou atrasado**; fora do padrão, **Editar**. 3) A baixa desconta parcial anterior e abate o vencimento mais antigo. 4) Painel e relatório atualizam juntos, sem conta paralela.

## 8. Integrações

**Mercado Pago Checkout Pro** (mesma conta da loja, identificação própria por compra, sem alterar a configuração da loja); **Supabase** (banco e autenticação isolados por usuário, só com assinatura ativa); **Cloudflare** (hospedagem, publicação automática, Turnstile e cabeçalhos de segurança); **Resend** (aviso de compra); **WhatsApp** (atalho a partir da ficha do cliente); **Instagram/Threads** (divulgação com link); e **loja da MTS** (venda complementar, mesmo preço).

## 9. Como a inteligência artificial foi usada na implementação

A IA foi ferramenta supervisionada, não autora das decisões: o autor decide, a IA formula, confronta e codifica; publica-se, confere-se e o que não agrada volta atrás.

Atuou em cinco frentes: **código** (*clean code*, desempenho, funcionalidades); **regras** (seção 5 virando comportamento verificável); **segurança** (auditoria e correções verificadas); **conteúdo** (manual, treinamento, textos, artes e legendas, com números fictícios); e **automação** (liberação, aviso por e-mail, relatórios). Fronteiras mantidas: código em repositório do autor e nada público sem decisão e revisão dele.

## 10. Decisões, apresentação e sigilo

A apresentação pública segue **sigilo máximo**: para cliente e público, o sistema é de um **desenvolvedor autônomo**, com atendimento direto, sem nome nem dados pessoais do autor. Canais públicos, somente estes: **suporte (21) 96983-7032**, **e-mail mts.ic@hotmail.com** e **@mts.appjus** no Instagram e no Threads, clicável em todo o sistema. O telefone pessoal nunca chega ao cliente e foi removido do código e dos arquivos públicos.

Rodapé enxuto, só ícones clicáveis proporcionais (WhatsApp, telefone, Instagram, e-mail, Termos/LGPD); clicar no nome do sistema abre o mapa público, sem expor a administração. Termos e privacidade em página própria, em linguagem simples (LGPD). Entrada e compra profissionais, preço e vitalício em destaque, selos de confiança e nenhuma mudança visual sem pedido expresso. Parte foi informada como publicada sem conferência visual ao vivo.

Exceção consciente registrada em **27 de dezembro de 2026**: nessa data o autor autorizou incluir o APPJUS no seu **Linktree e portfólio pessoal**, assumindo que esse cartão liga o nome dele ao produto. A exceção vale para esse cartão; dentro do sistema e no atendimento, o sigilo permanece.

## 11. Segurança e privacidade

Em **25 de dezembro de 2026**, a pedido do autor, foi feita **auditoria completa de segurança**, em leitura e sem acessar dados de clientes. Em nível alto: falhas graves da base antiga e uma segunda leva de pontos foram **corrigidas no banco online e no código, publicadas e verificadas**; o repositório, público por um período, foi tornado **privado**, e código e estrutura passaram a ser tratados como conhecidos, por princípio; e as proteções de acesso foram reforçadas. Detalhes internos não são publicados: sistema que guarda dado financeiro de cliente é tratado como crítico.

Proteções vigentes: **senha mínima de 10 caracteres** (maiúsculas, minúsculas e dígitos); **confirmação de e-mail**; **Turnstile** em login, cadastro, recuperação e administração; **recuperação de senha por e-mail**; troca segura de senha; erros em português; isolamento entre usuários; auditoria de liberações e bloqueios; freio contra cadastro em massa; e sistema que **fecha sem login** se faltar configuração essencial. O **MFA TOTP** está pronto, pendente de ativação no celular do autor — não é proteção já ativa. Senhas que passaram por conversa devem ser trocadas pelo caminho seguro, sem valores repetidos ou guardados. Na privacidade, acessos **sem IP**, apagados após 90 dias, e material de demonstração só com **dados fictícios**.

## 12. Como operar e usar no dia a dia

**Usuário comum:** entrar, olhar o painel e trabalhar os próximos contatos — vencendo hoje e atrasado separados, pagamento em um clique, relatório conferindo com o painel; manual, treinamento e suporte público para dúvidas. **Responsável:** acompanhar avisos de compra, conferir Números, liberar boletos compensados, gerenciar usuários e controlar a cortesia. Publicação nova só é pronta após testar cadastro e caminho logado.

## 13. Resultados e provas

**Verificado** até o fechamento: sistema **no ar** no endereço público, publicado automaticamente do repositório privado; **teste de compra** em 25 de dezembro de 2026, com Pix de R$ 99 gerado e registrado como pendente sem liberar, aprovação **simulada** abrindo o acesso e limpeza completa dos dados de teste depois; **auditoria de segurança** com correções publicadas e verificadas; **divulgação como operação** — Instagram @mts.appjus com **30 publicações e 25 stories** com link para o sistema e foto de perfil dedicada, Threads com o mesmo nome e **interações genuínas** em páginas de crédito e finanças, sem contato em massa nem spam, chamando para a conversa direta quem demonstra interesse, em ritmo controlado que para diante de qualquer aviso da plataforma (primeira leva de convites em 26 de dezembro de 2026: 15 interações e 3 convites); e **manual e treinamento** produzidos com dados fictícios.

**Não verificado**, e não deve ser lido como resultado: a **primeira venda real** ainda não chegou, logo a liberação automática com pagamento real não foi confirmada de ponta a ponta. A base de seguidores é inicial. Resultado comercial é meta em andamento, não fato consumado.

## 14. Pendências honestas

1. **Primeira compra real** confirmando liberação automática e aviso por e-mail em venda verdadeira.
2. **Ativar o MFA TOTP** e concluir a troca, pelo caminho seguro, de senhas que passaram por conversa.
3. **Conferências visuais ao vivo** não registradas: download do manual, treinamento clicável, cortesia salvando/resgatando/desligando com login, botão com logotipo original e palavra visual final do autor.
4. **Colocar o sistema para rodar no Google**, ainda sem resultado.
5. **Decidir sobre aplicativo na Play Store** — pacote, ficha da loja e conta de desenvolvedor.
6. **Pontos técnicos:** permissões do fluxo de publicação no GitHub, sincronização da chave pública do captcha, auditoria de dependências na integração contínua, mascaramento/retenção de dados pessoais e peso da imagem do logotipo.
7. **Métricas adicionais** de Usuários, preparadas localmente sem implantação confirmada.

## 15. Links públicos

| Canal | Endereço |
|---|---|
| Sistema APPJUS | https://mtsappjus.mtsappjus.workers.dev/ |
| Venda na loja da MTS (Sistemas) | https://www.mtsinforj.com.br/ |
| Instagram e Threads | @mts.appjus |
| Suporte público | (21) 96983-7032 |
| E-mail público | mts.ic@hotmail.com |

---

*Dezembro de 2026, a partir do estado consolidado, registros de publicação/conferência e decisões do autor. Itens sem conferência visual ao vivo estão identificados e reunidos na seção 14.*
