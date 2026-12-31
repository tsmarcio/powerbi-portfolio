# DRIVAH — Motorista Particular

## Documentação completa do produto

**Autor:** Marcio Teles da Silva
**Data:** dezembro de 2026 (estado consolidado em 29 de dezembro de 2026)
**Endereço público:** https://drivah.emiteapps.workers.dev
**Vitrine do projeto:** https://github.com/tsmarcio/drivah-vitrine-projeto

> Documento independente: o que o DRIVAH é, como funciona, regras do autor, construção, operação, verificações e pendências. Sem senhas, chaves, dados pessoais, código-fonte ou qualquer valor, percentual ou regra numérica comercial — esses itens ficam restritos ao repositório privado do sistema.

**Sumário:** 1. O que é e para quem · 2. Problema que resolve · 3. Arquitetura e tecnologias · 4. As nove telas e as funcionalidades · 5. Regras do produto · 6. Verificação do motorista e LGPD · 7. Fluxos passo a passo · 8. Integrações · 9. Uso de IA · 10. Decisões e apresentação · 11. Segurança e privacidade · 12. Como operar · 13. Resultados e provas · 14. Pendências · 15. Links públicos

---

## 1. O que é o DRIVAH e para quem ele foi feito

O **DRIVAH - Motorista Particular** é um sistema web de **motorista particular sob demanda**. O conceito é simples e diferente do transporte por aplicativo comum: em vez de a pessoa entrar no carro de um motorista desconhecido e deixar o próprio veículo para trás, **o motorista vai até ela e dirige o carro dela até em casa**. A frase oficial do produto resume a proposta: *“Seu motorista particular sob demanda. Nós dirigimos o seu carro.”*

O posicionamento definido pelo autor é o do **motorista amigo que salva das enrascadas**: a pessoa que bebeu, que está cansada ou que simplesmente não está em condições de dirigir chama o DRIVAH, volta para casa em segurança no próprio carro e acorda no dia seguinte com o veículo já na garagem — sem precisar buscar o carro no dia seguinte, sem multa, sem risco e sem depender de favor de amigo ou familiar.

O sistema atende dois públicos ao mesmo tempo. De um lado, o **passageiro**, dono do veículo, que se cadastra, informa onde está e para onde vai, acompanha a corrida no mapa e paga pelo aplicativo. Do outro, o **motorista particular**, que se cadastra, passa por verificação de identidade e de habilitação, fica disponível quando quiser e aceita as corridas que fizerem sentido para ele. Há ainda uma área de **administração e suporte**, restrita ao responsável pelo sistema, para aprovar verificações e acompanhar a operação.

O DRIVAH é um produto independente: não é vinculado ao site nem à empresa MTS, justamente para poder ser apresentado, licenciado ou vendido como sistema próprio. A apresentação pública do projeto fica na vitrine indicada no topo deste documento, sem código-fonte, sem segredos e sem números comerciais.

## 2. O problema que ele resolve

Quem sai de carro e bebe — ou fica exausto, passa mal ou percebe que não deveria dirigir — enfrenta um dilema conhecido. Dirigir mesmo assim é risco para si, para os outros e para a carteira de habilitação. Pedir um carro de aplicativo resolve a volta, mas cria outro problema: o veículo fica estacionado na rua, no bar ou no evento, exposto, e no dia seguinte é preciso voltar para buscar, muitas vezes pagando outra corrida e perdendo tempo. Deixar o carro com um conhecido nem sempre é opção, e nem todo mundo tem quem possa buscar.

O DRIVAH resolve os dois lados de uma vez: a pessoa volta em segurança **e** o carro volta junto. Para o motorista, o sistema cria uma forma organizada de oferecer o serviço de motorista particular — com cadastro verificado, corrida registrada, rota no mapa, pagamento pelo aplicativo e histórico — em vez de depender apenas de indicação solta e combinação informal por mensagem.

Também resolve um problema de confiança, que é o coração do serviço: entregar a chave do próprio carro a outra pessoa exige saber quem é esse motorista. Por isso a verificação de habilitação e de identidade, com consentimento e registro, é parte central do produto, e não um detalhe (seção 6).

## 3. Arquitetura e tecnologias

Sistema leve, sempre no ar e sob controle total do autor, sem plataforma fechada: código em repositório privado, publicação automática e vitrine pública separada, só de apresentação.

