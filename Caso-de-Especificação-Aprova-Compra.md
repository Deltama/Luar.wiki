
Caso de Especificação - Aprova Compra
--------

Feito Por:

         ---> 


Visão Voluntária 
----
 
Identificador| Caso de Uso
---| ---
Nome| Aprova Compra
Atores| linhas Aéreas, LUAR
Sumário| As linhas após confirmar o pagamento, ele reserva e envia as informações do serviço solicitado
Pré-condições| Reserva dos serviços da linha Aérea
Pós-condição | Comprovante do status de serviço , notifica ao LUAR
Pontos de Inclusão| Não há
Pontos de Exclusão| Não há



Fluxo Principal
---------------



Ações do Ator| Ações do sistema
---| ---
1° - As linhas Aéreas verifica a disponibilidade dos serviços prestados, com base nas informações recebidas pelo LUAR  |⠀
2° - As linhas Aéreas confirma a disponibilidade e informa o extrato de seus serviços⠀|⠀
⠀| 3° - o sistema LUAR recebe o status e o código de reserva, colando em seu banco de dados

Fluxo Alternativo
-----------------
Passo 2 do fluxo principal

Ações do Ator| Ações do sistema
---| ---
1° - As linhas Aéreas relata que não há disponibilidade das preferências do consumidor |
2° -  As linhas Aéreas retorna ao LUAR o status de aprovação⠀| ⠀
⠀|3° -  O Sistema LUAR coloca em seu banco de dados todas as informações transmitidas pela linha Aérea
