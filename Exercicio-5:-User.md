## Exercício 5-1: Criar um endpoint para cadastrar um usuário.

**Exemplo:** Como explicado no corpo do projeto, todos que usarem o sistema devem ser cadastrado como um usuário. O usuário poderá participar de duas categorias: cliente ou restaurante, a diferença entre eles é que o usuário restaurante será o dono ou a pessoa que ira controlar o restaurante na plataforma, ela vai ter os mesmos dados que um usuário normal mas terá um cadastro de restaurante atrelado a ela, que devera ser criado junto assim que o tipo for selecionado.

Supondo que irei cadastrar um cliente, eu poderia lançar o email (que será usado para a plataforma) "vitor_rodrigo_duarte@techs.com.br", nome "Vitor Rodrigo Duarte", documento (que nesse caso será o CPF) 442.580.724-35 e o celular (11) 99267-7126.  

Supondo que irei cadastrar um restaurante, eu poderia lançar como o usuário de controle da plataforma o email (que será usado para a plataforma) "pizza4sabores@gmail.com.br", nome "Sônia Clarice Barros", documento (que nesse caso será o CPF) 495.030.460-76 e o celular (11) 98882-9710. Alem desses dados, seria necessário mandar também todos os dados do restaurante, nesse caso podemos usar o exemplo da "Pizzaria 4 sabores" e mandar os mesmos dados.

A ideia é que o payload fique desse jeito, criando o objeto do restaurante junto com o do usuário (ver exemplos de criação cascata, ou "cascade" no typeorm).

````
user: {
  name: "Sônia Clarice Barros",
  email: "pizza4sabores@gmail.com.br",
  document: "49503046076",
  phone: "1188829710",
  type: 'restaurant',
  restaurant: {
    traidingName: "Pizzaria 4 Sabores",
    traidingPhone: "1127839635",
    cnpj: "32488255000131",
    description: "A melhor pizza da região sul de São Paulo"
    deliveryTax: 10.0
    restaurantCategories: []
  }
}
````

**Atributos:** 
* [E-mail] Email: string
* [Nome] Name: string
* [Tipo] Type: string ('client | restaurant')
* [Documento] Document: string
* [Celular] Phone: string
* [Id] Restaurant: Restaurant

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que recebe os atributos descritos acima e cria um usuário.
- Se o usuário for do tipo cliente, ele não deve solicitar os dados do restaurante.
- Se o usuário for do tipo restaurante, ele deve solicitar os dados do restaurante e cria o registro no banco. Os campos obrigatórios do cadastro do restaurante devem ser validados. 
- O documento deve ser unico.

**Testes:** 

- Passar um payload com dados validos para um cliente e verificar se o registro é criado com sucesso.
- Passar um payload com dados validos para um restaurante e verificar se o registro é criado com sucesso.
- Passar um payload apenas com o tipo cliente e com dados vazios e verificar se o sistema apresenta mensagem de erro.
- Passar um payload apenas com o tipo restaurante e com dados vazios e verificar se o sistema apresenta mensagem de erro. O sistema deve reclamar tanto dos dados do usuário como do restaurante.  
- Passar um payload com um CPF já existente e verificar se o sistema apresenta mensagem de erro

## Exercício 5-2: Criar um endpoint para alterar os dados do cliente.

**Critérios de Aceite:** 

- Criar um endpoint do tipo PATCH que recebe um ID e os dados que deveram ser alterados no sistema (deverá ser possível alterar apenas os dados do usuário, os do restaurante se feito por outro endpoint).
- Os dados alterados não podem ser vazios.
- O email não podem ser alterado.

**Testes:** 

- Passando um ID valido e dados alterados, o sistema deve alterar o registro com sucesso.
- Passando um ID invalido, o sistema deve apresentar mensagem de erro de registro não encontrado.
- Passando um ID valido e dados vazios, o sistema deve apresentar mensagem de erro para campos invalidos.

## Exercício 5-3: Criar um endpoint que deleta um cliente.

**Critérios de Aceite:** 

- Criar um endpoint do tipo DELETE que recebe um ID e executa um soft-delete no registro.

**Testes:** 

- Passar um ID valido e verificar se o registro sofre um soft-delete no banco.
- Passar um ID invalido e verificar se o sistema apresenta mensagem de registro invalido.

## Exercício 5-4: Criar um endpoint que consulte o cliente.

**Critérios de aceite:** 

- Criar um endpoint do tipo GET que receba um ID e retorne os dados do cliente.

**Testes:** 

- Passando um ID valido, o sistema deve retornar os dados do cliente com sucesso.
- Passando um ID invalido o sistema deve retornar mensagem de erro.