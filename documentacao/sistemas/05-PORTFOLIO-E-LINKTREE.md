# Portfólio Profissional e Linktree — Marcio Teles da Silva

**Autor:** Marcio Teles da Silva — Analista de Sistemas Sênior
**Data:** dezembro de 2026 (consolidado em 27 de dezembro de 2026)
**Contato:** marcio@mtsinforj.com.br · Rio de Janeiro, Brasil
**Portfólio:** https://tsmarcio.github.io/powerbi-portfolio/ · **Linktree:** https://linktr.ee/marcioteles01

*Documento independente e completo por si só: o que são o portfólio e o cartão de visita digital de Marcio, por que foram reconstruídos, como estão organizados, o que provam, como operar e o que ainda está pendente. Sem senhas, chaves, documentos pessoais ou dados de terceiros. Verificado e pendente estão distinguidos ao longo do texto.*

## Sumário

1. O que é e para quem · 2. Problema que resolve · 3. Ponto de partida: auditoria de 27/12/2026 · 4. Posicionamento · 5. Arquitetura e stack · 6. Cases · 7. Linktree · 8. Fluxos · 9. Integrações · 10. Como a IA foi usada · 11. Decisões e regras · 12. Segurança e privacidade · 13. Como operar e atualizar · 14. Resultados e provas · 15. Pendências · 16. Links públicos

## 1. O que é e para quem

São duas peças que trabalham juntas para **vender o trabalho sênior** de Marcio Teles da Silva:

- **Portfólio profissional:** página pública com posicionamento, provas em números, oferta, cases completos (CIVITAS, SISVISA, MTS e IA), trajetória, método, stack, formação, documentação para download e contato direto. Existe em duas leituras equivalentes: a página web e o README do repositório público, que funciona como página de venda para quem chega pelo GitHub.
- **Linktree:** cartão de visita digital — um endereço curto que reúne em botões produto, empresa, portfólio, estudos de IA, redes, LinkedIn, WhatsApp comercial, e-mail e GitHub. É o link para mandar em conversa, proposta, currículo e bio, sem escolher qual endereço enviar.

Públicos: o **recrutador**, que precisa confirmar senioridade e experiência em minutos; o **cliente** (empresa, PME, órgão) com dado espalhado, relatório manual ou sistema crítico sem indicador; e o **parceiro** que avalia repertório e seriedade para uma entrega maior. A leitura é em camadas: trinta segundos para a frase e os números, cinco minutos para os cases, profundidade total nos PDFs baixáveis.

## 2. Problema que resolve

Antes da reconstrução havia três problemas. Primeiro, **não provava o currículo**: 17+ anos, operação crítica na Prefeitura do Rio, sistema de Vigilância Sanitária e consultoria desde 2009 simplesmente não apareciam; o avaliador via texto genérico. Segundo, **fragmentação**: portfólio antigo, botão para site antigo de plataforma de terceiros, redes separadas e nenhum endereço único — cada conversa exigia colar vários links, com risco de mandar o errado. Terceiro, o mais sério: **links públicos antigos expunham dados identificáveis de terceiros**, o oposto do que um profissional sênior de dados deve demonstrar na própria vitrine.

O portfólio novo resolve o primeiro com posicionamento e cases; o Linktree, o segundo com um cartão único; a remoção dos links antigos resolve o terceiro na vitrine, restando restringir as fontes (seção 15).

## 3. Ponto de partida honesto: a auditoria de 27/12/2026

Em 27 de dezembro de 2026, Marcio pediu avaliação honesta do portfólio então existente, cruzando o publicado com o currículo atualizado. Nota da auditoria: **32%** — estimativa interna de trabalho, não medição oficial. Os motivos importam mais que o número: texto **genérico**, que poderia ser de qualquer pessoa; **descrições trocadas** entre projetos e imagens de banco de fotos no lugar de trabalho real; **nenhuma prova** do currículo; e o achado grave — links antigos de dashboard, planilha e diagrama que **expunham dados identificáveis de terceiros**. Esses links foram **removidos do portfólio no ato**, sem reproduzir dado algum em material novo, e a **restrição do compartilhamento dessas fontes** ficou registrada como pendência de decisão e ação de Marcio.

O portfólio novo, portanto, não é maquiagem do antigo: é auditoria, remoção do risco e reconstrução a partir do currículo e dos cases reais, com a versão anterior guardada como ponto de retorno histórico, fora da vitrine.

## 4. Posicionamento

A frase que abre o portfólio resume a oferta:

> **"Transformo dados operacionais em decisão — e sustento o sistema por trás deles."**

