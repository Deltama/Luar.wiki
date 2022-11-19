

-----------------------------------------------------------------------------------------------------------------------------------------------------------
Projeto LUAR - 04N - 2022
-------------------------
Dicionário de Dados


Ator| Descrição
---| ---
LUAR| Empresa Dona do Sistema (LUAR)
Linhas Aéreas| Entidade PJ com interesse de vender seu Produto (Venda de Passagens Aéreas)
Cliente| Entidade PF com interesse em adquirir passagens e hotéis no sistema.

Casos de Uso| Descrição
---| ---
Solicita Reserva| A empresa Luar solicita os serviços da linha Aérea
Enviar Preços e Horários| A linha aérea devolve a empresa as informações pedidas
Solicitar Preços e Horários| O cliente solicitou ao Luar os Preços
Aprovar Preços e Horários| Luar recebe a confirmação das linhas Aéreas
Efetua a compra| Após o recebimento do serviço, o cliente compra ele
Confirmação da Reserva| O site devolve ao cliente o código de confirmação de compra


Diagramas de Caso de Uso - Solicitação de Preços
--------------------------------------------------
Lista de Processos para cada Ator:

* Cliente: Solicita Preços e Horários
* LUAR: Solicita Reserva e Aprova Preços e Horários
* Linhas Aéreas: Envia Preços e Horários

![CASO1](https://user-images.githubusercontent.com/84397527/193463181-294ace04-49c5-418b-b3e0-2f341a7f16be.PNG)



Diagramas de Caso de Uso - Solicitação de Preços
--------------------------------------------------
Lista de Processos para cada Ator:

* LUAR: Confirma Reserva
* Cliente: Efetua a compra

![CASO2](https://user-images.githubusercontent.com/84397527/193462999-78fc8450-d3dd-42d4-a5dc-a92042c882ee.PNG)





