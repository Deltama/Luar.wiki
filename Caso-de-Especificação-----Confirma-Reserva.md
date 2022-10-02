Ator| Descrição
---| ---
LUAR| Empresa Dona do Sistema (LUAR)
Linhas Aéreas| Entidade PJ com interesse de vender seu Produto (Venda de Passagens Aéreas)
Cliente| Entidade PF com interesse em adquirir passagens e hotéis no sistema.

Fluxo Principal

Ações do Ator|Ações do sistema
---| ---
1° - O ator entra na área de efetuar o pagamento.|2° - O sistema informa o recebimento dos dados pendentes para realização da compra do cliente.
⠀|3° - Informa os dados da linha aérea para o cliente, tais como,nome do cliente,o número da compra,dados como (CPF,RG,CNH), o nome da linha aérea, a data de efetuação da compra, data de embarque, método de pagamento e o valor total.
4° - O cliente informa o recebimento ou o não recebimento dos dados emitidos pelas vias aéreas.|5° - O sistema exibe a informação do cliente.
⠀|6° - Notifica o recebimento do cliente e emite a nota e encerra o contato.

Fluxo Alternativo - Passo 4 do fluxo principal
Ações do Ator|Ações do sistema
---| ---
1° - O cliente não confirma o recebimento dos dados. |2° - O sistema informa a escolha do cliente. 
⠀|3° - Envia a escolha do cliente para as linhas aéreas, notificando o não recebimento do mesmo.
⠀|4° - O sistema notifica as linhas aéreas de que o cliente não recebeu os dados e encerra.