É a combinação rara que diferencia Marcio: quem constrói o indicador conhece também o código, o banco e a operação que geram o dado. Logo abaixo, quatro provas conferíveis: **17+ anos** em TI, dados, sistemas e infraestrutura; **4+ sistemas críticos** integrados como ponto focal técnico no CIVITAS; **~95% de redução** no tempo de indisponibilidade operacional reportado nesse projeto, associada às melhorias em que ele atuou; e **MTS desde 2009**, consultoria própria para PMEs e clientes corporativos.

A oferta se organiza em quatro frentes: dashboards Power BI que viram rotina de gestão; dados organizados antes do gráfico (SQL, ETL, modelagem); sistemas e integração (C#/.NET, APIs); sustentação de operação crítica (monitoramento, infraestrutura, incidentes). O método em cinco passos — entender a decisão, organizar a fonte, construir o indicador, validar com quem usa, sustentar e evoluir — fecha a promessa com processo, não com adjetivo. Não é "só gráfico bonito": é levantar a regra, modelar, construir e deixar a operação acompanhável.

## 5. Arquitetura e stack

Simples, sem custo de operação e sob controle total de Marcio — o mesmo princípio de independência do site da MTS e do produto digital dele.

| Camada | Tecnologia | Papel |
|---|---|---|
| Código | GitHub público `tsmarcio/powerbi-portfolio` | Fonte única, histórico e retorno a qualquer ponto |
| Publicação | GitHub Pages | Hospedagem estática automática, sem servidor |
| Página | HTML responsivo em arquivo único, CSS embutido | Rápida em qualquer aparelho, sem dependência externa |
| Descoberta | Meta tags, Open Graph, JSON-LD (schema.org/Person) | Buscador e compartilhamento com título/descrição corretos |
| Venda no GitHub | `README.md` | Mesma oferta, selos de contato, provas e links dos cases |
| Cases | Markdown em `projetos/` | Um arquivo por case, linkado da página |
| Documentação | Pasta `documentacao/` (PDFs + fontes Markdown) | Download direto da página e do README |

Acabamento: navegação fixa por âncoras (O que entrego, Cases, IA, Trajetória, Documentação, Contato), cartões de estatística, grades adaptáveis de monitor grande a celular sem rolagem horizontal, foco visível para teclado, "pular para o conteúdo", respeito a movimento reduzido e identidade azul-marinho/amarelo alinhada à MTS. Descrição e tópicos do repositório foram ajustados para quem procura Power BI, DAX, SQL Server e .NET.

A **seção de IA** tem lugar próprio (estudos, visão computacional, produtos/automação) com case detalhado. A **seção de documentação** oferece três PDFs — Documentação de Desenvolvimento (18 páginas), Resumo Executivo (3) e Inventário de Documentos e Materiais (6) — mais as fontes editáveis. É o que permite ao recrutador baixar, anexar a um processo e compartilhar internamente.

## 6. Cases

Mesma estrutura honesta em todos: contexto, problema, atuação, resultado e tecnologias, em nível agregado, sem dado de terceiro. Detalhe interno só em conversa, respeitando sigilo.

**CIVITAS / ENPRODES (set/2025–fev/2026).** Ponto focal técnico entre cliente, fornecedores, suporte e desenvolvimento em 4+ sistemas críticos de operação urbana da Prefeitura do Rio (vídeo/VMS, monitoramento e correlatos): requisitos, backlog, integrações, incidentes, reorganização de vídeo/monitoramento/armazenamento, observabilidade e dashboards/KPIs em Power BI. Resultado associado: ~95% de redução da indisponibilidade operacional reportada. Prova ser o ponto focal entre negócio, fornecedor e técnica sem perder o fio da operação.

**SISVISA / IVISA-Rio (jul/2023–fev/2025).** Desenvolvimento full stack do sistema de Vigilância Sanitária em C#, ASP.NET Core, .NET 6/7 e APIs REST; análise em SQL Server; dashboards Power BI com indicadores **por região**; fila de erros e pendências transformada em informação para priorizar correções. Prova full stack de verdade: do banco e da API ao dashboard da gestão, com dado sensível tratado com responsabilidade.

**MTS Informática e Consultoria (desde 2009).** Consultoria de ponta a ponta para PMEs e corporativos no Rio e Grande Rio — presencial, domicílio ou remoto com agendamento: infraestrutura, sistemas, sites, e-commerce, dados e indicadores. Prova visão de dono: quem vende entrega, sustenta e responde pelo resultado.

**IA — estudos e implementações.** Estudos formais (seção 11) mais implementações reais: visão computacional em Python com APIs de IA e código público; o produto APPJUS vendido online; a operação digital automatizada da MTS. Fecha com o que ele pode implementar para o leitor: automação com IA, BI + IA aplicada, integração de APIs de IA e produtos sob medida.

## 7. Linktree: o cartão de visita único

O endereço https://linktr.ee/marcioteles01 existia, mas desatualizado: bio genérica, botão para o site antigo e dois portfólios sobrepostos. Em 27/12/2026, a pedido de Marcio, foi melhorado agregando site da MTS e todo o conteúdo construído no período, **publicado e conferido** no mesmo dia, **sem plano pago**:

- **Nome completo e bio de Analista de Sistemas Sênior**, coerentes com o portfólio.
- **Tema escuro gratuito Lake.**
- **Dez botões na ordem publicada**, do produto ao contato: 1) APPJUS; 2) site e loja MTS; 3) portfólio Power BI; 4) IA — estudos e cases; 5) Instagram da MTS; 6) Instagram do APPJUS; 7) LinkedIn; 8) WhatsApp da MTS; 9) e-mail; 10) GitHub — mais o **botão de documentação**, para quem quer profundidade sem sair do cartão.
- **Fora:** botão do site antigo (Wix) e portfólio antigo. Um destino por assunto, nenhum link morto. Documentos de estudo não foram publicados: comprovação pessoal não é vitrine.

