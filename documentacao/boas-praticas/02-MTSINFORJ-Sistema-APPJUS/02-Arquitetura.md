# APPJUS — Arquitetura

## Visão geral
A arquitetura foi escolhida para ser leve, estar sempre no ar e ficar sob controle total do responsável, sem plataforma fechada: código em repositório privado e publicação automática. A tela de entrada é leve e a área logada carrega sob demanda, depois do login, para a primeira abertura ser rápida mesmo em conexão modesta.

## Componentes
A interface é uma aplicação web moderna em TypeScript, reorganizada em padrão de código limpo, com mapa de manutenção documentado junto ao código. O código-fonte fica em repositório privado no GitHub e a versão no ar corresponde à branch de continuidade do projeto. A publicação é feita no Cloudflare Workers, com publicação automática a partir dessa branch. O banco de dados e a autenticação ficam no Supabase, sobre Postgres, com isolamento de dados por usuário e regras de acesso aplicadas no próprio banco, de modo que um usuário não alcança a base de outro nem por erro de tela. O pagamento é processado pelo Mercado Pago Checkout Pro, na mesma conta usada pela loja parceira, com identificação própria por compra e sem alterar a configuração da loja. Os avisos de compra saem por serviço de e-mail transacional, e a recuperação de senha segue o fluxo do serviço de autenticação. A proteção de acesso combina captcha, confirmação de e-mail, senha forte e segundo fator disponível para a administração.

## Organização interna
Textos centrais, contatos públicos e condições de venda ficam em um lugar só do código, para não divergirem entre telas. O desempenho é protegido por trava automática de tamanho do pacote inicial; o maior peso restante é a imagem do logotipo, registrada como ponto de melhoria. O valor cobrado é forçado no servidor, sem depender do valor que chega do navegador, para a tela não poder adulterar a cobrança.

## Administração restrita
A área administrativa, acessível somente ao responsável, reúne três visões: números gerais de usuários, bases, acessos, vendas e liberações aguardando; lista de usuários com situação, origem, tempo de uso, último acesso e contadores, com exclusão confirmada e restrita àquele usuário, preservando o histórico do meio de pagamento e protegendo a base administrativa; e acessos ao sistema por período, aparelho, cidade e origem, sem guardar endereço de rede do visitante e apagando registros antigos após noventa dias. Métricas adicionais da visão de usuários foram preparadas localmente, sem implantação confirmada, e isso é declarado como limite.

## Lição de operação registrada
Nenhuma publicação é considerada pronta testando só a tela de entrada: cadastro e caminho logado são testados antes. Essa regra nasceu de uma reorganização inicial que travou a página de quem já estava dentro do sistema e exigiu retorno à versão anterior. Arquitetura, aqui, inclui o procedimento de não repetir o erro.
