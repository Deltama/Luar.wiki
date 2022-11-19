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
1º - O cliente recebe a notificação que não há passagem disponível para suas preferencias|  
⠀ | 2º - O sistema LUAR recolhe o resultado e informa o cliente
3º - O cliente vê a noticia e decidirá se irá fazer ou não outra solicitação |  
⠀ | 4º - O sistema espera 24 horas para a decisão do cliente
⠀ | 5º - O Sistema reebolsa o cliente
⠀ | 6º - Se o cliente optou a refazer, volte para o inicio do fluxo principal da especificação de caso de uso (Solicitação de Preços e Horários)
⠀ | 7º - Se ele não optou, finaliza o serviço.
