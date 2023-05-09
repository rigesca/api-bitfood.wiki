**Objetivo:** Criar um endpoint para cadastrar os tipos de categorias de restaurantes. 

**Exemplo:** Um restaurante pode pertencer a uma ou mais categoria como _pizza_, _hamburguer_ ou _comida oriental_.

**Atributos da Classe:**
* [Nome] Name: string

**Critérios de Aceite:** 

- Criar um endpoint do tipo POST que recebe o nome da categoria e criar um registro no banco.
- O nome não pode ser vazio ou nulo.
- O nome da categoria deve ser único.

**Testes:** 

- Passar um payload com nome da categoria e verificar se a mesma é criada com sucesso.
- Passar um payload com nome vazio e verificar se o sistema apresenta mensagem de erro.
- Passar um payload com um nome já existente e verificar se o sistema apresenta mensagem de erro