Decisão registrada: o APPJUS é divulgado com sigilo de autor ("desenvolvedor autônomo", sem nome nem dados pessoais). Incluí-lo no Linktree pessoal liga o nome de Marcio ao produto para quem recebe o cartão. Alertado disso, **Marcio decidiu incluir mesmo assim** — exceção consciente, limitada a esse cartão, onde a ligação prova que ele constrói e vende produto real. Nos canais de venda do produto, o sigilo permanece regra.

## 8. Fluxos de visita

- **Pelo Linktree** (bio, assinatura, conversa, currículo): quem quer comprar cai no APPJUS ou na loja MTS; quem quer avaliar, no portfólio; quem quer falar, no WhatsApp comercial ou e-mail; quem quer profundidade, na documentação.
- **Direto ao portfólio** (busca, LinkedIn, indicação): posicionamento e provas, oferta, cases, IA, trajetória, método, stack, formação, até contato ou download.
- **Pelo GitHub:** o README vende sozinho, com selos clicáveis, tabela de provas e links dos cases.
- **Ao compartilhar** qualquer endereço, o Open Graph mostra título e descrição corretos na prévia.

Todo fluxo termina em conversa, compra ou avaliação aprofundada — nunca em página morta.

## 9. Integrações

Portfólio e Linktree costuram a operação inteira: **site e loja MTS** como destino comercial; **APPJUS** como prova de produto; **LinkedIn** com trajetória e recomendações conferíveis; **GitHub** com portfólio e código público (produto e site em repositórios privados); **Instagram da MTS e do APPJUS**, públicos distintos sem mistura de mensagem; **e-mail** marcio@mtsinforj.com.br com assunto pré-preenchido nos links do portfólio, para saber a origem de cada conversa; e **WhatsApp comercial público da MTS** — nunca o telefone pessoal.

## 10. Como a inteligência artificial foi usada

IA como execução supervisionada: Marcio define problema, regra, padrão e palavra final. Nesta frente: **auditoria** do portfólio contra o currículo, incluindo o achado dos links de risco; **reconstrução** da página, do README e dos quatro cases com meta tags, dados estruturados e responsividade; **textos** de posicionamento, oferta, método, bio e ordem dos botões, revisados por ele; **documentação** consolidada com PDFs e seção de download (este documento faz parte dela); **publicação e conferência** no repositório, no GitHub Pages e no Linktree, com teste de download.

A IA não inventou resultado, não aprovou visual sozinha, não decidiu expor o APPJUS no cartão e não publicou documento de estudo. A competência demonstrada é dupla: velocidade com IA e controle sobre o que vai ao ar com o nome dele.

## 11. Decisões e regras de Marcio

- **Honestidade de formação:** PUC-Rio, Ciência de Dados e Analytics (360h, ingresso 2023), descrita pelo aprovado — Machine Learning, Analytics preditivo, Data Warehouse/Data Lake, Governança de Dados. Disciplina pendente/matriculada **não** é aprovada; a pós **não** é concluída. IFRJ, IA Aplicada a Dados Corporativos, é **inscrição** em processo seletivo 33/2026 — não matrícula. Completam: especialização em Ciência de Dados e Big Data (FAAL) e ADS (Estácio/UNESA).
- **Sem telefone pessoal:** contato é marcio@mtsinforj.com.br e o WhatsApp público da MTS, (21) 96983-7032.
- **Sem documento pessoal** em vitrine; venda da MTS como pessoa física, atendimento direto.
- **Case agregado**, sem dado de cliente/cidadão/empresa; atendimento a um profissional de instituição é escrito **"Profissional da..."**, sem inflar a relação.
- **Um endereço por assunto**, sem duplicidade, link antigo ou plano pago.
- **Exceção consciente do APPJUS** no cartão pessoal, sem afrouxar o sigilo nos canais do produto.

