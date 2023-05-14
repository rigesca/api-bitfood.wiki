## Exercício 2-1: Criar um endpoint para cadastro de um restaurante.

**Atributos:** 
* [Nome Comercial] TraidingName: string
* [CNPJ] Cnpj: string
* [Descrição] Description: string
* [Telefone Comercial] TraidingPhone: string
* [Taxa de Entrega] DeliveryTax: number
* [Categorias] Categories: RestaurantCategories

**Critérios de aceite:** 

- Deverá ser criado um endpoint do tipo POST que recebe um payload e cria um restaurante dentro do sistema.
- O payload obrigatoriamente deve conter:
    - Nome
    - CNPJ
    - Descrição
    - Telefone Comercial (opcional)
    - Taxa de entrega
    - Uma categoria.
- O CNPJ deve ser único

**Testes:**

- Enviar um payload completo e verificar se o sistema cria o restaurante com sucesso.
- Enviar um payload vazio e verificar se o sistema apresenta mensagem de erro para os campos vazios.
- Enviar um payload contendo um CNPJ já cadastrado na base e verificar se ele apresenta mensagem de erro de duplicidade.

## Exercício 2-2: criar um endpoint que traga uma lista de restaurantes e que aceite parametros.

**Critério de aceite:** 

- Criar um endpoint GET que traga a lista contendo os restaurantes cadastrados no sistema.
- Caso seja passado um parâmetro nome ou categoria, trazer os restaurantes que atende a esse filtro.

**Testes:** 

- Ao acessar o endpoint o sistema deve trazer a quantidade de restaurantes cadastradas no sistema.
- Ao acessar o endpoint passando um parâmetro de nome, o sistema deve trazer a quantidade de restaurante que atenderem aquele filtro.
- Ao acessar o endpoint passando um parâmetro de categoria, o sistema deve trazer a quantidade de restaurante que atenderem aquele filtro.

## Exercício 2-3: Criar um endpoint para alterar os dados de um restaurante.

**Critérios de aceite:** 

- Deverá ser criado um endpoint do tipo PATCH que recebe um Id e os campos para serem alterados no restaurante e faz a alteração no banco.
- O sistema deve permitir alterar todos os campos com exceção do CNPJ.

**Testes:**

- Com um restaurante cadastrado, enviar um payload com dados modificados e verificar se o registro é alterado com sucesso.
- Enviar um payload sem Id e verificar se o sistema apresenta mensagem de erro.

## Exercício 2-4: Criar um endpoint que deleta um restaurante.

**Critérios de Aceite:** 

- Criar um endpoint do tipo DELETE que recebe um Id e executa um soft-delete no restaurante.

**Testes:** 

- Passar um ID valido e verificar se o registro sofre um soft-delete no banco.
- Passar um ID invalido e verificar se o sistema apresenta mensagem de registro invalido.