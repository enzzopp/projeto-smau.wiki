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

class ServicoUsuario {
    +RealizarCadastroUsuario()
    +ObterDadosUsuario()
    +CadastrarChamadoPoda()
    +CadastrarChamadoRetirada()
}

class ServicoPrefeitura {
    +RealizarCadastroPrefeitura()
    +ObterDadosPrefeitura()
    +ObterDadosChamado()
    +AtenderChamado()
}

class ServicoArvore {
    +ObterDadosArvore()
    +RealizarCadastroArvore()
}

class ServicoAPI {
    +ConsultarAPI()
}
