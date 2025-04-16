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

```mermaid
classDiagram

class "<<ServicoUsuario>>" {
    +Realizar Cadastro Usuário
    +Obter dados do usuário
    +Cadastrar Chamado da Árvore para Poda
    +Cadastrar Chamado da Árvore para Retirada
}

class "<<ServicoPrefeitura>>" {
    +Realizar Cadastro Prefeitura
    +Obter dados da Prefeitura
    +Obter Dados Chamado
    +Atender Chamado
}

class "<<ServicoArvore>>" {
    +Obter dados Árvore
    +Realizar Cadastro Árvore
}

class "<<ServicoAPI>>" {
    +Consultar API
}