| Camada | Tecnologia e papel |
|---|---|
| Interface | Aplicação web responsiva, pensada primeiro para o celular, com identidade visual própria em preto e amarelo e menu compacto em grade, sem rolagem, com os nomes inteiros nos botões |
| Código-fonte | Repositório privado no GitHub; a vitrine pública é um repositório separado, só com apresentação, telas e documentação sanitizada |
| Publicação | Cloudflare Workers, com publicação ligada ao repositório |
| Banco de dados | Cloudflare D1, guardando contas, veículos, corridas, verificações, ganhos e chamados de suporte |
| Mapa e rotas | Mapa real com OpenStreetMap, busca de endereço, cálculo de rota e de distância automáticos e roteamento OSRM |
| Pagamento | Mercado Pago Checkout Pro, com a chave guardada como segredo no servidor, nunca no código nem em material público |
| E-mail | Resend, para o código de validação de cadastro e de recuperação de senha |
| Aplicativo | Estrutura PWA instalável e base preparada para empacotar como APK |

A separação entre sistema real, repositório privado e vitrine pública é uma decisão de projeto: o que é comercial, interno ou sensível fica no privado; o público mostra conceito, telas, arquitetura em nível alto e boas práticas. A documentação de boas práticas do projeto é numerada de **00 a 08** — visão geral, requisitos, arquitetura, instalação e configuração, manual do usuário, testes e qualidade, segurança e privacidade, changelog e operação e suporte — e acompanha o sistema desde a primeira versão, para qualquer pessoa autorizada conseguir entender, operar e evoluir o produto sem depender da memória de quem construiu.

## 4. As nove telas e as funcionalidades detalhadas

O visual segue fielmente a imagem-modelo de **nove telas** enviada pelo autor, mantendo tudo o que já existia no sistema e mudando só a apresentação: **Inicial, Login, Cadastro, Solicitar Motorista, Painel do Cliente, Painel do Motorista, Corrida em Andamento, Pagamento e Suporte**.

As telas atuais da apresentação pública ficam na vitrine do projeto, na pasta `imagens/` — uma imagem por tela (`01-tela-inicial.svg` a `09-suporte.svg`), exibidas alinhadas em grade no README da vitrine: https://github.com/tsmarcio/drivah-vitrine-projeto/tree/main/imagens

| Tela inicial | Tela de login | Tela de cadastro |
|---|---|---|
| <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/01-tela-inicial.svg" width="260" alt="Tela inicial do DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/02-tela-de-login.svg" width="260" alt="Tela de login do DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/03-tela-de-cadastro.svg" width="260" alt="Tela de cadastro do DRIVAH"> |

| Solicitar motorista | Painel do cliente | Painel do motorista |
|---|---|---|
| <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/04-solicitar-motorista.svg" width="260" alt="Solicitar motorista no DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/05-painel-do-cliente.svg" width="260" alt="Painel do cliente do DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/06-painel-do-motorista.svg" width="260" alt="Painel do motorista do DRIVAH"> |

| Corrida em andamento | Pagamento | Suporte |
|---|---|---|
| <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/07-corrida-em-andamento.svg" width="260" alt="Corrida em andamento no DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/08-pagamento.svg" width="260" alt="Tela de pagamento do DRIVAH"> | <img src="https://raw.githubusercontent.com/tsmarcio/drivah-vitrine-projeto/main/imagens/09-suporte.svg" width="260" alt="Tela de suporte do DRIVAH"> |

**Tela inicial.** Apresenta o conceito — o motorista que dirige o seu carro — e os caminhos de entrada para passageiro e para motorista, com acesso aos termos e à política de privacidade.

**Login e cadastro.** Contas separadas de passageiro e de motorista, com senha protegida. O cadastro é validado por **código enviado por e-mail**, e o mesmo mecanismo serve para **recuperar e refazer a senha** de quem esqueceu; contas criadas antes dessa validação confirmam o e-mail no próximo acesso. É uma proteção simples e eficaz contra cadastro com e-mail de outra pessoa e contra perda definitiva de acesso.

**Solicitar motorista.** O passageiro informa o local de embarque e o destino com busca de endereço no mapa, vê a rota desenhada e a distância calculada automaticamente antes de confirmar o pedido. O veículo do passageiro fica cadastrado na conta, para o motorista saber qual carro vai dirigir.

**Painel do cliente.** Reúne os dados do passageiro, o veículo, o histórico de corridas e a área de **piloto fechado preferencial** (seção 5), onde ele chama direto um motorista de confiança.

**Painel do motorista.** Mostra a situação da verificação, o botão de ficar disponível ou indisponível, as corridas oferecidas, o histórico e os ganhos registrados no sistema. Motorista sem verificação aprovada não fica disponível e não aceita corrida.

