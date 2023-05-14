## Exercício 4-1: Criar um endpoint para cadastrar os produtos

**Exemplo:** Usando o restaurante "Pizzaria 4 Sabores" como exemplo, vamos imaginar que eles vão lançar as pizzas como produtos do cardapio.
Então é criado o produto "Pizza de Calabresa", contendo a descrição "Ingredientes: calabresa e cebola. Massa fina.", no valor de R$ 45,00, pertencente ao grupo de produto "Pizza" e podendo ou não possui image.

**Atributos:** 
* [Id] Restaurant: Restaurant
* [Id] ProductCategory: ProductCategory
* [Nome] Name: string
* [Descrição] Description: string
* [Valor] Price: number
* [Imagem] Image: Image

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que recebe o categoria de produto, nome, descrição, preço, imagem e o Id do restaurante e cadastra um produto.
- Os campos imagem e descrição podem ser vazios.

**Testes:** 

- Passar um payload com categoria de produto, nome, descrição, preço, imagem e id do restaurante e verificar se a mesma é criada com sucesso.
- Passar um payload com os dados vazios e verificar se o sistema apresenta mensagem de erro.

## Exercício 4-2: Criar um endpoint para alterar os dados do produto.

**Critérios de Aceite:** 

- Criar um endpoint do tipo PATCH que recebe um ID de produto e os dados a serem alterado, realizando a operação com sucesso.
- Os campos obrigatórios devem ser preenchidos, porem descrição e imagem podem ser vazios, limpando os dados anteriores.

**Testes:** 

- O teste deve receber um Id e um payload com os dados modificados. O sistema deve realizar a alteração com sucesso.
- Tentar alterar um registro sem passar o ID e verificar se o sistema apresenta mensagem de erro.
- Tentar alterar um registro com valores vazios nos campos obrigatórios. O sistema deve apresentar mensagem de erro.
- Tentar alterar um registro com valores vazios nos campos descrição e imagem. O sistema deve permitir essa operação.

## Exercício 4-3: Criar um endpoint que deleta um produto.

**Critérios de Aceite:** 

- Criar um endpoint do tipo DELETE que recebe um ID e executa um soft-delete no registro.

**Testes:** 

- Passar um ID valido e verificar se o registro sofre um soft-delete no banco.
- Passar um ID invalido e verificar se o sistema apresenta mensagem de registro invalido.

## Exercício 4-3: Criar um endpoint que consulta um produto.

**Critérios de aceite:** 

- Criar um endpoint do tipo GET que recebe um Id e retorna um produto.
- Caso não encontrado o produto, o sistema deve retornar a mensagem de erro.

**Testes:** 

- Passar um Id valido e verificar se o sistema traz o produto com sucesso.
- Passar um Id invalido e verificar se o sistema apresenta mensagem de erro.