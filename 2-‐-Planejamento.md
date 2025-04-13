## 🔹 HU / Backlog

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

## 🔹 Estimativas
## Casos de Uso (UC)

| UC                              | Tipo de interação | Regras de Negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA  | DA  | PUC  |
|----------------------------------|-------------------|-------------------|-----------|----------------------|------------|-------------|-----|-----|------|
| UC_1: Visualizar Mapa Arbóreo    | 6                 | 1                 | 2         | 1                    | 10         | 1           | 10  | 18  | 5.0  |
| UC_2: Visualizar informações da Árvore | 5                 | 1                 | 2         | 1                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_3: Realizar Cadastro Usuário  | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_4: Abrir Chamado              | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_5: Realizar Cadastro Árvore   | 5                 | 1                 | 1         | 6                    | 13         | 1           | 13  | 18  | 6.5  |
| UC_6: Realizar Cadastro Colaborador | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| UC_7: Atender Chamado            | 5                 | 1                 | 1         | 4                    | 11         | 1           | 11  | 18  | 5.5  |
| UC_8: Alterar Status Chamado     | 5                 | 1                 | 1         | 2                    | 9          | 1           | 9   | 18  | 4.5  |
| **TOTAL**                        |                   |                   |           |                      |  |             |     |     |    **39.5**    |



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

## 🔹 Riscos
## Pessoa/Cliente
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------| 
| RISC0 | Falta de cooperação da prefeitura no mapeamento das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC1 | Falta de zeladoria da prefeitura no manutenção das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC2 | Imprecisão na atualização nos status das árvores. | Pessoa/Cliente | Média | Alto | Alta
| RISC3 | Falta de Interação da comunidade. | Pessoa/Cliente | Média | Médio | Média

## Tecnologia
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------|
| RISC4 | Instabilidade das API's. | Tecnologia | Alta | Alto | Alta
| RISC5 | Versionamento de API's | Tecnologia | Média | Baixo | Baixa
| RISC6 | Instabilidade nos serviços de banco de dados na nuvem. | Tecnologia | Média | Alto | Alta

## Projeto
| ID | Descrição | Fonte | Probabilidade | Impacto | Importância
|--------------|-------------------|-----------------|-------------| ----------- |-------------| 
| RISC7 | Atraso no cronograma definido. | Projeto | Baixa | Alto | Média
| RISC8 | Ataques Cibernéticos. | Projeto | Média | Alto | Alta
| RISC9 | Alto orçamento financeiro. | Projeto | Média | Médio | Média

## 🔹 Cronograma