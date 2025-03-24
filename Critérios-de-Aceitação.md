## RF01 – Previsão de Quedas de Árvores

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF01                | HU01 – Como prefeitura, eu quero ter uma predição de quedas de árvores baseada nos dados de saúde da árvore. | Dado | Que o usuário (funcionário da prefeitura) tenha acessado ao sistema como administrador. |
|                     |                     | Quando | O usuário (funcionário da prefeitura) acessar o menu de predição do sistema. |
|                     |                     | Então | O sistema deve mostrar um menu contendo os dados de previsão de quedas de árvores. |

## RF02 – Cadastro de Árvores

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF02                | HU02 – Como prefeitura, eu quero cadastrar as árvores presentes na cidade de São Paulo. | Dado | Que o usuário (funcionário da prefeitura) tenha acessado ao sistema como administrador. |
|                     |                     | Quando | A prefeitura acessa a página de login. |
|                     |                     | Então | O sistema deve mostrar um menu contendo os dados de previsão de quedas de árvores. |

## RF03 – Gerenciamento de Árvores

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF03                | HU03 – Como prefeitura, eu quero realizar a atualização do status das árvores previamente cadastradas. | Dado | Que o usuário (funcionário da prefeitura) tenha acessado ao sistema como administrador. |
|                     |                     | Quando | A prefeitura acessar o menu de árvores cadastradas. |
|                     |                     | Então | O sistema deve mostrar um menu contendo as árvores cadastradas e um botão para edição do status. |

## RF04 – Relatórios sobre Arborização e Podas

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF04                | HU04 - Como prefeitura, eu quero relatórios sobre a situação da arborização e das podas realizadas na cidade. | Dado | Que a prefeitura tenha acessado o sistema como administrador. |
|                     |                     | Quando | A prefeitura acessar o menu de relatórios. |
|                     |                     | Então | O sistema deve mostrar um dashboard contendo informações detalhadas sobre a situação das árvores, bem como o status das podas realizadas na cidade. |

## RF05 – Abertura de Solicitações/Chamados

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF05                | HU05 – Como usuário cidadão, quero abrir solicitações/chamados de podas de árvores e/ou retirada de árvores caídas. | Dado | Que ambos os usuários estejam cadastrados no sistema da SMAU e que a mecânica de abertura e envio de solicitações/chamados esteja disponível. |
|                     | HU06 – Como prefeitura, quero receber solicitações/chamados de usuários cidadãos sobre a manutenção e situação geral das árvores de determinada região. | Quando | Houver árvores caídas, com necessidade de poda, ou qualquer outra ocorrência de assistência para o manejo das árvores. |
|                     |                     | Então | O sistema recebe e envia a solicitação/chamado feito pelo usuário cidadão para o usuário prefeitura. |

## RF06 – Notificação de Alertas de Risco

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF06                | HU07 – Como usuário cidadão, quero receber alertas de risco sobre quedas de árvores. | Dado | Que ambos os usuários estejam cadastrados no sistema da SMAU e que a mecânica de emissão e envio de alertas esteja disponível. |
|                     | HU08 – Como usuário prefeitura do sistema, quero emitir alertas de queda de árvores para usuários cidadãos. | Quando | Houver risco de queda de árvores, a prefeitura emite o alerta de risco. |
|                     |                     | Então | O sistema envia o alerta de risco para o usuário cidadão. |

## RF07 – Mapa Interativo do Status Arbóreo

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF07                | HU10 – Como usuário do sistema e prefeitura, quero acessar e visualizar o mapa interativo do status e informações arbóreo. | Dado | Que o usuário está acessando o sistema da SMAU e tem um mapa interativo disponível com visualização das informações das árvores previamente cadastradas |
|                     |                     | Quando | O usuário clicar na página de mapa interativo. |
|                     |                     | Então | O sistema permitirá que o usuário acesse e visualize o mapa interativo. |

## RF08 – Cadastro do Usuário

| Requisito Funcional | História de Usuário | Critério de Aceitação | Detalhe |
|---------------------|---------------------|-----------------------|---------|
| RF08                | HU11 – Como cidadão, eu quero me cadastrar no sistema da SMAU. | Dado | Que o usuário está acessando o sistema da SMAU e pode se cadastrar. |
|                     | HU12 – Como prefeitura, quero me cadastrar no sistema da SMAU com perfil de administrador. 
                                            | Quando | O usuário clicar na página de cadastro. |
|                     |                     | Então | O sistema permitirá que o usuário crie um perfil de cadastro. |
