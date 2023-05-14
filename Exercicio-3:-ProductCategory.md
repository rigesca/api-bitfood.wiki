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