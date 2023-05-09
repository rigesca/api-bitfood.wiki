
## Exercício 1-1: Criar um endpoint para cadastrar os tipos de categorias de restaurantes. 

**Exemplo:** Um restaurante pode pertencer a uma ou mais categoria como _pizza_, _hamburguer_ ou _comida oriental_.

**Atributos da Classe:**
* [Nome] Name: string

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que recebe o nome da categoria e criar um registro no banco.
- O nome não pode ser vazio ou nulo.
- O nome da categoria deve ser único.

**Testes:** 

- Passar um payload com nome da categoria e verificar se a mesma é criada com sucesso.
- Passar um payload com nome vazio e verificar se o sistema apresenta mensagem de erro.
- Passar um payload com um nome já existente e verificar se o sistema apresenta mensagem de erro

## Exercício 1-2: Criar um endpoint para alterar o nome de um categorias de restaurantes.

**Critérios de Aceite:** 

- Criar um endpoint do tipo PATCH que recebe um ID e um nome da categoria e altera o registro no banco.
- O nome não pode ser vazio.
- O nome da categoria ainda deve ser único.

**Testes:** 

- O teste deve receber um Id e um payload com um nome diferente. O sistema deve realizar a alteração com sucesso.
- Tentar alterar um registro sem passar o ID e verificar se o sistema apresenta mensagem de erro.
- Tentar alterar um registro para um nome vazio. O sistema deve apresentar mensagem de erro.
- Tentar alterar um registro para uma categoria que já existe. O sistema deve apresentar uma mensagem de erro de duplicidade.

### Exercício 1-3: Criar um endpoint que deleta uma categoria.

**Critérios de Aceite:** 

- Criar um endpoint do tipo DELETE que recebe um ID e executa um soft-delete no registro.

**Testes:** 

- Passar um ID valido e verificar se o registro sofre um soft-delete no banco.
- Passar um ID invalido e verificar se o sistema apresenta mensagem de registro invalido.

### Exercício 1-4: Criar um endpoint para pesquisar todos os tipos de categorias.

**Critérios de aceite:** 
``
- Criar um endpoint do tipo GET que retorne todos as categorias de categorias cadastradas no sistema.
- O endpoint também poderá receber um parâmetro nome e trazer todas as categorias que tenham aquele padrão (busca no formato LIKE)

**Testes:** 

- Ao acessar o endpoint o sistema deve trazer a quantidade de categorias cadastradas no sistema.
- Ao acessar o endpoint passando um parâmetro de nome, o sistema deve trazer a quantidade de categorias que contiverem aquele padrão no nome.