**Corrida em andamento.** Depois do aceite, passageiro e motorista acompanham a mesma corrida, com o mapa, os endereços e o estado do atendimento, do deslocamento até a chegada ao destino. O aceite é único: uma corrida aceita por um motorista não é oferecida a outro.

**Pagamento.** O pagamento é feito pelo **Mercado Pago**, no fluxo de checkout do próprio provedor, sem o sistema guardar dados de cartão. Como alternativa operacional, existe o acerto direto confirmado pelo motorista dentro do sistema, para a corrida nunca ficar travada por um meio de pagamento.

**Suporte.** Canal de chamado dentro do próprio sistema, com registro no banco de dados, para passageiro e motorista falarem com a operação sem sair do aplicativo.

Além das nove telas, o sistema tem página pública de **fiscalização e transparência**, que explica em linguagem simples como o serviço funciona, como o motorista é verificado e quais são as pendências declaradas antes da abertura ampla ao público, e os textos de **Termos de Uso, Privacidade e Consentimento**, com aceite registrado.

## 5. Regras do produto decididas pelo autor

Cada regra foi decidida pelo autor em linguagem simples e só então codificada. Os números comerciais dessas regras — valores, percentuais e faixas — são internos e não constam deste documento nem de qualquer material público; aqui ficam os conceitos.

1. **Quem dirige é o motorista, no carro do passageiro.** O serviço não é transporte no veículo do motorista; é condução do veículo do próprio cliente até o destino que ele indicar.
2. **Só motorista verificado trabalha.** Sem verificação aprovada de habilitação e identidade, o motorista não fica disponível e não aceita corrida (seção 6).
3. **Piloto fechado preferencial.** O passageiro pode chamar direto um motorista de confiança de duas formas: informando o **código do motorista** cadastrado ou **salvando o motorista** depois de uma corrida bem-sucedida. Nesse chamado direto, a corrida aparece primeiro só para esse motorista; se ele recusar, estiver indisponível ou não responder, o pedido abre para os demais motoristas verificados, sem custo extra para o passageiro. O telefone do motorista fica oculto até o aceite. Além disso, existe o cadastro de interesse no piloto fechado, para quem quer entrar na operação inicial controlada.
4. **Motorista longe é escolha do passageiro.** Quando o motorista disponível está distante do embarque, o sistema avisa e o passageiro confirma expressamente se quer aquele motorista assim mesmo; se recusar, o pedido reabre sem custo. Ninguém é surpreendido por espera ou deslocamento que não aceitou.
5. **Pagamento registrado no sistema.** Toda corrida tem o pagamento registrado — pelo Mercado Pago ou pelo acerto direto confirmado pelo motorista — e o ganho do motorista fica lançado no painel dele. Corrida fora do registro é corrida fora do sistema.
6. **Cadastro validado por e-mail.** Passageiro e motorista confirmam o e-mail com código enviado pelo sistema, e a recuperação de senha usa o mesmo caminho.
7. **Transparência declarada.** O que ainda não está contratado ou concluído para a abertura ampla ao público — como seguro e revisão jurídica final — é declarado nos textos do sistema, e não escondido.

## 6. Verificação do motorista e LGPD

Entregar o carro a um desconhecido exige confiança comprovável. Por isso o autor determinou amarrar a entrada do motorista à **LGPD** e à verificação real de quem ele é.

Para ficar disponível, o motorista precisa ter a **verificação aprovada**, que reúne: dados e foto da **CNH** (número, categoria e validade), **leitura facial pela câmera** com prova de vida guiada — para confirmar que é a própria pessoa, ao vivo, e não uma foto de outra — e **consentimento biométrico expresso**, registrado nos termos da LGPD para dado pessoal sensível. Os documentos ficam guardados de forma privada, com registro de integridade e trilha de auditoria de quem aprovou, quando e com base em quê. A aprovação é feita na área de administração, restrita ao responsável.

É importante registrar com honestidade o estágio atual: hoje a conferência é **manual e declarada** — uma pessoa responsável confere os documentos e a leitura facial e aprova ou recusa. **Ainda não há provedor oficial de identidade contratado** para confirmação automática da CNH junto às bases oficiais nem para comparação facial certificada; a camada do sistema já está preparada para ligar um provedor desse tipo quando a operação abrir ao público. Apresentar a verificação como automática ou oficial antes disso seria inflar o produto, e o autor não autoriza esse tipo de exagero em nenhum material.

