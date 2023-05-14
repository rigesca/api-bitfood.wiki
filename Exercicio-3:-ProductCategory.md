## Exercício 3-1: Criar um endpoint para cadastrar os tipos de categorias de produto de um restaurante.

**Exemplo:** Um restaurante pode conter as seguintes categorias de produto: _entradas_, _porções_, _promoções_, _bebidas_ (alcolicar ou não), _sobremesa_ etc.

**Atributos da Classe:**
* [Id] Restaurant: Restaurant
* [Nome] Name: string

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que recebe o ID do restaurante e nome da categoria de produto e salva o registro no banco.
- O nome não pode estar vazio ou nulo.
- O nome da categoria deve ser único para aquele restaurante.

**Testes:** 

- Passar um payload com nome da categoria e o restaurante e verificar se a mesma é criada com sucesso.
- Passar um payload com nome e restaurantes vazios e verificar se o sistema apresenta mensagem de erro para os campos vazios.
- Passar um payload com um nome já cadastrado para outro restaurante e verificar se o sistema apresenta mensagem de erro.
- Passar um payload com um nome já cadastrado para o mesmo restaurante e verificar se o sistema apresenta mensagem de erro.


## Exercício 3-2: Criar um endpoint para alterar o nome de um categorias de produto.

**Critérios de Aceite:** 

- Criar um endpoint do tipo PATCH que recebe um ID e o nome da categoria e altera o registro no banco.
- O nome não pode ser vazio.
- O nome da categoria ainda deve ser único para o restaurante.

**Testes:** 

- O teste deve receber um Id e um payload com um nome diferente. O sistema deve realizar a alteração com sucesso.
- Tentar alterar um registro sem passar o ID e verificar se o sistema apresenta mensagem de erro.
- Tentar alterar um registro para um nome vazio. O sistema deve apresentar mensagem de erro.
- Tentar alterar um registro para uma categoria que já existe. O sistema deve apresentar uma mensagem de erro de duplicidade.


## Exercício 3-3: Criar um endpoint que deleta uma categoria de produto.

**Critérios de Aceite:** 

- Criar um endpoint do tipo DELETE que recebe um ID e executa um soft-delete no registro.

**Testes:** 

- Passar um ID valido e verificar se o registro sofre um soft-delete no banco.
- Passar um ID invalido e verificar se o sistema apresenta mensagem de registro invalido.


## Exercício 3-4: Criar um endpoint que busca todos as categorias de produtos por ID do restaurante.

**Critérios de aceite:** 

- Criar um endpoint do tipo GET que receba o ID de um restaurante e traga todas as categorias de produto com seus respectivos produtos.

**Testes:** 

- Passar um Id de restaurante e verificar se a quantidade de categorias e produtos estão iguais as cadastradas no banco.
- Passar um Id de restaurante invalido e verificar se o sistema apresenta mensagem de erro.