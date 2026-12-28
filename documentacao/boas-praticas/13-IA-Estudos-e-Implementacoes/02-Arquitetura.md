# IA — Estudos e Implementações — Arquitetura

## Visão em camadas

A arquitetura deste conjunto se organiza em quatro camadas, sem inventar ferramenta que as fontes não citam. A primeira é o fundamento de dados: modelagem, ETL, Data Warehouse, Data Lake, governança, Power BI, DAX e SQL Server, exercitados nos trabalhos de BI e nas disciplinas aprovadas da PUC-Rio. Sem essa camada, qualquer modelo de IA aprende em cima de dado sujo e devolve decisão errada com aparência de precisão.

A segunda camada é Machine Learning e analytics: aprendizado de máquina, analytics descritivo, preditivo e avançado e projetos/MVP, conforme as disciplinas aprovadas na PUC-Rio. É a camada do método: formular o problema, preparar o dado, treinar, avaliar e explicar o resultado em linguagem que a gestão entenda.

A terceira camada reúne modelos e APIs de IA aplicados: visão computacional em Python consumindo API de IA no desafio público; leitura de placas por LPR/OCR, reconhecimento facial e analítico de vídeo na atuação com SENTRY, onde ângulo, luz e enquadramento da câmera são parte da arquitetura, não detalhe de instalação; e IA generativa aplicada a conteúdo, documentação e automação, com planejamento de projeto estudado em curso específico.

A quarta camada é a execução supervisionada: assistente de IA para pesquisa, código, testes, conteúdo, automação e auditoria, sempre sob regras do dono. É essa camada que construiu e mantém, com ele no comando, o APPJUS, a operação digital da MTS e o próprio portfólio.

## Base que sustenta as camadas

Por baixo das camadas de IA fica a engenharia de sistemas da trajetória: C#/.NET e ASP.NET Core, TypeScript e JavaScript, Python e PHP; bancos relacionais e serviços gerenciados; publicação em nuvem com segredos fora do código; pagamento online e e-mail transacional integrados. A IA entra sobre essa base, não no lugar dela. A formação acompanha a arquitetura: ADS na UNESA sustenta o desenvolvimento, a especialização da FAAL sustenta dados e Big Data, a PUC-Rio aprofunda Machine Learning e engenharia de dados com disciplinas aprovadas e outras pendentes, e o IFRJ, com a pós-graduação em IA aplicada a dados corporativos em andamento, aprofunda o uso corporativo de IA.

## Fluxo típico de uma implementação

Inventário do estado atual, regra registrada em linguagem simples, construção em repositório próprio com ponto de retorno, teste de ponta a ponta, publicação com conferência em produção, validação no mundo real e documentação do estado. No desafio de visão computacional, o fluxo é extrair a imagem, enviar ao modelo, receber a análise e submeter a resposta.

## Infraestrutura de produção

Os sistemas criados ou evoluídos com IA rodam em infraestrutura sob controle do dono: repositórios próprios no GitHub (privado para produto, público para portfólio e vitrines), Cloudflare Pages/Workers com banco D1, Supabase (Postgres) com isolamento por usuário, GitHub Pages, Mercado Pago Checkout Pro e Resend. Segredos fora do código, conferência em produção em desktop e celular e rollback como parte do fluxo de publicação.
