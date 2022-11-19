Caso de Especificação - Status de Aprovação de Preços e Horários
---------
Feito Por:

         ---> 


Visão 
----
 
Identificador| Caso de Uso
----|---
Nome| Status de Aprovação de Preços e Horários
Atores| Cliente, LUAR
Descrição do Caso de Uso| Solicitação do produto oferecido da empresa LUAR
Pré-Condições|Comprovante do status de serviço , notifica ao LUAR
Pós-Condições| O comprador recebe a Confirmação
Pontos de Inclusão | Não Há 
Pontos de Exclusão | Não Há 

Fluxo Principal
----


Ações do Ator | Ações do Sistema
-- | --
ㅤ| 1º - O LUAR acessa seu Banco de dados e notifica o Cliente sobre o Status da sua reserva
2º - Cliente recebe a notificação da sua reserva|ㅤ

Fluxo Alternativo
----

Opção 2 - Caso não há a possibilidade de compra 

Ações do Ator | Ações do Sistema
-- | --
1º - A notificação afirma que não há disponibilidade de reserva conforme as preferencias do cliente |  
⠀ | 2- O sistema LUAR recolhe o resultado e informa o cliente
3- O cliente vê a noticia e decidirá se irá fazer ou não outra solicitação |  
⠀ | 4 - O sistema espera 24 horas para a decisão do cliente
⠀ | 5 - O Sistema reebolsa o cliente
⠀ | 6 - Se o cliente optou a refazer, volte para o inicio do fluxo principal da especificação de caso de uso (Solicitação de Preços e Horários)
⠀ | 7 - Se ele não optou, finaliza o serviço.