Os textos de Termos, Privacidade e Consentimento explicam, em linguagem simples, quais dados são coletados, para quê, e como o titular pode exercer seus direitos. Itens jurídicos de abertura ampla — como dados formais do controlador, encarregado de dados e revisão por advogado — estão mapeados como pendência consciente do autor para a fase de abertura ao público (seção 14), sem travar o piloto fechado.

## 7. Fluxos passo a passo

**Passageiro chamando um motorista.** 1) Cria a conta e valida o e-mail com o código recebido. 2) Cadastra o veículo. 3) Na tela de solicitar, informa onde está e para onde vai, confere a rota e a distância no mapa e confirma. 4) Um motorista verificado aceita — ou o motorista preferencial, no piloto fechado — e a corrida passa a ser acompanhada na tela de corrida em andamento. 5) O motorista chega, dirige o carro do passageiro até o destino e a corrida é encerrada. 6) O pagamento é feito pelo Mercado Pago ou confirmado no acerto direto, e a corrida fica no histórico dos dois lados. 7) Se gostou do atendimento, o passageiro salva o motorista para chamar direto na próxima vez.

**Motorista entrando para trabalhar.** 1) Cria a conta de motorista e valida o e-mail. 2) Envia os dados e a foto da CNH, faz a leitura facial com prova de vida e registra o consentimento biométrico. 3) Aguarda a conferência e a aprovação na administração. 4) Aprovado, fica disponível pelo painel e passa a receber ofertas de corrida. 5) Ao aceitar, desloca-se até o passageiro, dirige o veículo dele até o destino e confirma a conclusão. 6) O ganho fica registrado no painel, junto do histórico de corridas.

**Recuperar o acesso.** 1) Na tela de entrada, a pessoa pede a recuperação. 2) Recebe o código por e-mail. 3) Informa o código e define a nova senha, sem depender de suporte manual.

## 8. Integrações

**OpenStreetMap e OSRM** (mapa real, busca de endereço, rota e distância automáticas, sem custo de licença de mapa); **Mercado Pago Checkout Pro** (pagamento pelo provedor, com segredo guardado no servidor); **Resend** (envio do código de validação de cadastro e de recuperação de senha); **Cloudflare Workers e D1** (hospedagem e banco de dados, com publicação ligada ao repositório privado); **GitHub** (código privado do sistema e vitrine pública separada); e **PWA/Capacitor** (instalação no celular e caminho preparado para o aplicativo Android).

## 9. Como a inteligência artificial foi usada na implementação

A IA foi ferramenta supervisionada, não autora das decisões: o autor define o conceito, as regras e o visual a partir da imagem-modelo das nove telas; a IA formula, confronta, codifica, publica e confere; o que não agrada volta atrás.

Atuou em cinco frentes: **código** (telas, contas, corridas entre aparelhos, mapa, pagamento e verificação); **regras** (piloto fechado preferencial, motorista longe com confirmação do passageiro e pagamento registrado virando comportamento verificável); **segurança e privacidade** (consentimento biométrico, documentos privados, trilha de auditoria e textos de LGPD em linguagem simples); **documentação** (as nove boas práticas numeradas de 00 a 08, a página de fiscalização e esta documentação); e **apresentação** (vitrine pública sanitizada, sem código, sem segredo e sem número comercial). Fronteiras mantidas: código e números só no repositório privado, e nada público sem decisão e revisão do autor.

## 10. Decisões e apresentação

O DRIVAH nasceu como produto independente e assim se apresenta: endereço próprio e genérico, sem vínculo com o site ou com a empresa MTS, para poder ser vendido ou licenciado como sistema. A identidade visual é a da imagem-modelo do autor — preto e amarelo, menu compacto em grade sem rolagem em celular e tablet, nomes inteiros nos botões — aplicada sobre o sistema que já funcionava, sem remover funções existentes. Mudança visual, aqui, é camada sobre o que existe, nunca recomeço.

A apresentação pública segue uma regra rígida do autor: **vitrine sem valores**. Conceito, telas, arquitetura em nível alto, funcionalidades e boas práticas podem ser mostrados; valores, percentuais, regras numéricas comerciais, código-fonte, chaves e dados pessoais, nunca. É o que permite divulgar o projeto para parceiros, investidores ou recrutadores sem entregar o negócio junto.

O posicionamento de divulgação também é decisão do autor: o DRIVAH é apresentado como a revolução dos aplicativos de motorista — o motorista amigo que salva das enrascadas e deixa o veículo em casa no dia seguinte — e não como “mais um aplicativo de corrida”.

## 11. Segurança e privacidade

