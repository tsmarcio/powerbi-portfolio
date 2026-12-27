# Projeto CIVITAS — Prefeitura do Rio (ENPRODES/CIVITAS) — Testes e Qualidade

## Critério de qualidade

Qualidade, aqui, é o trabalho funcionar no uso real de gestão do projeto, equipes de operação, suporte, fornecedores e desenvolvimento, e não apenas parecer pronto. Os pontos abaixo descrevem as conferências ligadas a sustentação e integração de sistemas críticos de operação urbana no CIVITAS, ligado à Prefeitura do Rio, com atuação de Marcio Teles como Analista de Sistemas Sênior e ponto focal técnico entre cliente, fornecedores, suporte e desenvolvimento, de setembro de 2025 a fevereiro de 2026, em mais de quatro sistemas críticos.

## Conferências e validações

- Validação na operação: toda correção ou customização é conferida no comportamento real do serviço, e não apenas no retorno de quem executou.
- Leitura de indicadores após a mudança: KPIs de indisponibilidade em Power BI são observados depois de reorganizações e ajustes, para confirmar se a melhoria apareceu no número.
- Histórico de monitoramento: sinais do Zabbix e do Grafana apoiam a investigação e permitem distinguir episódio isolado de degradação recorrente.
- Teste de impacto cruzado: mudanças em VMS, SENTRY ou storage são avaliadas quanto ao efeito sobre os demais sistemas integrados, a retenção e a rede.
- Registro do episódio: incidente tratado sem registro vira repetição; com registro, alimenta o KPI e, quando recorrente, entra no backlog de melhoria.
- Critério de qualidade central: disponibilidade. O resultado reportado do projeto foi a redução aproximada de 95% no tempo de indisponibilidade operacional; valores absolutos e séries internas não são expostos.

## Limites da evidência

Esta documentação é pública e agregada. Quadros do Miro, planilhas de dimensionamento, telas, topologia, endereços, locais, quantidades de equipamentos, parâmetros e procedimentos internos são materiais privados da operação e não são reproduzidos nem referenciados por endereço. Nas evidências visuais do portfólio, placas e identificadores aparecem borrados. O resultado divulgado é a redução aproximada de 95% no tempo de indisponibilidade operacional reportado no projeto, sem linha de base nem valores absolutos expostos. Não se afirma uso de inteligência artificial nesta frente; os analíticos de vídeo são recursos das plataformas de operação, descritos apenas em nível conceitual.
