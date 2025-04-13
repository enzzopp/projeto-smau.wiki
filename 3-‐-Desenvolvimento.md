# 🔹 Modelo Atual (As-Is)

![424689330-0da75657-efe3-459b-992a-5891e285c869](https://github.com/user-attachments/assets/076a9b77-7247-4a25-82c3-7e4dc2d06fe6)

# 🔹 Modelo Proposto (To-Be)
![To be or not to be (1)](https://github.com/user-attachments/assets/9b5f1020-4194-41f9-973b-a78adaebad05)
![To be or not to be (2)](https://github.com/user-attachments/assets/686a556d-365c-4830-9654-6357543c5060)
![To be or not to be (3)](https://github.com/user-attachments/assets/b7acbe57-7858-4d8f-a12f-49ce47b4581a)

# 🔹 Caso de Uso
![image](https://github.com/user-attachments/assets/be93b1c9-34db-480f-9258-45e7a297d893)


# 🔹 Regra de Negócio
| ID  | Regra de Negócio | História Associada | Requisito Associado |
|-----|-----------------|---------------------|---------------------|
| RN01 | O cadastro de árvores poderá ser feito somente por usuários da prefeitura. | HU02 | RF02 |
| RN02 | A edição e gerenciamento de árvores poderá ser feito somente por usuários da prefeitura. | HU03 | RF03 |
| RN05 | A edição e fechamento de chamados pode ser feita somente por usuários da prefeitura e o usuário cidadão que abriu o chamado. | HU05, HU06 | RF05 |
| RN07 | A visualização do mapa de árvores deve ser feita por qualquer usuário, mesmo que não esteja cadastrado. | HU10 | RF07 |
| RN08 | O sistema deve ser acessível apenas a usuários cidadãos e usuários administradores (prefeitura) previamente cadastrados. Exceto para visualização do mapa de árvores, onde o acesso é permitido mesmo sem cadastro. | HU11, HU12 | RF08 |


# 🔹 Requisitos Funcionais

| ID  |      Descrição      |
|-----|---------------------|
| RF01 | O sistema deve prever quedas de árvores. |
| RF02 | O sistema deve permitir o registro de novas árvores. |
| RF03 | O sistema deve permitir o gerenciamento de árvores. |
| RF04 | O sistema deve gerar relatórios sobre arborização e podas das árvores. |
| RF05 | O sistema deve permitir a abertura de solicitações/chamados para podas e retiradas de árvores. |
| RF06 | O sistema deve notificar os usuários sobre riscos de quedas de árvores. |
| RF07 | O sistema deve oferecer um mapa interativo do status arbóreo. |
| RF08 | O sistema deve permitir o cadastro de usuários. |

# 🔹 Requisitos Não Funcionais

| ID   | Requisito Não Funcional | Descrição |
|------|-------------------------|-----------|
| RNF01 | Desempenho| O sistema deve manter um tempo máximo de 3 segundos para carregamento de qualquer página. |
| RNF02 | Conformidade | O sistema deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD). |
| RNF03 | Disponibilidade | O sistema deve estar disponível 24 horas por dia, 7 dias por semana. |
| RNF04 | Usabilidade| Deve ser fornecido um guia básico de instruções para usuários da comunidade. |
| RNF05 | Ferramenta | O sistema deve ser desenvolvido utilizando a linguagem Javascript. |
| RNF06 | Ferramenta| O sistema deve utilizar o banco de dados MongoDB. |


