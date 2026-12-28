# SISVISA 3.5 — Kanban de Manutenção e Correção de Bugs

## IVISA-Rio · SISVISA 3.5 · Kanban · Sustentação

**Autor do case:** Marcio Teles da Silva
**Atuação:** Analista de Sistemas na Rio Saúde / IVISA-Rio — sustentação, análise de incidentes e correção de bugs do SISVISA 3.5
**Período de atuação no IVISA-Rio:** dezembro de 2023 a dezembro de 2024
**Contexto institucional:** Rio Saúde / IVISA-Rio — Vigilância Sanitária do município do Rio de Janeiro
**Tipo de entrega:** sustentação de sistema regulado em produção, com quadro Kanban de manutenção
**Vitrine pública anonimizada:** https://github.com/tsmarcio/ivisa-sisvisa-3-5-kanban-correcao-bugs

> **Nota de sigilo**
>
> Este documento contém somente categorias de problema e números agregados. Não há nomes, inscrições, processos, documentos, razões sociais, guias de pagamento, prints originais do quadro ou qualquer dado identificável de requerentes, servidores ou estabelecimentos.

---

## 1. Onde foi feito e para quem

Durante minha atuação na **Rio Saúde / IVISA-Rio (dez/2023 a dez/2024)**, sustentei o **SISVISA 3.5**, sistema de licenciamento sanitário usado pela Vigilância Sanitária do Rio. Meu papel não foi desenvolver o sistema inteiro: foi manter um sistema regulado, crítico e em produção funcionando — lendo relatos reais do suporte, investigando a causa no banco de dados e nas regras de negócio, corrigindo dados e fluxos com script validado, apoiando a homologação e acompanhando a entrada em produção sem travar quem precisava da licença sanitária.

## 2. A demanda

O suporte recebia relatos de requerentes e fiscais que não conseguiam concluir o licenciamento: erro ao outorgar inscrição, licença paga e não liberada, ausência da opção de novo requerimento, erro 500 ao imprimir ou validar licença, cancelamento bloqueado e divergências de cadastro. Cada relato podia ser um caso isolado ou o sintoma de um erro em lote — e só a investigação no banco separava uma coisa da outra.

## 3. Como eu trabalhava: o Kanban de manutenção

O trabalho era organizado em quadro Kanban: **Backlog → Desenvolvimento → Homologação → Fase de Teste → Revisão de código → Concluído**, com uma raia própria para **abertura e acompanhamento de chamados IPLAN** quando a correção dependia de outro órgão ou sistema.

1. **Entender o relato** — separar sintoma, contexto (tipo de licença, prazo, pagamento) e impacto para o requerente ou fiscal.
2. **Reproduzir e conferir no banco** — status do requerimento, datas de concessão e vigência, histórico da licença, apropriação do pagamento, duplicidades e vínculos entre requerente, outorgado e estabelecimento. Sem evidência, não há correção.
3. **Classificar a causa** — dado inconsistente, regra de negócio, integração externa, rascunho ou duplicidade, classificação de complexidade/risco ou erro de aplicação.
4. **Decidir a menor correção segura** — ajuste pontual, script em lote, correção de query ou relatório, orientação ao suporte ou chamado IPLAN.
5. **Validar em desenvolvimento e homologação** — executar, conferir contagens antes e depois e efeito colateral em casos vizinhos.
6. **Agendar ou executar em produção com registro** — o que foi feito, em quantos registros (agregado) e o que ficou pendente de outro setor.
7. **Fechar o ciclo com o suporte** — retorno claro: resolvido, aguardando resposta, em monitoramento ou encaminhado.

## 4. Categorias de bugs tratadas

Agrupadas por padrão de problema, nunca por pessoa ou processo:

