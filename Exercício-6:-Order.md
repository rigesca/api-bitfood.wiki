## Exercício 6-1: Criar um endpoint que cria um pedido.

**Exemplo:** Usando o cadastro do cliente "Vitor Rodrigo Duarte" criado no exercício anterior, podemos lançar um pedido para ele. Primeiramente o pedido deve ter o id (relação) com um usuário e um restaurante, o status diz em que ponto do processo ele esta (enviado para o restaurante, feito, a caminho, etc), o valor total que será somatória do valor dos itens mais a taxa de entrega do restaurante e o tipo de pagamento que o cliente ira realizar (cartão, pix, vale refeição, etc). A nova classe devera ter uma classe intermedia para conectar o produto ao pedido uma vez que a relação entre elas e de muitos para muitos. A nova classe deve conter algumas informações a mais como quantidade comprada daquele produto e o valor pago, pois esse pode variar com o tempo.

**Atributos Order:** 
* [Id] Restaurant: Restaurant
* [Id] Client: Client
* [Status] Status: string, ('waiting' | 'accept' | 'producing' | 'finish' | 'sended' | 'received' | 'closed' | 'restaurant_canceled' | 'client_canceled')
* [Total] Total: number
* [Tipo de Pagamento] PaymentType: string ('credit' | 'debit' | 'pix' | 'vr')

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