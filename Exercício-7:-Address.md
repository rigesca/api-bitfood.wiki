## Exercício 7-1: Criar a model de endereço, cidade e estado.

Existem três objetos em nosso sistema que usam endereço e precisam ter essa informação mais detalhada, os objetos são: usuário (User), restaurante (Restaurant) e pedido (Order). Para que essa informação não fique duplicada no banco, vamos criar uma tabela exclusiva para ela e fazer com que os outros objetos obtenham o dado dela. Alem disso existira mais duas tabelas intermediarias que ajudaram na utilização de endereço, que são: cidade e estado.

Uma cidade devera possuir o Id de um dos 26 estados. E um endereço devera possuir o Id de sua cidade.

O pedido realizado por um cliente pode ou não conter o mesmo endereço cadastrado em seu perfil. 

As classes usuário (User), Restaurante (Restaurant) e pedido (Order) devem ser alteradas para receber essa relação. Alem disso o complemento de um endereço é um campo opicional.

**Exemplo:** O cliente "Vitor Rodrigo Duarte" tem o seguinte endereço cadastrado em seu perfio: 
rua "Rua Joaquim de Figueiredo Filho", bairro "Cambeba", número "839", cep "60822-275" e cidade e estado "Fortaleza-CE".

Ele gosta de comprar do restaurante "Pizzaria 4 Sabores" que fica no endereço: rua "Rua Reginaldo França Rodrigues", bairro "Siqueira", número "234", cep "60544-322" e cidade e estado "Fortaleza-CE".

Mas dessa vez ele não vai comprar para entregar em sua casa, mas a de uma amiga, por isso o endereço do pedido será: rua "Rua Edilberto Oriá", bairro "Vicente Pinzon", número "87", cep "60182-095" e cidade e estado "Fortaleza-CE".

**Atributos State:**

- [Nome] Name: string
- [Uf] Uf: string

**Atributos City:**

- [Nome] Name: string
- [Código IBGE] IbgeCode: string
- [Id] State: State

**Atributos Address:**

- [CEP] Postalcode: string
- [Rua] Street: string
- [Number] Number: string
- [Bairro] Neighborhood: string
- [Complemento] Complement: number
- [Tipo] Type: string, ('user' | 'restaurant' | 'order')
- [Id] City: City

**Atributos User, Restaurant and Order:**
- [Id] Address: Address

**Critérios de Aceite:**

- Criar as model de endereço (Address), cidade (City) e estado (State).
- Alterar as models de usuário (User), restaurante (Restaurante) e pedido (Order) para se relacionar com enderço. Todas as models devem ter uma relação de um pra um (1:1), ou seja: um usuário/restaurante/pedido deve posuim um e apenas um endereço e vice versa. 
- Deve ser criado no banco os 26 estados possiveis no sistema.

## Exercício 7-2: Alterar o endpoint de criação do usuário para aceitar endereço.

**Critérios de Aceite:**

- Alterar o endpoint de criação de usuário para que crie o usuário e seu endereço. 
- Os dados de endereço passam a ser obrigatórios na criação do usuário, com excessão do campo complemento. 
- O sistema deve receber a UF do estado da cidade e preencher com o id do estado cadastrado no sistema.
- O endereço deve ser criado com o tipo correspondente do cadastro, ou seja 'client' para cliente e 'restaurant' para restaurante.

**Testes:**

OBS: Você deve alterar ou adicionar testes no arquivo de criação de usuário. 

- Passar um payload para cadastro de um cliente com endereço, verificando se o registro é criado com sucesso.
- Passar um payload para cadastro de um restaurante com endereço, verificando se o registro é criado com sucesso.
- Passar um payload para cadastro de um cliente sem os dados de endereço e verificar se o sistema apresenta mensagem de erro.
- Passar um payload para cadastro de um restaurante sem os dados de endereço e verificar se o sistema apresenta mensagem de erro.
- Verificar se após a criação de um endereço para cliente, o campo tipo foi criado corretamente.
- Verificar se após a criação de um endereço para restaurante, o campo tipo foi criado corretamente.
- Verificar se o sistema cadastrou a cidade com o estado corretamente.
 
## Exercício 7-3: Alterar o endpoint de criação de pedido para aceitar endereço.

**Critérios de Aceite:**

- Alterar o endpoint de criação de pedido para que crie o endereço junto com o pedido. 
- Os dados de endereço passam a ser obrigatórios na criação do pedido, com excessão do campo complemento. 
- O sistema deve receber a UF do estado da cidade e preencher com o id do estado cadastrado no sistema.
- O endereço deve ser criado com o tipo correspondente do cadastro, ou seja 'order' para pedido.

**Testes:**

OBS: Você deve alterar ou adicionar testes no arquivo de criação de pedido. 

- Passar um payload para cadastro de um pedido com endereço, verificando se o registro é criado com sucesso.
- Passar um payload para cadastro de um pedido sem os dados de endereço e verificar se o sistema apresenta mensagem de erro.
- Verificar se após a criação de um endereço para um pedido, o campo tipo foi criado corretamente.
- Verificar se o sistema cadastrou a cidade com o estado corretamente.

## Exercício 7-4: Criar endpoint para encontrar restaurante por cidade/estado.

Com a adição do endereço no restaurante vamos criar um endpoint que vai realizar a busca de nossos restaurantes pela cidade, facilitando que um cliente encontre um lugar para pedir ou comer. (Atualmente vamos achar todos os restaurantes em uma cidade, mas você pode melhorar o sistema para que ele pegue somente os restaurantes em um raio especifico).

**Critérios de Aceite:**

- Criar um novo endpoint que traga todos os restaurantes cadastrados em uma cidade ou estado.

**Testes:**

- Ao passar um nome de uma cidade valida, o sistema deve trazer todos os restaurantes cadastrados naquela cidade.
- Ao passar uma UF valida, o sistema deve trazer todos os restaurantes cadastrados naquele estado.
- Ao passar um nome de uma cidade invalida, o sistema não deve trazer nenhum registro.
- Ao passar uma UF invalida, o sistema deve apresentar mensagem de erro informando que a UF não é valida.