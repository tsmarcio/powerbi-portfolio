# Projeto CIVITAS — Prefeitura do Rio (ENPRODES/CIVITAS) — Instalação e Configuração

## Ponto de partida

Este documento trata da implantação e da configuração relacionadas a sustentação e integração de sistemas críticos de operação urbana no CIVITAS, ligado à Prefeitura do Rio, com atuação de Marcio Teles como Analista de Sistemas Sênior e ponto focal técnico entre cliente, fornecedores, suporte e desenvolvimento, de setembro de 2025 a fevereiro de 2026, em mais de quatro sistemas críticos. Nem todo projeto é um produto instalável: quando o ambiente já existe ou pertence a uma organização, o texto diz isso com clareza.

## Orientações

1. Este não é um produto instalável pelo público: é uma operação existente, em ambiente restrito das organizações responsáveis. Não há instalador, endereço ou credencial a distribuir, e nenhum passo interno de implantação é descrito aqui.
2. O acesso às plataformas SENTRY e HxGN dC3/VMS, ao monitoramento e aos materiais de planejamento depende de autorização formal do projeto e de contas individuais concedidas pela operação.
3. A configuração das plataformas é feita por profissionais habilitados — no caso do dC3/VMS, a atuação é sustentada pela certificação HxGN dC3 Video System Administrator — sempre com análise de impacto sobre sistemas integrados, storage e rede antes da mudança.
4. Antes de expandir ou reorganizar o VMS, a capacidade e a retenção são avaliadas no dimensionamento interno do dC3/VMS; os valores desse dimensionamento não são públicos.
5. Toda mudança segue o ciclo: necessidade e requisito, análise de impacto, planejamento com responsáveis e janela, execução acompanhada, validação na operação e registro do que mudou.
6. Quem precisa reproduzir o método em outro ambiente deve partir dos requisitos e da arquitetura conceitual desta documentação e dimensionar a própria infraestrutura, sem copiar parâmetros da operação do Rio.

## Limites

Esta documentação é pública e agregada. Quadros do Miro, planilhas de dimensionamento, telas, topologia, endereços, locais, quantidades de equipamentos, parâmetros e procedimentos internos são materiais privados da operação e não são reproduzidos nem referenciados por endereço. Nas evidências visuais do portfólio, placas e identificadores aparecem borrados. O resultado divulgado é a redução aproximada de 95% no tempo de indisponibilidade operacional reportado no projeto, sem linha de base nem valores absolutos expostos. Não se afirma uso de inteligência artificial nesta frente; os analíticos de vídeo são recursos das plataformas de operação, descritos apenas em nível conceitual.
