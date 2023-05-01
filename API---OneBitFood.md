# Sobre o que é esse projeto ?

Esse projeto foi criado para aprender e ensinar a linguagem NestJs, criando uma API que simula o sistema de delivery de comida como IFood e Rappi, adicionando ao projeto padrões de projetos, técnicas de código limpo, testes, ferramentas de analise de código e container.

## Comportamento do sistema.

A ideia do projeto não é definir como o front deve ser ou como deve se comportar, mas para facilitar o entendimento vamos imaginar como a plataforma deve funcionar. 

Um usuário poderá consultar os restaurantes disponíveis em sua região mesmo sem um cadastro, mas para começarmos nosso fluxo, vamos imaginar que a primeira coisa que um usuário deve fazer é se cadastrar na plataforma. 

Alem dos dados comuns de um usuário, como email, telefone e endereço, o usuário deve selecionar um dos dois tipos de cadastro disponíveis no sistema, se ele será um **cliente** ou **restaurante**.

### Fluxo da área logada

Com o cadastro realizado, o usuário poderá acessar a sua área logada para realizar algumas operação.

Dentro da área logada do restaurante, a primeira coisa que o usuário deverá fazer é completar seu cadastro, com as seguintes opções: 
* Selecionar as categorias a quais suas comidas se enquadram como "comida asiática" ou "pizza". 
* Criar uma categoria para seus produtos como por exemplo: "entrada", "bebidas", "sobremesas".
* Cadastrar seus produtos, colocando informações necessárias como imagem, descrição e valor.

Alem disso ele poderá ver alguns dados de histórico de venda, trocar o status do pedido e inativar o restaurante.

Já o cliente apenas poderá atualizar seu cadastro e acompanhar seus pedidos.

### Fluxo do pedido

Para realizar um pedido o cliente deverá seguir os seguintes passos:

* O cliente deverá estar logado na plataforma.
* O cliente deverá selecionar uma localidade e um restaurante disponível nessa localidade. 
* O cliente deverá selecionar um ou mais itens disponíveis no menu do restaurante. 
* O cliente deverá poder fechar o pedido, informando qual local será entregue e qual o valor do pedido e seu modo de pagamento. 
* O novo pedido então deve aparecer para o restaurante que deve atualizar poderá atualizar o status de acordo com o andamento do pedido. 
* O cliente poderá encerrar o pedido assim que ele receber ou informar um problema caso ele não chegue

## Diagrama

Para melhorar a visualização do projeto foi pensado um diagrama do modelo de dados para facilitar a criação dos exercícios e suas soluções.
Alguns atributos podem estar faltando porem a ideia é focar em alguns atributos chaves para execução do projeto e dos exercícios.  

![Diagrama de dados OneBitFood](https://user-images.githubusercontent.com/5360344/235523120-c95d3c52-dd7f-4dc0-b213-2caba43b1c36.png)
