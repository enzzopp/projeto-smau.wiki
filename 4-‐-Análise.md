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

# 🔹 Esquemas de Mensagens dos Serviços 
![analise drawio3](https://github.com/user-attachments/assets/8352ebb3-ab1f-4c8f-b746-83719de62cc0)


# 🔹 Esquemas Interfaces dos Serviços 
![Interface_Design drawio](https://github.com/user-attachments/assets/92ccd985-163c-4227-ac25-67ce85a0dc7f)


# 🔹 Políticas e SLA’s das Operações dos Serviços
| **Serviço**              | **Políticas**                                                                                           | **SLA's**                                                                                               |
|--------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Serviço Usuário**       | - Autenticação em 2 Fatores (2FA) obrigatória para login e atualização de dados.                       | - Disponibilidade: 99,9%                                                                                |
|                          | - Criptografia de todos os dados pessoais no e na comunicação.                                          | - Tempo máximo de resposta para inserção/obtenção dos dados: 2 segundos                                |
|                          | - Restrição de Cadastro: permitido apenas 1 cadastro por CPF.                                           | - Sucesso de inserção/edição: 99%                                                                      |
| **Serviço Prefeitura**    | - Autenticação em 2 Fatores (2FA) obrigatória para login e atualização de dados.                       | - Disponibilidade: 99,9%                                                                                |
|                          | - Criptografia de todos os dados pessoais no e na comunicação.                                          | - Tempo máximo de resposta para inserção/obtenção dos dados: 2 segundos                                |
|                          | - Restrição de Cadastro: permitido apenas 1 cadastro por CPF.                                           | - Sucesso de inserção/edição: 99%                                                                      |
|                          | - Registro de logs de alteração dos dados.                                                             |                                                                                                        |
| **Serviço Chamado**       | - Abertura de chamados liberada apenas para usuários autenticados.                                      | - Tempo de processamento para criação de chamado: até 3 segundos                                       |
|                          | - Atualização e fechamento de chamados restrito à Prefeitura.                                           | - SLA de resposta inicial: até 24h úteis                                                                |
|                          | - Limite de uso: 1 chamado por árvore.                                                                   | - Disponibilidade de serviço: 95%                                                                       |
| **Serviço Árvore**        | - Cadastro e edição apenas pela Prefeitura (perfil Admin).                                               | - Tempo para processamento do mapa: até 5 segundos                                                    |
|                          | - Obtenção de dados liberada para todos (anônimos podem ver o mapa).                                    | - Disponibilidade de serviço: 90%                                                                       |
| **Serviço API**           | - Acesso restrito por chave de API autenticada.                                                         | - Tempo de resposta máximo da API: 2 segundos                                                          |
|                          | - Limite de requisições: 1000 requisições por hora por chave.                                            | - Taxa de sucesso das requisições: 99%                                                                 |
|                          |                                                                                                         | - SLA de disponibilidade da API: 90%                                                                   |
| **Visualizar Mapa Arbóreo**| - Não é necessário autenticação para acessar o mapa.                                                   | - Tempo máximo de resposta de geração do mapa: 5 segundos                                             |
|                          | - Limite de 20 requisições por hora para atualizar mapa.                                                | - Taxa de sucesso na requisição: 90%                                                                   |
|                          |                                                                                                         | - Disponibilidade do serviço: 90%                                                                      |
| **Serviço Validar**       | - Nenhum dado é armazenado.                                                                              | - Tempo de processamento para validação de dados: até 2 segundos                                      |
|                          | - Acesso restrito a serviços internos que o requisitem (serviço usuário, árvore, chamado e árvore).      | - Taxa de sucesso da validação: 99%                                                                    |
|                          |                                                                                                         | - Capacidade de processamento: até 100 requisições por segundo                                        |
|                          |                                                                                                         | - Disponibilidade de serviço: 99%                                                                      |


# 🔹 Diagrama de Realização de Serviços  
