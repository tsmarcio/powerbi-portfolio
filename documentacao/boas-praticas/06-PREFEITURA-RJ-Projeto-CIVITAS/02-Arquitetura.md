# Projeto CIVITAS — Prefeitura do Rio (ENPRODES/CIVITAS) — Arquitetura

## Visão geral

A arquitetura é descrita em nível conceitual, a partir de sustentação e integração de sistemas críticos de operação urbana no CIVITAS, ligado à Prefeitura do Rio, com atuação de Marcio Teles como Analista de Sistemas Sênior e ponto focal técnico entre cliente, fornecedores, suporte e desenvolvimento, de setembro de 2025 a fevereiro de 2026, em mais de quatro sistemas críticos. O desenho abaixo mostra como as partes se relacionam para manter a operação urbana disponível e visível: plataformas SENTRY e HxGN dC3/VMS manipuladas, implementadas e configuradas; storage e rede tratados como parte do sistema; monitoramento com Zabbix e Grafana; e KPIs, relatórios e dashboards em Power BI para decidir pela evidência, e não pelo relato isolado.

## Componentes e camadas

- Camada de operação e vídeo: SENTRY e HxGN dC3/VMS como plataformas centrais, com os recursos de leitura de placas (LPR/OCR), reconhecimento facial e analítico de vídeo tratados em nível conceitual, sem detalhar regras, limiares ou locais.
- Camada de infraestrutura: storage e rede sustentando capacidade, retenção, desempenho e disponibilidade; em vídeo, são frequentemente eles que decidem se o serviço aguenta a rotina e o crescimento.
- Camada de observabilidade: Zabbix e Grafana para detecção rápida, histórico confiável e apoio à investigação de incidentes e à leitura de disponibilidade.
- Camada de dados e decisão: Power BI com DAX e Power Query transformando registros operacionais em KPIs, relatórios e dashboards de acompanhamento.
- Camada de organização do trabalho: acompanhamento organizacional e planejamento no Miro e planilhas de dimensionamento do dC3/VMS, ambos materiais internos de acesso restrito.
- Camada de gestão da sustentação: requisitos, backlog, incidentes, integrações e customizações conduzidos pelo ponto focal técnico entre as partes.

## Decisões e limites

Esta documentação é pública e agregada. Quadros do Miro, planilhas de dimensionamento, telas, topologia, endereços, locais, quantidades de equipamentos, parâmetros e procedimentos internos são materiais privados da operação e não são reproduzidos nem referenciados por endereço. Nas evidências visuais do portfólio, placas e identificadores aparecem borrados. O resultado divulgado é a redução aproximada de 95% no tempo de indisponibilidade operacional reportado no projeto, sem linha de base nem valores absolutos expostos. Não se afirma uso de inteligência artificial nesta frente; os analíticos de vídeo são recursos das plataformas de operação, descritos apenas em nível conceitual.

Onde a fonte não detalha um componente, esta arquitetura declara a ausência em vez de desenhar o que não foi comprovado.
