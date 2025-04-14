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
| UC_5: Realizar Cadastro Árvore   | 5                 | 1                 | 1         | 2                    | 13         | 1           | 13  | 18  | 6.5  |
| UC_6: Realizar Cadastro Colaborador | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_7: Atender Chamado            | 5                 | 1                 | 1         | 3                    | 11         | 1           | 11  | 18  | 5.5  |
| UC_8: Alterar Status Chamado     | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| **TOTAL**                        |                   |                   |           |                      |  |             |     |     |    **39.5**    |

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
| Esforço                        | 790             |
| Prazo                          | 25              |
| Custo do Processo              | R$55,300.00     |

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

![1](https://github.com/user-attachments/assets/65ba952a-a3d6-4eb9-87e9-8c719b008704)
![2](https://github.com/user-attachments/assets/c9c19422-de8b-447e-aaa0-562cbbea0a22)
![Captura de tela 2025-04-09 174319](https://github.com/user-attachments/assets/13c7fbab-0890-4cd0-aa1c-59dc6e062883)

