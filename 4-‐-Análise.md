# 🔹Identificação de Operações Candidatas

| Operação Candidata                  | Modelo TO-BE | Casos de Uso |
|------------------------------------|--------------|---------------|
| Listar Árvores                     |              | X             |
| Obter Localização da Árvore        |              | X             |
| Inserir Dados do Usuário           | X            |               |
| Obter Dados do Usuário             |              | X             |
| Obter Localização do Usuário       | X            |               |
| Inserir Dados Prefeitura           | X            |               |
| Obter Dados da Prefeitura          |              | X             |
| Obter Localização da Prefeitura    | X            |               |
| Atualizar Chamado                  |              | X             |
| Obter Dados Chamado                |              | X             |
| Inserir Dados Chamado                |X              |             |
| Obter Dados Árvore                 |              | X             |
| Inserir Dados da Árvore            | X            |               |
| Consultar API                      |              | X             |
| Validar Dados                      |              | X             |



# 🔹 Serviços Candidatos Identificados

![analise1 drawio](https://github.com/user-attachments/assets/490fd5d2-ff71-4ef6-b633-fecb3e96a189)


# 🔹 Camada de Serviços

![image](https://github.com/user-attachments/assets/b43a5d87-80dd-4d99-9dd9-0d048e72a9b6)


# 🔹 Análise de GAPS

O SMAU prevê, como um possível cenário de reuso, a integração com **APIs de geolocalização** para as operações já existentes, como:

- **Realizar Cadastro Árvore**
- **Consultar API**

As demais funcionalidades previstas no escopo do sistema **ainda não existem** e serão **implementadas progressivamente** ao longo do projeto, conforme o planejamento estabelecido.

| Serviço Candidato | Operação Candidata          | Cenário de Reuso                       |
|-------------------|-----------------------------|----------------------------------------|
| Árvore            | Realizar Cadastro Árvore    | Operação realizada por um serviço.     |
| API               | Consultar API               | Operação realizada por um serviço.     |

