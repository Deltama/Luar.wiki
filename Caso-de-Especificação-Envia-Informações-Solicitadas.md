Caso de Especificação - Envia Informações Solicitadas
---------
Feito Por:

         ---> João Pedro de Souza Cardoso Gama - TIA:32155247


Visão Voluntária 
----
 
Identificador| Caso de Uso
---| ---
Nome| Envia Informações Solicitadas
Atores| Linhas Aéreas, LUAR 
Sumário| O LUAR envia as informações para as linhas aéreas referentes ao cliente
Pré-condições| Informações armazenadas no banco de dados LUAR
Pós-condição | Informações armazenadas no banco de dados das Linhas Aéreas 
Pontos de Inclusão| Solicitação de Preços e Horários
Pontos de Exclusão| Não há


Fluxo Principal
----


Ações do Ator | Ações do Sistema
-- | --
⠀ |1º - O sistema LUAR pega as informações passadas pelo o cliente(visto no Caso de Uso - Solicitação de Preços e Horários) e informa as linhas Aéreas
2º - As linhas aéreas verifica em seu banco de dados se há a possibilidade de vaga|
3º - As linhas aéreas retorna para o sistema o envio da situação dos preços e horários solicitados|
⠀ |4º - O sistema LUAR recebe as informações e armazena em seu banco de dados, para depois repassar ao cliente


Fluxo Alternativo
----

Opção 3 e 4 - Caso não há a possibilidade de compra 

Ações do Ator | Ações do Sistema
-- | --
1º- As linhas aéreas passa para o site a indisponibilidade do serviço|
⠀ | 2º - O sistema recolhe o resultado e informa o cliente
3º - O cliente vê a noticia e decidirá se irá fazer ou não outra solicitação|
⠀ | 4º - O sistema espera 24 horas para a decisão do cliente
⠀ | 5º - Se o cliente optou a refazer, volte para o inicio do fluxo principal da especificação de caso de uso (Solicitação de Preços e Horários)
⠀ | 6º - Se ele não optou, finaliza o serviço. 