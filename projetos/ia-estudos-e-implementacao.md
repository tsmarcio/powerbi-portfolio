# IA — estudos, cases e implementações

Inteligência artificial, para mim, não é moda: é ferramenta de trabalho aplicada a dado, sistema e operação. Abaixo, o que estudo e o que já implementei.

## Estudos

### PUC-Rio — Ciência de Dados e Analytics
Estudos de pós-graduação lato sensu (360h, ingresso em 2023), com disciplinas aprovadas em:

- **Machine Learning** e Projeto/MVP em Machine Learning/Analytics
- **Analytics — Descriptive and Predictive** e **Advanced Analytics**
- **Banco de Dados**, **Data Warehouse e Data Lake**
- **Gestão e Governança de Dados**
- Projeto/MVP em Engenharia de Dados
- Sprints de Machine Learning & Analytics e de Engenharia de Dados

### Pós-graduação em IA Aplicada a Dados Corporativos — IFRJ
Pós-graduação lato sensu em andamento, voltada ao uso corporativo de IA sobre dados de negócio.

### Formação complementar
- Especialização em **Ciência de Dados e Big Data** — FAAL (2024)
- **AWS Planning a Generative AI Project**
- Tecnólogo em **Análise e Desenvolvimento de Sistemas** — Estácio/UNESA

## Implementações e cases

### Visão computacional e APIs de IA (Python)
Script em Python desenvolvido para desafio técnico, com foco em **visão computacional e integração de APIs**: extrai imagem de página web, envia para um modelo de IA analisar e submete a resposta do modelo. Código público no GitHub: [tsmarcio/axur_desafio_scraping](https://github.com/tsmarcio/axur_desafio_scraping)

### APPJUS — produto digital completo
Sistema de organização de caixa, empréstimos e CRM para pessoa física, vendido online, com pagamento, liberação automática, painel administrativo, métricas e divulgação própria. Desenvolvimento e evolução contínuos com apoio de IA, mantendo regra de negócio, segurança e cálculo sob meu controle.

### MTS — operação digital com automação
Site e loja próprios com catálogo, compra online, painel de gestão, cupons/orçamentos com envio por WhatsApp e e-mail, avisos automáticos e conteúdo para Instagram — operação construída e mantida com apoio de IA, sem depender de plataforma fechada.

### Dados e decisão
Dashboards Power BI, modelagem, ETL e indicadores operacionais (cases [CIVITAS](civitas-operacao-urbana.md) e [SISVISA](sisvisa-vigilancia-sanitaria.md)) — a base de dados organizada que qualquer projeto de IA corporativa precisa antes do modelo.

### DRIVAH, anúncios, portfólio e documentação
Também criados ou evoluídos com IA supervisionada: **DRIVAH** (motorista particular com mapa, verificação do motorista e pagamento online), **guia de anúncios em marketplaces** integrado ao painel da MTS, **cupons/orçamentos** com baixa de estoque controlada, **portfólio e Linktree** para recrutadores e a **documentação técnica completa** de cada sistema e case. As telas de cada projeto estão no card de projetos de IA do portfólio, ao lado do case Vivo Rio.

### Como esse trabalho se chama na matéria de IA
**Engenharia de IA aplicada** (AI Engineering): desenvolvimento assistido por IA generativa com humano no comando (*human-in-the-loop*), engenharia de prompts e de contexto, orquestração de agentes e automação inteligente, sobre a base de Machine Learning, analytics e engenharia de dados dos estudos na PUC-Rio. Quando o modelo entra no produto — visão computacional via API — é **integração de modelos e APIs de IA**; a operação disso em produção é o campo de **MLOps/LLMOps**. No card do portfólio, cada projeto tem uma única tela, com título e o que foi feito a mais usando IA na legenda.

### Arquitetura e infraestrutura dos sistemas criados com IA
Código em repositórios próprios no **GitHub** (privado para produto, público para portfólio e vitrines), publicação em **Cloudflare Pages/Workers** com banco **D1**, **Supabase (Postgres)** com isolamento por usuário, **GitHub Pages**, **Mercado Pago Checkout Pro** e **Resend**. Segredos no ambiente de publicação, fora do código; conferência em produção (desktop e celular) e ponto de rollback em cada entrega.

### Método de trabalho com IA
1. Eu defino problema, regra de negócio, cálculo, preço, segurança e padrão visual.
2. A IA pesquisa, propõe arquitetura, escreve código, automatiza testes e documenta.
3. Eu confiro o resultado na tela real e em produção — só então considero pronto.
4. Se não atende, rollback imediato e correção.

## O que eu posso implementar para você

- Automação de tarefas e relatórios com apoio de IA
- Organização e análise de dados para decisão (BI + IA aplicada)
- Integração de APIs e modelos de IA em sistemas existentes
- Produtos digitais e sistemas sob medida, do requisito à sustentação

---

[⬅ Voltar ao portfólio](../README.md) · [Falar comigo](mailto:marcio@mtsinforj.com.br?subject=IA%20-%20estudos%20e%20implementa%C3%A7%C3%B5es)


**Todos os projetos públicos do GitHub no card de IA do portfólio** (uma tela de cada um, com título e o que foi feito com IA): site/loja e painel MTS, anúncios em marketplaces, APPJUS, DRIVAH, visão computacional Axur, Cadastro de Clientes, Gerenciador de Projetos, SGC Flow, SISVISA 3.5 Kanban, Grid Clash Neon Duel, OpenAPI e o próprio portfólio. O trabalho é **Engenharia de IA aplicada** (AI Engineering): desenvolvimento assistido por IA generativa com humano no comando (*human-in-the-loop*), engenharia de prompts e de contexto, orquestração de agentes e automação inteligente; com modelo no produto, **integração de modelos e APIs de IA** e operação em **MLOps/LLMOps**.
