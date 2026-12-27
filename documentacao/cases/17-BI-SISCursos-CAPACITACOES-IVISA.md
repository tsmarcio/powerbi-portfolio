# BI SisCursos — Capacitações, Participação e Certificação

## IVISA-Rio · SisCursos · Power BI gerencial

**Autor do case:** Marcio Teles da Silva
**Atuação:** Analista de Sistemas na Rio Saúde / IVISA-Rio — criação do BI e análise de dados das capacitações
**Período de atuação no IVISA-Rio:** julho de 2023 a fevereiro de 2025
**Recorte exibido na tela:** 09/01/2023 a 30/11/2023
**Contexto institucional:** Rio Saúde / IVISA-Rio — Vigilância Sanitária do município do Rio de Janeiro
**Tipo de entrega:** dashboard Power BI gerencial em uma tela, somente indicadores agregados
**Contato profissional:** marcio@mtsinforj.com.br

> **Nota de sigilo**
>
> Este documento e a tela publicada contêm **somente agregados** (contagens e percentuais). Não há nomes, documentos ou registros individuais de inscritos, participantes ou certificados, nem link direto do Power BI, base de dados ou nomes internos de tabelas/colunas. O autor confirmou que o material é de portfólio e não contém dado sensível.

---

## 1. Onde foi feito e para quem

Durante minha atuação na **Rio Saúde / IVISA-Rio (jul/2023 a fev/2025)**, no ecossistema do SISVISA e com apoio aos sistemas SigPROC e **SisCursos**, com Power BI e SQL Server no trabalho de dados. Fiz esse BI e a análise de dados dos cursos e demais capacitações disponibilizados pelo IVISA-RJ. A tela mostra o recorte de **janeiro a novembro de 2023**; não afirmo data exata de construção além desse contexto.

O público do painel é a gestão e as coordenações responsáveis pelas capacitações: quem planeja a oferta seguinte, presta contas do alcance da formação e decide onde ajustar vagas, divulgação, formato e público.

## 2. A demanda

O IVISA-Rio oferta capacitações contínuas — cursos, eventos, palestras e oficinas — para público interno, servidores da Prefeitura e público externo, gerenciadas no SisCursos. Os registros existiam, mas sem visão consolidada perguntas decisivas exigiam levantamento manual:

- Quantas capacitações e turmas/atividades foram realizadas?
- Quantas pessoas se inscreveram, participaram e foram certificadas?
- Qual formato e qual modalidade predominam? Quem é o público alcançado?
- Quantas vagas ficaram ociosas? Qual é a taxa de ausência e de aprovação?

A demanda: um painel gerencial de leitura imediata, em uma tela, mostrando o funil completo **vaga → inscrição → presença → aprovação → certificado**, com filtros por período, tipo, modalidade, tipo de público, extra catálogo e coordenação responsável, na identidade visual IVISA-Rio / Saúde Pública Carioca.

## 3. Como eu fiz

1. **Entendimento da demanda com a área** — perguntas que o painel precisava responder e recortes úteis, antes de qualquer gráfico.
2. **Organização e modelagem dos dados** de capacitações vindos do SisCursos, separando conceitos que não podem ser confundidos: capacitação ≠ turma/atividade ≠ vaga ≠ inscrito ≠ participante ≠ certificado.
3. **Definição dos indicadores e das regras de contagem** — o que entra em cada número, para card e gráfico conversarem.
4. **Medidas no Power BI (DAX)** para cards e percentuais responderem aos filtros, sem número digitado.
5. **Desenho da tela**: faixa institucional, botões de tipo (Curso, Evento, Palestra, Oficina), filtros à esquerda, cinco cards de KPI, três gráficos de composição e três de funil/resultado.
6. **Validação cruzada dos totais** e registro honesto de divergência entre visuais, sem mascarar número.
7. **Leitura gerencial** entregue com o painel: ociosidade, ausência, predominâncias e certificação.

Não fabrico nomes de tabelas, colunas ou rotinas internas: o método acima é a descrição fiel do trabalho de BI, sem inventar bastidor que a prova não mostra.

## 4. Indicadores da tela (09/01/2023 a 30/11/2023)

| Indicador | Valor exibido |
|---|---:|
| Capacitações | 135 |
| Turmas/Atividades | 342 |
| Inscritos | 24.508 |
| Participantes (presentes) | 15.658 |
| Certificados | 13.561 |
| Vagas / Ociosas | 38.367 (73,46%) / 13.859 (26,54%) |
| Ausentes | 8.850 (36,11% dos inscritos) |
| Aprovados / Reprovados | 11.831 (94,36%) / 707 (5,64%) |

- **Tipo de capacitação:** Palestra 83 · Curso 49 · Oficina 2 · Evento 1 (soma = 135).
- **Modalidade (valores exibidos):** On-line 334 · Presencial 95.
- **Tipo de público (valores exibidos):** Ext. Público Geral 384 · Interno 23 · Int. Prefeitura 22.

> Os gráficos de modalidade e tipo de público somam 429, diferente do card Turmas/Atividades (342). Os valores são apresentados como exibidos, sem reconciliação inventada — divergência se registra e se confere na regra, não se mascara na apresentação.

## 5. Leitura dos resultados

- **Funil:** 38.367 vagas → 24.508 inscritos → 15.658 presentes → 13.561 certificados. Cada etapa perde gente por um motivo, e cada motivo pede uma ação.
- **Ociosidade de 26,54%:** dimensionar turmas, reforçar divulgação e remanejar vagas entre coordenações.
- **Ausência de 36,11% é o maior vazamento** (presença de 63,89%): confirmação, lembretes e lista de espera; o BI mede se funcionam.
- **Palestra domina:** 83/135 (61,5%) contra 49 cursos (36,3%) — estratégia de atualização em escala, não formação longa.
- **On-line predomina** nos valores exibidos (334 x 95) e **o público é majoritariamente externo** (384 x 23 Interno x 22 Int. Prefeitura): formação da rede e da sociedade, com alerta para a formação interna.
- **Quem participa, conclui bem:** 94,36% de aprovação e certificados ≈86,6% dos participantes. O investimento que rende é em presença, não em avaliação.

## 6. Qualidade e validação

- Presentes (15.658) + Ausentes (8.850) = 24.508 inscritos ✔
- Palestra (83) + Curso (49) + Oficina (2) + Evento (1) = 135 capacitações ✔
- Percentuais de vagas, presença e aprovação conferem com os absolutos exibidos.
- Divergência modalidade/público x turmas registrada como exibida (seção 4).

## 7. LGPD e limites

Somente agregados; nenhum dado individual, link direto do Power BI, base ou credencial. Exemplos de medidas na vitrine do GitHub são demonstrativos e genéricos, identificados como tal.

## 8. Links

- Vitrine do projeto: https://github.com/tsmarcio/ivisa-bi-siscursos-capacitacoes
- Portfólio (card do case): https://tsmarcio.github.io/powerbi-portfolio/#projeto-bi-siscursos
- LinkedIn: https://www.linkedin.com/in/m%C3%A1rcio-teles-63191387/
