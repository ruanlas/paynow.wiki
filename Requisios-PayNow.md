## Tipos de usuários
* Pagador
* Recebedor
* Gerente

## Funcionalidades
### 1. Pagador
* Realizar um pagamento via cartão de crédito, boleto bancário (integração com trabalho de outro grupo)
  * Para cartão de crédito, deve-se apenas validar de acordo com alguns critérios (número válido de acordo com algum algoritmo oficial, data de vencimento etc.). Não precisa enviar o pagamento à operadora de cartão de crédito. Caso dados estejam válidos, simular uma integração com a operadora de cartão de crédito que na verdade seja apenas um sorteio com 80% de chance de aprovar a compra e 20% de chance de reprovar.
  * Para boleto bancário, deve-se gerar um boleto em PDF com código de barras e os dados da compra. Não precisa ser um boleto pagável de verdade.
* Consultar pagamentos realizados
* Registrar dados do(s) cartão(ões) para facilitar compras futuras

### 2. Recebedor
* Consultar pagamentos recebidos
* Débito automático de mensalidade, descontando do crédito recebido de pagamentos (pois, para ser um recebedor nesse site, é preciso se cadastrar e pagar uma mensalidade)
* Aviso por e-mail de dois meses consecutivos de saldo negativo na conta

### 3. Gerente
* Consultar saldo de operações e de mensalidades
