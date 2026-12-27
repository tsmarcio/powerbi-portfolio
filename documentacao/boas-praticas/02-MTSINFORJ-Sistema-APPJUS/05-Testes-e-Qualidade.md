# APPJUS — Testes e qualidade

## O que foi verificado
O sistema está no ar no endereço público, publicado automaticamente a partir do repositório privado. Em dezembro de 2026 foi feito um teste de compra controlado: a cobrança por Pix foi gerada e registrada como pendente sem liberar o acesso, a aprovação simulada abriu o acesso e, depois, os dados de teste foram limpos por completo. Esse teste prova o caminho de cobrança pendente, liberação e limpeza, mas, por ter aprovação simulada, não prova a venda real. Também foi feita, a pedido do responsável, uma auditoria completa de segurança em leitura, sem acessar dados de clientes, cujas correções foram publicadas e verificadas no banco online e no código. O manual e o treinamento foram produzidos com dados fictícios, sem conteúdo administrativo.

## Qualidade das regras
As regras de cálculo foram decididas em linguagem simples, confrontadas com exemplos antes de virarem código e escritas para serem explicáveis ao cliente em uma frase: atraso proporcional ao dia, pausa que congela o juros, reabertura que volta à situação anterior, recebimento abatendo o vencimento mais antigo e relatório idêntico ao painel. A exigência de mesmos nomes e números nas duas telas é um critério de qualidade do produto, porque divergência entre telas destrói a confiança de quem controla o próprio caixa.

## Lição incorporada ao processo
Uma reorganização inicial do código travou a página de quem já estava logado e exigiu retorno à versão anterior. A partir disso, nenhuma publicação é considerada pronta testando só a tela de entrada: cadastro e caminho logado entram na conferência obrigatória. Registrar o erro e mudar o processo faz parte da qualidade deste projeto.

## Limites honestos
A primeira venda real ainda não chegou; portanto, a liberação automática com pagamento verdadeiro e o aviso de compra em venda real ainda não foram confirmados de ponta a ponta, e não devem ser apresentados como resultado. A base de seguidores da divulgação é inicial e resultado comercial é meta em andamento, não fato consumado. Algumas conferências visuais ao vivo não foram registradas: o download do manual, o treinamento clicável, o funcionamento logado do acesso de cortesia ao salvar, resgatar e desligar, e a palavra visual final sobre o botão de pagamento com a marca oficial. Métricas adicionais da área administrativa foram preparadas localmente sem implantação confirmada. O segundo fator de autenticação está pronto, mas não ativado. Declarar esses limites, em vez de escondê-los, é a política de qualidade desta documentação.
