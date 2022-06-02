### Atores
Market

### Sumário
Processo para verificar se o cliente, da ordem recebida, possui conta em plataforma de negociação diferentes.

### Pós-Condições
Conta do cliente verificada e caso seja a primeira ordem recebida do cliente, cadastra-lo.
 
### Pré-Condições
Receber uma ordem do Market

##
### Fluxo Principal 

1. Market envia ordem
2. Sistema verifica se o cliente esta cadastrado
3. Sistema verifica a plataforma de negociação do cliente

##
### Fluxo de exceção
2a. Sistema verifica que o cliente não está cadastrado
2b. Sistema cadastra o cliente e vai para o passo 3

3a. Sistema verifica que o cliente possui contas em plataformas de negociação diferente
3b. Sistema rejeita a ordem e envia notificação para o Market