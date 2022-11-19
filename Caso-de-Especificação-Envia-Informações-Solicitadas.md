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
Sumário| O LUAR recebe as informações do cliente referentes a compra e envia para as linhas Aéreas
Pré-condições| Foi armazenada as informações solicitadas pelo cliente(Preço/Horário)
Pós-condição | Informação apresentada pelo cliente foi armazenada e está em estado de aprovação
Pontos de Inclusão| Solicitação de Preços e Horários
Pontos de Exclusão| Não há


Fluxo Principal
----


Ações do Ator | Ações do Sistema
-- | --
⠀ |1- O sistema LUAR pega as informações passadas pelo o cliente(visto no Caso de Uso - Solicitação de Preços e Horários) e informa as linhas Aéreas
2- As linhas aéreas verifica em seu banco de dados se há a possibilidade de vaga|
3- As linhas aéreas retorna para o sistema o envio da situação dos preços e horários solicitados|
⠀ |4- O sistema LUAR recebe as informações e armazena em seu banco de dados, para depois repassar ao cliente


Fluxo Alternativo
----

Opção 3 e 4 - Caso não há a possibilidade de compra 

Ações do Ator | Ações do Sistema
-- | --
1- As linhas aéreas passa para o site a indisponibilidade do serviço|
⠀ | 2- O sistema recolhe o resultado e informa o cliente
3- O cliente vê a noticia e decidirá se irá fazer ou não outra solicitação|
⠀ | 4 - O sistema espera 24 horas para a decisão do cliente
⠀ | 5 - Se o cliente optou a refazer, volte para o inicio do fluxo principal da especificação de caso de uso (Solicitação de Preços e Horários)
⠀ | 6 - Se ele não optou, finaliza o serviço. 