| Categoria | Exemplo de sintoma | Tipo de investigação |
|---|---|---|
| Outorga de inscrição | Erro ao tentar outorgar uma ou várias inscrições | Vínculo outorgante/outorgado, vigência, atividade e endereço |
| Pagamento DARM / SICOP | Pagou no vencimento, mas a licença foi indeferida e não liberada | Apropriação, baixa, data de pagamento × expiração do boleto |
| Sem opção de novo requerimento | Botão de novo licenciamento não aparece | Rascunho "lixo", licença ativa/expirada, requerimento em aberto |
| Erro 500 / impressão / validação | Erro ao imprimir licença deferida ou validar pelo link | Dados da licença, atividades, CEP, pré-condições |
| Cancelamento bloqueado | Não consegue cancelar; retorno de tramitação bloqueada do SICOP | Status no sistema externo e guia de tramitação |
| Complexidade, risco e cálculo | Classificação na licença diferente da regra | Motor de cálculo, maior complexidade/risco, geração do DARM |
| Licenças manuais e duplicidade | Duas licenças ativas conflitando após período de contingência | Histórico manual × sistema, duplicidade de inscrições |
| Produto e documentos | Pré-condição para salvar produto não satisfeita | Cadastro do requerente e documentos do comunicado |
| CEP, endereço e vínculo | CEP errado sem conseguir atualizar; vínculo com outro estabelecimento | DIEF, SINAE, alvará e integridade cadastral |
| REPA | Sem opção de novo REPA; boleto zerado; numeração | Regra do registro, homologação do REPA automático |
| Relatórios e KPI | Relatório de eventos e números para a gestão | Queries, filtro por data, organizador e fornecedor |

## 5. Agregados verificáveis do quadro de manutenção

Estes são agregados registrados nos cards de manutenção, não métricas inventadas de desempenho pessoal:

- **1.856 inscrições municipais** em erro localizado de indeferimento via SICOP — query de identificação feita, erro encontrado e encaminhamento ao setor responsável em 30/05/2024.
- **111 inscrições** com valores não apropriados corretamente porque a data de pagamento caiu no fim de semana de carnaval.
- **54 inscrições** com boletos pagos e apropriados corretamente, mas sem a baixa correspondente.
- **REPA Automático** em homologação entre março e junho, com alerta explícito para não enviar a produção antes de terminar a homologação.
- Scripts de inserção de licenças manuais nas tabelas de histórico de licença e de requerimento de autodeclaração, com **validação em desenvolvimento e agendamento em produção**.

Onde um card apenas relatava o problema, este case fala em investigação, diagnóstico ou encaminhamento — sem afirmar resolução que o material não comprova. Não há SLA, total de cards resolvidos ou percentual de resolução afirmado aqui.

## 6. Ferramentas e linguagens

- **Ferramentas:** SQL Server · quadro Kanban de manutenção · análise de logs e de banco de dados · scripts SQL de diagnóstico e correção · homologação em ambiente de desenvolvimento · abertura e acompanhamento de chamados IPLAN · planilhas de conferência e validação · Power BI e relatórios de apoio à gestão.
- **Linguagens:** SQL (T-SQL) · leitura e análise de código de aplicação e de regras de negócio · Markdown (documentação).
- **Integrações e regras:** SICOP, DARM, DIEF, SINAE, Carioca Digital; outorga, renovação, vigência, complexidade/risco e REPA.

## 7. Bagagem

Sustentação N2/N3 de sistema crítico em produção; SQL Server e T-SQL para diagnóstico, identificação em lote e scripts de correção validados; análise de incidentes e causa raiz, do relato do suporte à evidência no banco; regras de negócio reguladas de licenciamento sanitário; integrações com sistemas externos; Kanban com rastreabilidade; homologação e mudança segura; comunicação com suporte, gestão e órgãos externos.

## 8. Onde ver mais

A vitrine pública completa, com fluxo Kanban, categorias, cases anonimizados, exemplos demonstrativos de consultas de diagnóstico e boas práticas, está em: https://github.com/tsmarcio/ivisa-sisvisa-3-5-kanban-correcao-bugs
