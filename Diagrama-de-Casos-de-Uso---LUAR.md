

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
Solicitar Preços| O cliente solicitou ao Luar os Preços com base nos Horários, Local de Partida e de Destino informados
Recebe Reserva| O LUAR recebe as informações do cliente referentes a compra e envia para as linhas Aéreas
Envia Informações Solicitadas| A linha Aérea retorna as informações anteriormente solicitadas 
Pede Confirmação| O cliente após selecionar as informações de sua preferência, ele solicita a confirmação de compra
Envia Confirmação| O LUAR recebe a solicitação do cliente e retorna as linhas Aéreas
Aprova Compra| As linhas após confirmar o pagamento, ele reserva e envia as informações do serviço solicitado
Entrega Código ou Número da Reserva| O LUAR recebe das linhas Aéreas as informações da aprovação
Recebe Confirmação| O LUAR retorna para ao comprador o Código ou Número da Reserva da compra efetivada

Diagramas de Caso de Uso - Pesquisa 
--------------------------------------------------
Lista de Processos para cada Ator:

* Cliente: Solicitar Preços e Horários
* LUAR: Recebe Reserva
* Linhas Aéreas: Envia Informações Solicitadas

![CASO1](https://user-images.githubusercontent.com/84397527/202864514-e1be0bb6-1e23-40a8-81a8-f1b01c36e230.png)



Diagramas de Caso de Uso - Confirmação Compra
--------------------------------------------------
Lista de Processos para cada Ator:

* Cliente: Pede Confirmação
* LUAR: Envia Confirmação
* Linhas Aéreas: Aprova Compra

![CASO2](https://user-images.githubusercontent.com/84397527/202864464-e2e1cba3-da0a-4fa8-81c2-05b73db0f678.png)


Diagramas de Caso de Uso - Entrega Compra
--------------------------------------------------
Lista de Processos para cada Ator:

* LUAR: Entrega Código ou Número da Reserva
* Cliente: Recebe Confirmação 

![CASO3](https://user-images.githubusercontent.com/84397527/202864433-193b5773-f756-48d3-9980-5f14dc0b833a.png)





