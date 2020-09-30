### Banco de Dados
1. Migração do banco para o PostgreSQL
2. Pesquisa e análise de bases de dados existentes ([documentação](https://github.com/fcas/marielle/blob/master/doc/METODOLOGIA.pdf))
3. Criação de ([script](https://github.com/fcas/marielle/blob/master/banco_dados/Registros_Ocorrencias_postgres.sql)) para geração do BD e inclusão da massa de dados

### API
1. Implementação do modelo em Ruby de acordo com o modelo da massa de dados obtida
2. Implementação dos controllers em Ruby da estrutura inicial da API (ainda enviando os dados diretamente para as views)

### UI
1. Ideação da interface em relação ao usuário final
2. Implementação das telas da aplicação para cadastro e de listagem dos registros

### Exploração e visualização das bases de dados ([marielle-superset](https://github.com/fcas/marielle-superset))
1. Setup do Superset no Heroku
2. Registro de novos usuários no Superset
3. Configuração do reCAPTCHA
4. Migração do banco para o PostgreSQL
5. Autenticação de usuários no Superset
6. Integração com a base de dados da app marielle

![ideação da interface](https://github.com/fcas/marielle/blob/master/doc/marielle-board.svg)