## Exercício 7-1: Criar a model de endereço, cidade e estado.

Existem três objetos em nosso sistema que usam endereço e precisam ter essa informação mais detalhada, os objetos são: usuário (User), Restaurante (Restaurant) e pedido (Order). Para que essa informação não fique duplicada no banco, vamos criar uma tabela exclusiva para ela e fazer com que os outros objetos obtenham o dado dela. Alem disso existira mais duas tabelas intermediarias que ajudaram na utilização de endereço, que são: cidade e estado.

Uma cidade devera possuir o Id de um dos 26 esdados. E um endereço devera possuir o Id de sua cidade.

O pedido realizado por um cliente pode ou não conter o mesmo enderço cadastrado em seu perfil. 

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