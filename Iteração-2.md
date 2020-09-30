## Histórias

**Como um** órgão governamental **eu quero** consultar ocorrências de violência **de forma a** manter as bases de informação atualizadas.

**Como um** órgão governamental **eu quero** registrar múltiplas ocorrências de violência **de forma a** manter as bases de informação atualizadas.
```diff
+ Definição da API RESTful isolada do frontend
+ Adequação dos controllers para API 
+ Implementação de testes do consumo da API
! Criar estrutura de frontend isolada, que consome a API do backend
@@ Conversão das telas para a nova estrutura do frontend @@
```

**Como um** cidadão que foi alvo de violência **eu quero** reportar o ocorrido **de forma que** as autoridades sejam informadas e possam tomar uma ação.
```diff
- Definição de quais campos serão efetivamente cadastrados
+ Inclusão de validações no cadastro
@@ Adequação dos campos do cadastro (campos de data e numérico) e inclusão de placeholders e tooltips @@
```

**Como uma** autoridade governamental **eu quero** ter acesso a relatórios de ocorrências de violência **de forma a** estar informada para aplicar políticas públicas.
```diff
@@ Inclusão de filtros na listagem @@
```

**Como um** cidadão **eu quero** me informar sobre regiões com alto índice de violência **de forma a** correr menos riscos.

**Como um** cidadão que foi alvo de violência **eu quero** saber onde ficam instituições de socorro e apoio **de forma a** buscar ajuda dessas instituições.

### Legenda
```diff
- Banco de Dados
+ API
! Frontend
@@ UI @@
```

## Demais tarefas previstas
### Banco de Dados
1. Tratamento da massa de dados existente
2. Implementação de testes do tratamento da base do governo

### Frontend
1. Implementação de testes end-to-end com protractor

### UI
1. Ajustes adicionais de estilo da interface