## 12. Segurança e privacidade

Nenhum segredo na vitrine: sem senhas, chaves, tokens ou detalhes internos de segurança — o repositório é público justamente por só conter divulgação; código de produto/site fica privado. Dado de terceiro fora: links antigos removidos, cases agregados, restrição das fontes como pendência (não fato). Identidade controlada: nome, cidade, e-mail profissional e perfis públicos são exposição deliberada de venda; telefone pessoal, documentos e estudos ficam fora. Links externos em nova aba com `rel="noopener"`. Histórico no repositório permite reverter qualquer alteração.

## 13. Como operar e atualizar

**Portfólio:** editar `index.html`, `README.md` ou o case em `projetos/` na cópia de trabalho, manter página e README coerentes, publicar no repositório (o GitHub Pages atualiza sozinho) e conferir no ar, inclusive em largura de celular, antes de dar como pronto. Case novo = arquivo em `projetos/` + cartão na página + linha no README. Documentação nova = PDF regenerado da fonte Markdown em `documentacao/`, mantendo os nomes dos links.

**Linktree:** editar na plataforma, na conta de Marcio. Destino novo entra respeitando a lógica da ordem (produto, empresa, portfólio, IA, redes, contato) e o obsoleto sai no mesmo ato — link morto destrói a confiança do cartão. Plano gratuito enquanto atender.

**Rotina:** novo case/certificação/produto atualiza portfólio (e Linktree, se for destino novo) no mesmo dia; revisão trimestral clicando em todos os links como visitante; nada novo sem passar pelas regras da seção 11.

## 14. Resultados e provas

Verificado em 27/12/2026: **portfólio reconstruído, publicado e conferido** com posicionamento, provas, quatro cases, IA, trajetória, método, stack, formação e contato; **README-página de venda** com selos, provas e cases, repositório descrito para descoberta; **documentação no ar** (PDFs de 18, 3 e 6 páginas + fontes) com **download testado**; **Linktree publicado e conferido** (nome, bio sênior, tema Lake gratuito, dez botões + documentação, Wix e portfólio antigo fora, sem plano pago, sem estudos publicados); **links de risco removidos**.

Não verificado ainda: **conferência em celular real** aguarda a olhada de Marcio no aparelho dele — a página é responsiva e foi conferida em larguras simuladas, mas a palavra visual final é dele, na tela dele. E ainda não há dashboard público navegável: hoje a prova de BI são os cases descritos.

## 15. Pendências e próximos passos

1. **Dashboard Power BI público anonimizado** (dados fictícios ou anonimizados) como prova navegável, substituindo com segurança os links removidos — o maior ganho restante do portfólio.
2. **Restringir as fontes antigas** (planilha, dashboard, diagrama) que expunham dados de terceiros: saíram da vitrine, falta fechar a porta na origem, nas contas de Marcio.
3. **Conferência em celular real** do portfólio e do cartão, com aprovação ou ajuste pontual dele.
4. **Coerência de formação:** ao aprovar disciplinas da PUC-Rio ou avançar no IFRJ, atualizar portfólio, README e bio no grau exato do fato.
5. **Evolução:** novos cases com novos trabalhos e revisão trimestral dos links.

## 16. Links públicos

- Portfólio: https://tsmarcio.github.io/powerbi-portfolio/
- Repositório/README: https://github.com/tsmarcio/powerbi-portfolio
- Cases: https://github.com/tsmarcio/powerbi-portfolio/blob/main/projetos/civitas-operacao-urbana.md · https://github.com/tsmarcio/powerbi-portfolio/blob/main/projetos/sisvisa-vigilancia-sanitaria.md · https://github.com/tsmarcio/powerbi-portfolio/blob/main/projetos/mts-sistemas-e-infraestrutura.md · https://github.com/tsmarcio/powerbi-portfolio/blob/main/projetos/ia-estudos-e-implementacao.md
- Linktree: https://linktr.ee/marcioteles01
- Site e loja MTS: https://www.mtsinforj.com.br/
- APPJUS: https://mtsappjus.mtsappjus.workers.dev/
- LinkedIn: https://www.linkedin.com/in/marcio-teles-63191387/
- GitHub: https://github.com/tsmarcio · Visão computacional: https://github.com/tsmarcio/axur_desafio_scraping
- E-mail: marcio@mtsinforj.com.br · WhatsApp comercial MTS: (21) 96983-7032

---

*Marcio Teles da Silva — Analista de Sistemas Sênior. Transformo dados operacionais em decisão — e sustento o sistema por trás deles.*
