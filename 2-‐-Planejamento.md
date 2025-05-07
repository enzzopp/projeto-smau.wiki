# 🔹 HU / Backlog

| ID | Detalhes |
|----------------|----------|
| HU01 | Como prefeitura, quero ter uma predição de quedas de árvores baseada nos dados de saúde da árvore. |
| HU02 | Como prefeitura, quero cadastrar as árvores presentes na cidade de São Paulo. |
| HU03 | Como prefeitura, quero realizar a atualização do status das árvores previamente cadastradas. |
| HU04 | Como prefeitura, quero relatórios sobre a situação da arborização e das podas realizadas na cidade. |
| HU05 | Como usuário cidadão, quero abrir solicitações/chamados de podas de árvores e/ou retirada de árvores caídas. |
| HU06 | Como prefeitura, quero receber solicitações/chamados de usuários cidadãos sobre a manutenção e situação geral das árvores de determinada região. |
| HU07 | Como usuário cidadão, quero receber alertas de risco sobre quedas de árvores. |
| HU08 | Como usuário prefeitura do sistema, quero emitir alertas de queda de árvores para usuários cidadãos. |
| HU09 | Como usuário do sistema e prefeitura, quero acessar e visualizar o mapa interativo do status e informações arbóreo. |
| HU10 | Como cidadão, eu quero me cadastrar no sistema da SMAU. |
| HU11 | Como prefeitura, quero me cadastrar no sistema da SMAU com perfil de administrador. |
- [Detalhamento Histórias do Usuário](https://github.com/enzzopp/projeto-smau/wiki/2.1-%E2%80%90-Detalhamento-Planejamento#avalia%C3%A7%C3%A3o-hist%C3%B3rias-de-usu%C3%A1rio)
- [Detalhamento Priorização Histórias do Usuário](https://github.com/enzzopp/projeto-smau/wiki/2.1-%E2%80%90-Detalhamento-Planejamento#avalia%C3%A7%C3%A3o-prioriza%C3%A7%C3%A3o-hist%C3%B3rias-de-usu%C3%A1rio)

# 🔹 Estimativas de Complexidade
![image](https://github.com/user-attachments/assets/8bbb8c94-84a6-4772-ab0c-db518a38bd89)

## Casos de Uso (UC)

| UC                              | Tipo de interação | Regras de Negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | Pontos Ajustados (PA)  | Dimensões de Ambiente(DA)  | PUC  |
|----------------------------------|-------------------|-------------------|-----------|----------------------|------------|-------------|-----|-----|------|
| UC_1: Visualizar Mapa Arbóreo    | 6                 | 1                 | 2         | 1                    | 10         | 1           | 10  | 18  | 5.0  |
| UC_2: Visualizar informações da Árvore | 5                 | 1                 | 2         | 1                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_3: Realizar Cadastro Usuário  | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_4: Abrir Chamado              | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_5: Realizar Cadastro Árvore   | 5                 | 1                 | 1         | 2                    | 9         | 1           | 9  | 18  | 4.5 |
| UC_6: Realizar Cadastro Colaborador | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_7: Atender Chamado            | 5                 | 1                 | 1         | 3                    | 10         | 1           | 10  | 18  | 5  |
| UC_8: Alterar Status Chamado     | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| **TOTAL**                        |                   |                   |           |                      |  |             |     |     |    **37**    |

- [Detalhamento Estimativas de Complexidade](https://github.com/enzzopp/projeto-smau/wiki/2.1-%E2%80%90-Detalhamento-Planejamento#avalia%C3%A7%C3%A3o-hist%C3%B3rias-de-usu%C3%A1rio---crit%C3%A9rios-de-aceita%C3%A7%C3%A3o)

## Dados

| Dados                          | Valor           |
|---------------------------------|-----------------|
| PUC (h/PUC)                    | 20              |
| Valor Horas                    | R$70.00         |
| Quantidade de Pessoas          | 4               |
| Jornada                        | 8               |



## Dados Finais

| Dados                          | Valor           |
|---------------------------------|-----------------|
| Esforço                        | 740             |
| Prazo                          | 23              |
| Custo do Processo              | R$51,800.00     |

# 🔹 Riscos
### Pessoa/Cliente
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------| 
| RISC0 | Falta de cooperação da prefeitura no mapeamento das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC1 | Falta de zeladoria da prefeitura no manutenção das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC2 | Imprecisão na atualização nos status das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC3 | Falta de Interação da comunidade. | Pessoa/Cliente | Média | Médio | Média

### Tecnologia
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------|
| RISC4 | Instabilidade das API's. | Tecnologia | Alta | Alto | Alta
| RISC5 | Versionamento de API's | Tecnologia | Média | Baixo | Baixa
| RISC6 | Instabilidade nos serviços de banco de dados na nuvem. | Tecnologia | Média | Alto | Alta

### Projeto
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------| 
| RISC7 | Atraso no cronograma definido. | Projeto | Baixa | Alto | Média
| RISC8 | Ataques Cibernéticos. | Projeto | Média | Alto | Alta
| RISC9 | Alto orçamento financeiro. | Projeto | Média | Médio | Média

## 🔹 Plano de Mitigação de Riscos
### Pessoa/Cliente

| ID    | Ação de Mitigação (Probabilidade)                                                                 | Ação de Mitigação (Impacto)                                                                 |
|-------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| RISC0 | Estabelecer um canal de comunicação direto e recorrente com representantes da prefeitura.         | Criar plano alternativo de mapeamento com apoio da comunidade ou ferramentas de geolocalização. |
| RISC1 | Formalizar parcerias e acordos com a prefeitura com responsabilidades bem definidas.              | Desenvolver um plano de manutenção emergencial com ONGs ou voluntários locais.              |
| RISC2 | Implementar sistema de verificação e auditoria de dados com frequência regular.                   | Utilizar sensores ou imagens de satélite para validação independente dos status.            |
| RISC3 | Promover campanhas educativas e gamificadas para engajamento da comunidade.                       | Criar incentivos para participação comunitária em ações e decisões.                         |

### Tecnologia

| ID    | Ação de Mitigação (Probabilidade)                                                        | Ação de Mitigação (Impacto)                                                                 |
|-------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| RISC4 | Monitorar APIs com ferramentas de observabilidade e alertas em tempo real.                | Ter fallback local ou cache de dados críticos para continuidade mínima do serviço.           |
| RISC5 | Documentar versões e seguir boas práticas de versionamento semântico (semver).            | Utilizar arquitetura modular para minimizar o impacto de mudanças nas APIs.                 |
| RISC6 | Escolher provedores com alta confiabilidade e redundância.                                | Criar backups regulares e plano de contingência para recuperação rápida dos dados.           |

### Projeto

| ID    | Ação de Mitigação (Probabilidade)                                                              | Ação de Mitigação (Impacto)                                                                |
|-------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| RISC7 | Realizar gestão ágil com entregas contínuas e revisão frequente do cronograma.                | Priorizar entregas essenciais e ter um plano de replanejamento estruturado.                |
| RISC8 | Adotar práticas de segurança desde o início (DevSecOps) e realizar testes periódicos.         | Ter um plano de resposta a incidentes e backups protegidos contra ataques.                 |
| RISC9 | Monitorar os custos com ferramentas de gestão orçamentária e revisões periódicas.             | Definir escopo mínimo viável e alternativas de menor custo para entregas críticas.         |


## 🔹 Plano de Contingência de Riscos

### Pessoa/Cliente

| ID    | Plano de Contingência                                                                                  |
|-------|--------------------------------------------------------------------------------------------------------|
| RISC0 | Utilizar dados públicos disponíveis e realizar mutirões comunitários para mapeamento manual.          |
| RISC1 | Firmar parcerias emergenciais com empresas privadas ou ONGs para garantir manutenção mínima.          |
| RISC2 | Criar força-tarefa para auditoria manual periódica dos status críticos das árvores.                   |
| RISC3 | Contratar agentes comunitários ou influenciadores locais para mobilizar e engajar a população.        |

### Tecnologia

| ID    | Plano de Contingência                                                                                  |
|-------|--------------------------------------------------------------------------------------------------------|
| RISC4 | Redirecionar temporariamente o sistema para APIs alternativas ou modo offline até a estabilidade.     |
| RISC5 | Restaurar versão estável anterior das APIs e comunicar rollback aos usuários rapidamente.              |
| RISC6 | Migrar para um provedor de nuvem secundário previamente configurado e ativar recuperação de desastres.|

### Projeto

| ID    | Plano de Contingência                                                                                  |
|-------|--------------------------------------------------------------------------------------------------------|
| RISC7 | Reprogramar o cronograma com foco no MVP e negociar prazos com stakeholders.                          |
| RISC8 | Isolar sistemas afetados, restaurar backups seguros e acionar equipe de resposta a incidentes.        |
| RISC9 | Redefinir o escopo do projeto priorizando entregas de maior valor e renegociar orçamento.             |


# 🔹 Cronograma
![image](https://github.com/user-attachments/assets/4260ba08-6036-4ebc-a116-3aac892f75b2)

![image](https://github.com/user-attachments/assets/2f9c0978-5835-4508-873d-871c550d7edd)

## 🔹Quadro Kanban

![image](https://github.com/user-attachments/assets/d9fca4e8-bbda-4d17-a3e2-3a74a03399fd)


# Gestão de Configuração do Projeto
---
## Nome e Especificação dos ICs

| ID do IC | Nome                        | Descrição                                                                                     | Justificativa                                                                                 |
|---------|-----------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| IC01    | Canvas do Projeto           | Definir de forma visual e resumida os principais elementos iniciais do projeto               | Justificativa, objetivos, stakeholders, entregas etc.                                       |
| IC02    | Quadro Kanban               | Controlar o andamento das tarefas e organizar visualmente as atividades do projeto           | Organização e acompanhamento de tarefas                                                     |
| IC03    | Cronograma                  | Planejar e acompanhar os prazos de execução de cada fase do projeto                          | Gerenciar prazos e etapas                                                                   |
| IC04    | Modelo de Processo As Is    | Representar o processo atual antes da implementação do sistema                               | Compreender o estado atual do processo                                                      |
| IC05    | Modelo de Processo To Be    | Representar o processo futuro, após a implantação do sistema                                 | Visualizar melhorias e mudanças esperadas                                                   |
| IC06    | Diagrama de Casos de Uso    | Representar graficamente as interações dos usuários com o sistema                            | Identificar funcionalidades e atores do sistema                                             |
| IC07    | Requisitos Não Funcionais   | Documentar características do sistema como desempenho, segurança, usabilidade, etc.          | Garantir qualidade e restrições técnicas do sistema                                         |
| IC08    | Regras de Negócio           | Definir formalmente as regras que o sistema deve respeitar                                   | Atender às necessidades e restrições do negócio                                             |
| IC09    | Product Backlog             | Listar e priorizar as funcionalidades que precisam ser desenvolvidas                         | Planejamento ágil e gerenciamento de escopo                                                 |
| IC10    | GitHub                      | Repositório e acompanhamento de todo o projeto                                                | Controle de versão e colaboração                                                            |
| IC11    | Controle de Riscos          | Listar todos os riscos do projeto junto a possíveis soluções                                 | Antecipar e mitigar problemas                                                               |
| IC12    | Estimativas do Projeto      | Saber em média quanto será gasto e quantas horas serão necessárias                           | Planejamento de custos e tempo                                                              |
| IC13    | Histórias de Usuário        | Entender o que o usuário irá realizar dentro do aplicativo                                   | Capturar expectativas do usuário                                                            |
| IC14    | Tarefas de Processo         | Detalhar o que cada tarefa será realizada no aplicativo                                      | Descrever atividades específicas no sistema                                                 |
| IC15    | Especificações de Casos de Uso | Explicar cada interação do usuário com o sistema                                           | Detalhamento funcional das interações                                                      |
| IC16    | Operações Candidatas        | Listar todas as operações realizadas pelo sistema                                            | Identificar funcionalidades possíveis                                                       |
| IC17    | Operações Agrupadas         | Agrupar todas as operações em serviços do sistema                                            | Organização funcional e estrutural                                                         |
| IC18    | Camada de Serviço           | Representar os serviços do sistema e suas interligações                                      | Visualizar arquitetura de serviços                                                          |
| IC19    | Análise de Gap              | Verificar se alguma operação do sistema já foi realizada anteriormente ou se ainda não existe| Avaliar lacunas entre o estado atual e o desejado                                           |



## Baseline Estabelecida

**Data de criação**
- **10/03/2025**

**Artefatos**
- GitHub Wiki

**Responsáveis pela aprovação de IC's**
- Gestor
- Product Owner
- Professora Orientadora

**Controle de Alterações a partir da Baseline**

Qualquer modificação nos artefatos incluídos nesta baseline deverá:
- Ser registrada formalmente como uma solicitação de mudança.
- Seguir as etapas descritas no Processo de Controle de Mudanças.
- Ser aprovada pela equipe e pela orientadora antes da implementação.
---

## Descrição das Alterações e Controle de Versão

As alterações dos Itens de Configuração (ICs) foram registradas no **GitHub**.  
A cada modificação, foi usado o recurso de **versionamento** para descrever as mudanças revisões realizadas. Esse recurso é fornecido pelo próprio GitHub Wiki.  


---


## Controle de Mudanças

![controle_mudancas_diagrama](https://github.com/user-attachments/assets/1d60ce2d-c09a-4f3a-89a9-5cdbe328d8fc)


Durante a execução do projeto, adotamos práticas estruturadas de controle e acompanhamento de mudanças, assegurando que qualquer alteração nos artefatos fosse devidamente registrada, avaliada e implementada com segurança. O processo seguiu as seguintes etapas:

1. **Registrar Mudanças**  
As solicitações de mudança surgiram a partir de revisões realizadas por especialistas ou de ajustes identificados pela própria equipe durante o desenvolvimento.

2. **Avaliar Mudança**  
Cada proposta foi analisada para compreender o escopo da alteração e determinar quais artefatos do projeto seriam impactados. Isso cabe a gestor(a) do projeto realizar a avaliação em conjunto com o time.

3. **Estimar prazo e custo**  
Avaliamos os possíveis impactos da mudança em outros documentos, funcionalidades e prazos, garantindo uma visão completa antes da execução. Executado pelo Gestor(a) e Product Owner.

4. **Acompanhar Status da Solicitação de Mudança**
Aguardar o retorno da atividade anterior para continuidade da tarefa ou não (passo 3).

5. **Execução da Mudança**  
Após aprovação, a alteração foi implementada pela equipe, com a devida atualização dos documentos ou funcionalidades afetadas. Todas as modificações foram registradas no **GitHub**. (Equipe em geral)

6. **Revisão da Mudança**  
Após a implementação, as alterações passaram por uma revisão para assegurar que foram aplicadas corretamente e não geraram efeitos colaterais indesejados. (Orientadora do Projeto)

---

## Execução de Auditorias de GCS

Durante o desenvolvimento do projeto, realizamos auditorias de configuração com o objetivo de garantir a conformidade dos artefatos armazenados no repositório do GitHub. Essas auditorias buscaram assegurar que:

- As baselines estavam alinhadas com os padrões estabelecidos e os requisitos definidos no projeto.

- Todos os Itens de Configuração (ICs) necessários estavam presentes, atualizados e devidamente organizados no repositório.

- A estrutura dos documentos e artefatos mantinha consistência em relação ao que foi planejado e desenvolvido nas diferentes fases do projeto.

---