Contas de passageiro e de motorista têm senha protegida e validação de e-mail por código; a recuperação de senha usa o mesmo mecanismo, sem atalho manual. Documentos de verificação e dados biométricos são tratados como o que são — dado pessoal sensível — com consentimento expresso registrado, guarda privada, registro de integridade e trilha de auditoria das aprovações. O telefone do motorista fica oculto até o aceite da corrida. Segredos de integração, como a chave do meio de pagamento e a do serviço de e-mail, vivem apenas como segredos do servidor: nunca no código, nunca no repositório público e nunca em conversa.

A área de administração é restrita ao responsável e concentra a aprovação de verificações e o acompanhamento da operação. Detalhes internos de segurança não são publicados: sistema que guarda documento e biometria de motorista é tratado como crítico, e a conferência manual atual é declarada como manual, sem provedor oficial contratado, até que isso mude de fato.

## 12. Como operar no dia a dia

**Passageiro:** entrar, solicitar com rota conferida no mapa — ou chamar direto o motorista salvo ou pelo código dele — acompanhar a corrida e pagar pelo aplicativo. **Motorista:** manter a verificação em dia, ficar disponível quando quiser trabalhar, aceitar as corridas que fizerem sentido e acompanhar os ganhos no painel. **Responsável pela operação:** conferir e aprovar verificações, acompanhar corridas e chamados de suporte, cuidar dos cadastros de interesse do piloto fechado e só abrir a operação ampla depois de fechar as pendências da seção 14. Publicação nova só é considerada pronta depois de testar o fluxo completo — cadastro, validação por e-mail, corrida entre aparelhos e pagamento — e não apenas a tela inicial.

## 13. Resultados e provas

**Verificado** até o fechamento deste documento: sistema **no ar** no endereço público, com as nove telas na identidade visual do autor e menu compacto sem rolagem; **fluxo completo testado em produção** com contas de teste — cadastro, solicitação com mapa e rota reais, aceite único entre aparelhos, corrida acompanhada e pagamento confirmado; **pagamento Mercado Pago ativado**, com preferência real criada em teste, sem compra de verdade; **verificação de motorista funcionando** no modelo manual declarado, com CNH, leitura facial, consentimento biométrico e aprovação na administração, e motorista não verificado impedido de ficar disponível; **piloto fechado preferencial** por código do motorista e por motorista salvo, com abertura para os demais quando o preferencial não responde; **código por e-mail** validando cadastro e servindo à recuperação de senha, com envio ativado; e **vitrine pública** no GitHub com apresentação, telas e boas práticas sanitizadas, conferida sem valores nem segredos.

**Não verificado**, e não deve ser lido como resultado: a **primeira corrida paga de verdade**, que confirma o retorno automático do meio de pagamento de ponta a ponta, ainda não aconteceu; o teste no aparelho do autor e a palavra visual final dele sobre a camada visual ainda estão pendentes; e não há base de usuários nem operação aberta ao público — o estágio é de piloto fechado, não de lançamento.

## 14. Pendências honestas

1. **Primeira corrida paga real**, confirmando o retorno automático do Mercado Pago e o registro completo do pagamento.
2. **Contratar seguro** da operação antes da abertura ampla ao público; hoje ele é componente previsto do modelo, ainda sem apólice, e isso é declarado nos textos do sistema.
3. **Provedor oficial de identidade**, para confirmação automática de CNH e comparação facial certificada, substituindo a conferência manual declarada.
4. **Fechamento jurídico de abertura**: dados formais do controlador, encarregado de dados (DPO) e revisão dos textos por advogado — decisão consciente do autor de fazer na fase de abertura, sem travar o piloto.
5. **Repasse operacional ao motorista** e **painel administrativo de suporte** completos para a operação diária.
6. **Aplicativo Android (APK)**, a partir da estrutura já preparada, e teste final no aparelho com a palavra visual do autor.
7. **Domínio próprio**, avaliado e adiado pelo autor enquanto o endereço atual atende ao piloto.

## 15. Links públicos

| Canal | Endereço |
|---|---|
| Sistema DRIVAH | https://drivah.emiteapps.workers.dev |
| Vitrine do projeto no GitHub | https://github.com/tsmarcio/drivah-vitrine-projeto |
| Portfólio do autor | https://tsmarcio.github.io/powerbi-portfolio/ |
| GitHub do autor | https://github.com/tsmarcio |

---

*Dezembro de 2026, a partir do estado consolidado, registros de publicação e teste e decisões do autor. Itens sem conferência ao vivo estão identificados e reunidos na seção 14. Nenhum valor, percentual ou regra numérica comercial consta deste documento.*
