# 🔹 Modelo Atual (As-Is)

![424689330-0da75657-efe3-459b-992a-5891e285c869](https://github.com/user-attachments/assets/076a9b77-7247-4a25-82c3-7e4dc2d06fe6)

# 🔹 Modelo Proposto (To-Be)
![To be or not to be](https://github.com/user-attachments/assets/e3df7908-e84a-4d64-b139-e1455f89cb4e)
![To be or not to be (1)](https://github.com/user-attachments/assets/667db974-7e87-46bf-80bb-4d8ca0767c39)
![To be or not to be (2)](https://github.com/user-attachments/assets/1b066ff7-0912-4963-91a8-1cfaef6e08b4)

# 🔹 Detalhamento das Tarefas do Processo

### 1. Cadastrar Usuário

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Nome, CPF, Endereço, Telefone                                             |
| **Passo a Passo**           | 1. Usuário acessa a função *Cadastrar*<br>2. Insere dados<br>3. Sistema verifica existência<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso no cadastro<br>❌ Falha no cadastro<br>⚠️ Usuário já cadastrado |
| **Dados de Saída**          | Mensagem do sistema                                                       |

---

### 2. Cadastrar Colaborador

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Nome, CPF, Endereço, Telefone                                             |
| **Passo a Passo**           | 1. Prefeitura acessa a função *Cadastrar*<br>2. Insere dados<br>3. Sistema verifica existência<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso no cadastro<br>❌ Falha no cadastro<br>⚠️ Usuário já cadastrado |
| **Dados de Saída**          | Mensagem do sistema                                                       |

---

### 3. Cadastrar Árvore

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Localização, Última manutenção, Data, Idade da árvore, Condição atual     |
| **Passo a Passo**           | 1. Prefeitura acessa a função *Cadastrar*<br>2. Insere dados via API de geolocalização<br>3. Sistema verifica existência<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso no cadastro<br>❌ Falha no cadastro<br>⚠️ Árvore já cadastrada  |
| **Dados de Saída**          | Mensagem do sistema                                                       |

---

### 4. Abrir Chamado

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Localização, Condição Atual, Urgência, Foto/Vídeo                         |
| **Passo a Passo**           | 1. Usuário acessa o menu *Chamado*<br>2. Envia informações<br>3. Sistema verifica existência do chamado<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso no cadastro do chamado<br>❌ Falha no cadastro: chamado já aberto |
| **Dados de Saída**          | Mensagem do sistema                                                       |

---

### 5. Atender Chamado

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Logística interna, Prazo                                                  |
| **Passo a Passo**           | 1. Prefeitura acessa o menu *Chamado*<br>2. Envia logística e prazo<br>3. Sistema altera status do chamado<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso na alteração<br>❌ Falha na alteração                           |
| **Dados de Saída**          | Mensagem do sistema                                                       |

---

### 6. Visualizar Mapa Arbóreo

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Localização                                                               |
| **Passo a Passo**           | 1. Prefeitura/Usuário acessa o mapa<br>2. Sistema acessa API de geolocalização<br>3. Verifica existência de árvores<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso na busca<br>❌ Falha na busca                                   |
| **Dados de Saída**          | Apresentação do Mapa Arbóreo                                              |

---

### 7. Selecionar Árvore

| Item                        | Descrição                                                                 |
|-----------------------------|---------------------------------------------------------------------------|
| **Dados de Entrada**        | Localização                                                               |
| **Passo a Passo**           | 1. Prefeitura/Usuário acessa o mapa<br>2. Acessa as especificações da árvore<br>3. Sistema verifica informações<br>4. Retorna mensagem |
| **Mensagens do Sistema**    | ✅ Sucesso na busca<br>❌ Falha na busca                                   |
| **Dados de Saída**          | Apresentação das informações da árvore                                    |



# 🔹 Caso de Uso
![image](https://github.com/user-attachments/assets/be93b1c9-34db-480f-9258-45e7a297d893)

# 🔹 Detalhamento Casos de Uso
## UC 01 - Visualizar Mapa Arbóreo

| Item             | Descrição                                                                 |
|------------------|---------------------------------------------------------------------------|
| **Função**       | Visualizar o mapa arbóreo da região                                       |
| **Atores**       | Prefeitura, Usuário, API                                                  |
| **Pré-Condição** | Usuário e prefeitura devem ter acesso ao app e possuir um cadastro       |
| **Pós-Condição** | Visualização do mapa arbóreo da região                                   |

### Fluxo Principal

| Etapa | Descrição                                                                 |
|-------|---------------------------------------------------------------------------|
| 1     | Ator seleciona a opção de visualizar o mapa arbóreo                      |
| 2     | Sistema solicita localização via API (GPS)                               |
| 3     | Sistema exibe dados das árvores próximas                                 |
| 4     | Ator seleciona opção para visualizar informações de uma árvore           |
| 5     | Ator seleciona uma ou mais árvores                                       |
| 6     | Sistema obtém as informações das árvores selecionadas                    |
| 7     | Sistema exibe as informações                                              |

### Fluxo Alternativo

| Etapa | Descrição                                                                 |
|-------|---------------------------------------------------------------------------|
| 1-3   | Mesmos passos do fluxo principal, sem selecionar árvore específica       |

### Fluxo de Exceção

| Situação                    | Ação do Sistema                             |
|----------------------------|---------------------------------------------|
| Falha na obtenção de dados | Sistema exibe mensagem de erro              |

---

## UC 02 - Visualizar Informações da Árvore

| Item             | Descrição                                                         |
|------------------|-------------------------------------------------------------------|
| **Função**       | Visualizar informações de árvores da região                       |
| **Atores**       | Prefeitura, Usuário                                               |
| **Pré-Condição** | Estar visualizando o mapa arbóreo (UC 01)                         |
| **Pós-Condição** | Informações das árvores são exibidas                              |

### Fluxo Principal

| Etapa | Descrição                                               |
|-------|---------------------------------------------------------|
| 1     | Ator seleciona árvore(s)                                |
| 2     | Sistema envia dados cadastrados                         |
| 3     | Sistema obtém informações das árvores selecionadas      |
| 4     | Sistema exibe as informações                            |

### Fluxo de Exceção

| Situação                    | Ação do Sistema                             |
|----------------------------|---------------------------------------------|
| Falha na obtenção de dados | Sistema exibe mensagem de erro              |

---

## UC 03 - Realizar Cadastro de Usuário

| Item             | Descrição                                                         |
|------------------|-------------------------------------------------------------------|
| **Função**       | Permitir a criação de nova conta                                  |
| **Atores**       | Usuário                                                           |
| **Pré-Condição** | Acesso à tela de cadastro                                         |
| **Pós-Condição** | Nova conta criada e armazenada                                   |

### Fluxo Principal

| Etapa | Descrição                            |
|-------|--------------------------------------|
| 1     | Usuário acessa a tela de cadastro    |
| 2     | Sistema exibe formulário             |
| 3     | Usuário preenche campos obrigatórios |
| 4     | Sistema valida e registra            |

### Fluxo Alternativo

| Situação                         | Ação do Sistema                                   |
|----------------------------------|---------------------------------------------------|
| Dados já existem no sistema      | Cadastro é invalidado e não é registrado          |

### Fluxo de Exceção

| Situação              | Ação do Sistema         |
|----------------------|-------------------------|
| Falha na validação   | Mensagem de erro exibida|

---

## UC 04 - Abrir Chamado

| Item             | Descrição                                                                 |
|------------------|---------------------------------------------------------------------------|
| **Função**       | Abertura de chamado para retirada/poda de árvore                         |
| **Atores**       | Usuário                                                                   |
| **Pré-Condição** | Estar cadastrado e logado                                                 |
| **Pós-Condição** | Chamado criado e enviado à prefeitura                                     |

### Fluxo Principal

| Etapa | Descrição                                                                 |
|-------|---------------------------------------------------------------------------|
| 1     | Login no app                                                              |
| 2     | Menu principal exibido                                                    |
| 3     | Usuário seleciona "Abrir chamado"                                         |
| 4     | Sistema exibe opções: retirada/poda                                       |
| 5     | Usuário escolhe o tipo de chamado                                         |
| 6     | Sistema exibe formulário                                                  |
| 7     | Usuário preenche e descreve motivo                                        |
| 8     | Sistema valida o chamado                                                  |
| 9     | Sistema registra o chamado                                                |
| 10    | Notificação enviada à prefeitura                                          |

### Fluxo Alternativo

| Situação                                   | Ação do Sistema                                              |
|-------------------------------------------|--------------------------------------------------------------|
| Chamado duplicado                          | Sistema invalida, não registra e notifica o usuário          |

### Fluxo de Exceção

| Situação               | Ação do Sistema         |
|------------------------|-------------------------|
| Falha na validação     | Mensagem de erro exibida|

---

## UC 05 - Realizar Cadastro de Árvore

| Item             | Descrição                                                                  |
|------------------|----------------------------------------------------------------------------|
| **Função**       | Cadastro de árvore no sistema                                              |
| **Atores**       | Prefeitura, API                                                            |
| **Pré-Condição** | Usuário deve ser colaborador e estar na página de cadastro de árvores      |
| **Pós-Condição** | Nova árvore cadastrada no sistema                                          |

### Fluxo Principal

| Etapa | Descrição                                                 |
|-------|-----------------------------------------------------------|
| 1     | Login do usuário colaborador                              |
| 2     | Menu principal exibido                                    |
| 3     | Seleção da opção "Cadastrar nova árvore"                  |
| 4     | Sistema obtém localização via API (GPS)                   |
| 5     | Sistema exibe formulário de cadastro                      |
| 6     | Usuário preenche e envia                                  |
| 7     | Sistema valida e registra a árvore                        |

### Fluxo Alternativo

| Situação                             | Ação do Sistema                                              |
|-------------------------------------|--------------------------------------------------------------|
| Cadastro duplicado                  | Sistema invalida, não registra e notifica o colaborador      |

### Fluxo de Exceção

| Situação               | Ação do Sistema         |
|------------------------|-------------------------|
| Falha na validação     | Mensagem de erro exibida|

---

## UC 06 - Realizar Cadastro de Colaborador

| Item             | Descrição                                                           |
|------------------|---------------------------------------------------------------------|
| **Função**       | Permitir que novo colaborador crie conta                            |
| **Atores**       | Prefeitura                                                          |
| **Pré-Condição** | Acesso ao app e à tela de cadastro                                  |
| **Pós-Condição** | Nova conta de colaborador criada e armazenada                      |

### Fluxo Principal

| Etapa | Descrição                                  |
|-------|--------------------------------------------|
| 1     | Usuário acessa a tela de cadastro          |
| 2     | Seleciona opção "Cadastrar como colaborador"|
| 3     | Sistema exibe formulário                   |
| 4     | Usuário preenche dados                     |
| 5     | Sistema valida e registra                  |

### Fluxo Alternativo

| Situação                         | Ação do Sistema                                   |
|----------------------------------|---------------------------------------------------|
| Dados já existem no sistema      | Cadastro é invalidado e não é registrado          |

### Fluxo de Exceção

| Situação              | Ação do Sistema         |
|-----------------------|-------------------------|
| Falha na validação    | Mensagem de erro exibida|

---

## UC 07 - Atender Chamado

| Item             | Descrição                                                                   |
|------------------|-----------------------------------------------------------------------------|
| **Função**       | Estipular prazo para concluir tarefa de chamado                            |
| **Atores**       | Prefeitura                                                                  |
| **Pré-Condição** | Pelo menos um chamado deve estar cadastrado                                |
| **Pós-Condição** | Usuário recebe o prazo estimado para atendimento                           |

### Fluxo Principal

| Etapa | Descrição                                                              |
|-------|------------------------------------------------------------------------|
| 1     | Prefeitura recebe o chamado                                            |
| 2     | Define logística interna                                               |
| 3     | Calcula prazo com base na logística                                   |
| 4     | Sistema registra prazo e notifica o usuário                           |

### Fluxo de Exceção

| Situação               | Ação do Sistema                         |
|------------------------|-----------------------------------------|
| Falha ao registrar prazo | Mensagem de erro exibida               |

---

## UC 08 - Alterar Status do Chamado

| Item             | Descrição                                                           |
|------------------|---------------------------------------------------------------------|
| **Função**       | Alterar o status de chamados                                        |
| **Atores**       | Prefeitura                                                          |
| **Pré-Condição** | Chamado cadastrado e em processo                                    |
| **Pós-Condição** | Status do chamado é atualizado para o usuário                       |

### Fluxo Principal

| Etapa | Descrição                                                         |
|-------|-------------------------------------------------------------------|
| 1     | Prefeitura seleciona um ou mais chamados                          |
| 2     | Atualiza status para: "em andamento", "concluído", ou "rejeitado"|
| 3     | Sistema registra e notifica o usuário                             |

### Fluxo de Exceção

| Situação                      | Ação do Sistema             |
|-------------------------------|-----------------------------|
| Falha na alteração de status  | Mensagem de erro exibida    |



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


