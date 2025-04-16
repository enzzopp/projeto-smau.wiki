# 🔹Identificação de Operações Candidatas

| Operação Candidata                                 | Modelo TO-BE | Casos de Uso  |
|----------------------------------------------------|--------------|---------------|
| + Realizar Cadastro de Árvore                      | X            |               |
| + Realizar Cadastro de Usuário                     | X            |               |
| + Realizar Cadastro de Prefeitura                  | X            |               |
| + Obter Dados da Árvore                            | X            |               |
| + Obter Dados do Usuário                           | X            |               |
| + Obter Dados da Prefeitura                        | X            |               |
| + Cadastrar Chamado da Árvore para Poda            | X            |               |
| + Cadastrar Chamado da Árvore para Retirada        | X            |               |
| + Obter Dados do Chamado                           | X            |               | 
| + Atender Chamado                                  | X            |               |

# 🔹 Serviços Candidatos Identificados

![analise drawio (1)](https://github.com/user-attachments/assets/de37144e-e04b-42f5-a505-193267ccb840)

# 🔹 Camada de Serviços

![image](https://github.com/user-attachments/assets/862076ea-abd8-4f3a-a083-ea8241128fc8)

# 🔹 Análise de GAPS

O SMAU prevê, como um possível cenário de reuso, a integração com **APIs de geolocalização** para as operações já existentes, como:

- **Realizar Cadastro Árvore**
- **Consultar API**

As demais funcionalidades previstas no escopo do sistema **ainda não existem** e serão **implementadas progressivamente** ao longo do projeto, conforme o planejamento estabelecido.

| Serviço Candidato | Operação Candidata          | Cenário de Reuso                       |
|-------------------|-----------------------------|----------------------------------------|
| Árvore            | Realizar Cadastro Árvore    | Operação realizada por um serviço.     |
| API               | Consultar API               | Operação realizada por um serviço.     |

