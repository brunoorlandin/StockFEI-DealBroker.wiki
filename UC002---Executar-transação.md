### Atores
Market

### Sumário
Processo de casar ordens de compra e ordens de venda com o mesmo valor e oficializar transação.

### Pós-Condições
Transação gerada com sucesso.
 
### Pré-Condições
Ter uma ordem de compra(OC) e uma ordem de venda(OV) da mesma ação e com o mesmo valor.

##
### Fluxo Principal 

1. Market envia uma ordem
2. Sistema verifica se o pregão está aberto
2. Sistema verifica qual o tipo da ordem (OC ou OV)
3. Sistema verifica se há uma ordem, do tipo oposto, da mesma ação e valor
4. Sistema executa transação
5. Sistema guarda transação no banco de dados, para que possa ser gerado o relatório de autoria
6. Sistema envia notificação para o Market, com o recibo da transação

##
### Fluxo de exceção
2a. Sistema verifica que o pregão está fechado<br>
2b. Sistema desconsidera a ordem<br>
2c. Sistema envia notificação para Market dizendo que não foi possível receber a ordem e vota para o passo 1<br><br>

3a. Sistema verifica que não há uma ordem, do tipo oposto, da mesma ação e valor<br>
3b. Sistema guarda ordem no banco de dados para essas possam ser verificadas com ordens enviadas pelo Market posteriormente e retorna ao passo 1.