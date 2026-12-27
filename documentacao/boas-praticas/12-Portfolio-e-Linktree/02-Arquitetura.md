# Portfólio e Linktree — Arquitetura

## Visão geral

A arquitetura é propositalmente simples: página estática, sem servidor próprio, sem banco de dados e sem custo de operação, sob controle do dono. O portfólio vive em repositório público no GitHub e é publicado pelo GitHub Pages. O Linktree é serviço externo de cartão de visita, configurado na conta do dono, e aponta para os destinos públicos. A divulgação no Instagram complementa o conjunto, levando o público de serviço e de produto aos destinos certos, sem misturar mensagens.

## Camadas do portfólio

| Camada | Papel |
|---|---|
| Repositório público | Fonte única do código, das imagens tratadas e da documentação; guarda o histórico e permite voltar a qualquer ponto |
| GitHub Pages | Publicação automática da página estática, sem servidor para administrar |
| Página em HTML com CSS embutido | Estrutura, identidade visual azul-marinho e amarelo, grades de cases e responsividade em arquivo único |
| JavaScript na página | Botão Mais de cada quadrado, setas das galerias e popup de imagem ampliada |
| Meta tags e dados estruturados | Título e descrição corretos ao compartilhar e ao ser encontrado em busca |
| README do repositório | Segunda leitura da mesma oferta para quem chega pelo GitHub |
| Pasta de documentação | PDFs e fontes em Markdown baixáveis a partir da página e dos quadrados |

## Organização dos cases

Os dez cases ficam em quadrados, dois por linha, cada um com título oficial do projeto, resumo, botão Mais, galeria com setas quando aplicável, legenda das imagens e link da documentação dentro do quadrado. O detalhe abre no próprio quadrado, mantendo o visitante no contexto da grade. Clicar numa imagem da galeria abre o popup de ampliação; fechar o popup devolve o visitante ao mesmo ponto da página.

## Papel do Linktree e do Instagram

O Linktree não duplica o portfólio: ele ordena destinos. Portfólio completo primeiro, currículo em PDF, agendar conversa, recomendações dentro do LinkedIn, solidariedade por último e ícones de GitHub, LinkedIn e Instagram. O Instagram da MTS divulga serviço e loja; o perfil do APPJUS divulga o produto com sigilo de autor. Cada canal aponta para o destino adequado, e nenhum canal publica dado sigiloso, documento pessoal ou valor no cartão.

## Decisões de arquitetura

Independência de plataforma fechada, um endereço por assunto, conteúdo novo integrado à estrutura existente em vez de substituí-la e retorno rápido a versão anterior pelo histórico do repositório. O que é produto ou código interno fica fora do repositório público: aqui só entra material de divulgação já revisado e com sigilo borrado.
