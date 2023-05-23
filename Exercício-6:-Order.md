## Exercício 6-1: Criar um endpoint que cria um pedido.

**Exemplo:** Usando o cadastro do cliente "Vitor Rodrigo Duarte" criado no exercício anterior, podemos lançar um pedido para ele. Primeiramente o pedido deve ter o id (relação) com um usuário e um restaurante, o status diz em que ponto do processo ele esta (enviado para o restaurante, feito, a caminho, etc), o valor total que será somatória do valor dos itens mais a taxa de entrega do restaurante e o tipo de pagamento que o cliente ira realizar (cartão, pix, vale refeição, etc). A nova classe devera ter uma classe intermedia para conectar o produto ao pedido uma vez que a relação entre elas e de muitos para muitos. A nova classe deve conter algumas informações a mais como quantidade comprada daquele produto e o valor pago, pois esse pode variar com o tempo. A classe do pedido deve ter um motivo de cancelamento, que será um campo opcional para que seja preenchido caso o pedido seja cancelado.

**Atributos Order:** 
* [Id] Restaurant: Restaurant
* [Id] Client: Client
* [Status] Status: string, ('waiting' | 'accept' | 'producing' | 'finish' | 'sended' | 'received' | 'closed' | 'restaurant_canceled' | 'client_canceled')
* [Total] Total: number
* [Tipo de Pagamento] PaymentType: string ('credit' | 'debit' | 'pix' | 'vr')
* [Motivo do Cancelamento] CancellationReason: string

**Atributos OrderProduct:** 
* [Id] Order: Order
* [Id] Product: Product
* [Quantidade] Quantity: number
* [Valor] value: number

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que cria um pedido, recebendo os parâmetros descritos acima.
- Os status possíveis para um pedido são: aguardando ('waiting'), aceito pelo restaurante ('accept'), preparando ('producing'), pronto aguardando motoboy ('finish'), em transporte ('sended'), recebido pelo cliente ('received'), encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') e por fim cancelado pelo cliente ('client_canceled').
- O campo total do pedido deve ser calculado somando-se os valores dos itens vezes sua quantidade, mais o valor da taxa de entrega.

**Testes:** 

- Passando um payload valido, criar um pedido com sucesso. Verificar também se o valor total esta correto.
- Passando um payload com dados vazios, verificar se o sistema apresenta mensagem de erro.
- Passando um payload com o ID de usuário invalido, verificar se o sistema apresenta mensagem de erro.
- Passando um payload com o ID de restaurante invalido, verificar se o sistema apresenta mensagem de erro.
- Passar um payload sem produtos relacionados, verificar se o sistema apresenta a mensagem de erro.

## Exercício 6-2: Criar um endpoint que altera o status do pedido

**Criterio de Aceite:** 

- Criar um endopoint do tipo PATH que recebe um ID e troca o status do pedido.
- Não é permitido cancelar o pedido por esse endpoint.
- O status não pode ser alterado se o pedido já estiver com os status encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') ou cancelado pelo cliente ('client_canceled').

**Testes:** 

- Passar um ID de pedido valido com o status diferente de encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') e cancelado pelo cliente ('client_canceled'), o verificar se o status foi trocado com sucesso.
- Passar um ID de pedido invalido e verificar se o sistema apresenta mensagem de erro.
- Passar um ID de pedido valido porem com o status igual a encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') e cancelado pelo cliente ('client_canceled'), o sistema deve apresentar mensagem de erro.

## Exercício 6-3: Criar um endpoint que altera o status do pedido para cancelado

**Criterio de Aceite:** 

- Criar um endopoint do tipo PATH que recebe um ID, o tipo do cancelamento (se pelo restaurante ou pelo cliente) e o motivo do cancelamento.
- O motivo de cancelamento é obrigatório para que seja cancelado o pedido.
- O status não pode ser alterado se o pedido já estiver com os status encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') ou cancelado pelo cliente ('client_canceled').

**Testes:** 

- Passar um ID pedido valido, status e motivo de cancelamento, para um pedido com o status diferente de encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') e cancelado pelo cliente ('client_canceled'), e verificar se o status foi trocado para cancelado com sucesso.
- Passar um ID de pedido invalido e verificar se o sistema apresenta mensagem de erro.
- Passar um ID de pedido valido e status, porem não informar um motivo.O sistema deve apresentar mensagem de error informando que o motivo é obrigatório.
- Passar um ID de pedido valido porem com o status igual a encerrado ('closed'), cancelado pelo restaurante ('restaurant_canceled') e cancelado pelo cliente ('client_canceled'), o sistema deve apresentar mensagem de erro.

