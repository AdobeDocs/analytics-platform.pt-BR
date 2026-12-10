---
title: Medidas de proteção do Customer Journey Analytics
description: Saiba mais sobre as medidas de proteção para o Customer Journey Analytics
solution: Customer Journey Analytics
feature: Administration
role: Admin
exl-id: f093ac54-7d31-449b-a441-a65856a1d535
TQID: 'https://experienceleague.adobe.com/vNCqAk1-4e34AJrXqzHJgrTDtly-FZTqOGRISjkX5Q8'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: e44e560d-5e5c-4a5f-9a87-eb8adbb817af
    internal-label: Calculated metrics
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ce4c06290385493708dee973ee69de87209ddd8e
workflow-type: tm+mt
source-wordcount: '2491'
ht-degree: 9%
---
# Medidas de proteção do Customer Journey Analytics

Este documento fornece limites para vários componentes do Customer Journey Analytics. Para obter medidas de proteção, parâmetros de escopo e direitos, consulte a [Descrição do Produto para o Customer Journey Analytics](https://helpx.adobe.com/br/legal/product-descriptions/customer-journey-analytics.html), a [Descrição do Produto para o Complemento do Adobe Analytics: Customer Journey Analytics](https://helpx.adobe.com/br/legal/product-descriptions/adobe-analytics-addon-customer-journey-analytics.html) ou a [Descrição do Produto para o Customer Journey Analytics B2B edition](https://helpx.adobe.com/br/legal/product-descriptions/customer-journey-analytics-b2b.html).

## Tipos de limite

Há dois tipos de limites padrão neste documento:

| tipo de grade de proteção | Descrição |
|----------|---------|
| **Medidas de proteção de desempenho (limite flexível)** | As medidas de proteção de desempenho são limites de uso relacionados ao escopo dos seus casos de uso. Ao exceder as medidas de proteção de desempenho, você pode enfrentar degradação e latência do desempenho. A Adobe não é responsável por essa degradação de desempenho. Os clientes que excederem consistentemente uma garantia de desempenho podem optar por licenciar capacidade adicional para evitar a degradação do desempenho. |
| **Medidas de proteção aplicadas pelo sistema (limite rígido)** | As medidas de proteção aplicadas pelo sistema são aplicadas pela interface do usuário ou API do Customer Journey Analytics. Esses são limites que você não pode exceder, pois a interface do usuário e a API o impedem de fazer isso ou retornam um erro. |

{style="table-layout:auto"}

Alguns dos recursos e seu valor associado para o limite dependem do pacote do Customer Journey Analytics ao qual você está habilitado.

>[!NOTE]
>
>Os valores descritos neste documento estão sujeitos a alterações com base em melhorias contínuas no produto. Verifique regularmente se há atualizações. Se você estiver interessado em saber mais sobre limites personalizados, entre em contato com o representante do Atendimento ao cliente.

## Consultas SQL ad-hoc

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Tempo limite de tentativa novamente | 90 | Proteção imposta pelo sistema | Número máximo de segundos antes de o mecanismo de relatórios responder que a solicitação demora muito para retornar resultados (possivelmente devido a outras solicitações simultâneas); é possível solicitar novamente. |
| Não tentar novamente o tempo limite | 600 | Proteção imposta pelo sistema | Número máximo de segundos antes do tempo limite de consultas Ad Hoc SQL. Caso contrário, o número máximo de segundos antes que os mecanismos de relatório relatem que a solicitação demorou muito para retornar resultados e não deve ser repetida. A solicitação provavelmente nunca retorna resultados devido a problemas no processo em segundo plano. |
| Métricas | 150 | Proteção imposta pelo sistema | Número máximo de métricas em uma solicitação. |
| Linhas de Saída de Consulta Interativa | 50.000 | Proteção imposta pelo sistema | Número padrão de linhas retornadas, a menos que especificado de outra forma. |

{style="table-layout:auto"}

## Projetos Analysis Workspace

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Linhas Visíveis por Tabela | 400 | Proteção imposta pelo sistema | Número máximo de linhas visíveis em qualquer tabela de forma livre em um projeto do Analysis Workspace. |
| Linhas Exportáveis por Tabela | 50.000 | Proteção imposta pelo sistema | Número máximo de linhas que podem ser exportadas por dimensão única. |
| Painéis por projeto | 15 | Proteção imposta pelo sistema | Número máximo de [painéis](../analysis-workspace/home.md#panels) por projeto. |
| Visualizações por painel | 25 | Proteção imposta pelo sistema | Número máximo de [visualizações](../analysis-workspace/home.md#visualizations) por painel. |
| Campos derivados por tabela de forma livre | 5 | Proteção imposta pelo sistema | Número máximo de campos derivados diferentes em uma única tabela de forma livre. |
| Comentários por projeto | 1.000 | Proteção imposta pelo sistema | Número máximo de comentários por projeto. |
| Respostas por comentário | 100 | Proteção imposta pelo sistema | Número máximo de respostas por comentário. |
| Imagens por comentário | 5 | Proteção imposta pelo sistema | Número máximo de imagens por comentário. |
| Tamanho da imagem | 2 | Proteção imposta pelo sistema | Tamanho máximo do upload por imagem em MB. |

{style="table-layout:auto"}


<!-- at flatview GA, add: - Dimension columns per freeform table - 5 - System-enforced guardrail - Maximum number of dimensions per freeform table. -->

<!--

## Attribution AI

| Name |  Value | Description | PD? |
|---|--:|---|:---:|
| Attribution AI models | 35 | Maximum number of Attribution AI Model per year to analyze the impact of up to an average of 60 independent touchpoints on a specified conversion event.  | ![check](/help/assets/icons/Checkmark.svg)  |
| Region based iterations | 10 | Maximum number of region-based iterations of each Attribution AI model. | ![check](/help/assets/icons/Checkmark.svg)  |
| Export Insights batches | 12 | Maximum number of export batches times the number of authorized Attribution AI Insights per year. | ![check](/help/assets/icons/Checkmark.svg) |

-->

## Públicos-alvo

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Segmentos de público | 20 | Proteção imposta pelo sistema | Número máximo de [segmentos](../components/segments/seg-overview.md) por público-alvo. |
| Número de identidades de público-alvo | 20 milhões | Proteção imposta pelo sistema | Número máximo de identidades por público-alvo. |
| Frequência de atualização do público-alvo | 4 | Proteção imposta pelo sistema | A frequência máxima em horas que um [público-alvo](../components/audiences/audiences-overview.md) pode ser atualizado. |
| Janela de pesquisa de atualização de público-alvo | 90 | Proteção imposta pelo sistema | Número máximo de dias para a janela de retrospectiva de atualização. |
| Atualização da data de expiração do público-alvo | 13 | Proteção imposta pelo sistema | Número máximo de meses em que o público-alvo deixa de ser atualizado a partir da data de criação. Os clientes podem estender isso por mais 13 meses. |
| Número de públicos-alvo atualizados | 75 - 150 | Proteção imposta pelo sistema | Número máximo de [públicos-alvo configurados para atualizar](/help/components/audiences/publish.md#audience-builder) em uma frequência agendada (atualizações únicas não contam para esse limite). O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |

{style="table-layout:auto"}

Consulte também [Medidas de proteção da Real-time Customer Data Platform](https://experienceleague.adobe.com/pt-br/docs/experience-platform/rtcdp/guardrails/overview) da Experience Platform.


## Expiração automatizada do conjunto de dados

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|:---:|
| Ordens de Serviço | 20 | Proteção imposta pelo sistema | Número máximo mensal de ordens de trabalho de expiração automatizadas do conjunto de dados. |

{style="table-layout:auto"}



## Conexões, Visualizações de dados, Projetos

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Projetos | 50.000 | Proteção imposta pelo sistema | Número máximo de projetos para uma organização. |
| Visualizações de dados por organização | 5.000 | Proteção imposta pelo sistema | Número máximo de [visualizações de dados](../data-views/data-views.md) para uma organização. |
| Visualizações de dados por conexão | 500-1000 | Proteção imposta pelo sistema | Número máximo de visualizações de dados para uma conexão. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Conjuntos de dados | 100 | Proteção imposta pelo sistema | Número máximo de [conjuntos de dados](https://experienceleague.adobe.com/docs/experience-platform/catalog/datasets/overview.html?lang=pt-BR) por conexão. |
| Conexões | 1000 | Proteção imposta pelo sistema | Número máximo de [conexões](../connections/overview.md) para uma organização. |
| Título da conexão | 500 | Proteção imposta pelo sistema | Número máximo de caracteres para um título de conexão. |
| Métricas | 5.000 | Proteção imposta pelo sistema | Número máximo de métricas em uma visualização de dados. |
| Dimensões | 5.000 | Proteção imposta pelo sistema | Número máximo de dimensões em uma visualização de dados. |
| Título da anotação | 100 | Proteção imposta pelo sistema | Número máximo de caracteres para um título de anotação. |
| Descrição da anotação | 250 | Proteção imposta pelo sistema | Número máximo de caracteres para uma descrição de anotação. |
| Campos de esquema | 10 | Proteção imposta pelo sistema | Número máximo de campos de esquema (sem incluir campos padrão) ao definir regras para um [campo derivado](../data-views/derived-fields/derived-fields.md). |
| Campos de pesquisa/perfil | 3 | Proteção imposta pelo sistema | Número máximo de campos de pesquisa ou de esquema de perfil dentro do número máximo de campos de esquema (sem incluir campos padrão) ao definir regras para um campo derivado. |
| Campos derivados | 100 - 500 | Proteção imposta pelo sistema | Número máximo de campos derivados por conexão. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |

{style="table-layout:auto"}


## Limites de transferência de dados

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Campos | 10.000 | Proteção imposta pelo sistema | Número máximo de propriedades ou campos por linha em um conjunto de dados. |
| Cadeias de Caracteres Exclusivas | 10 milhões - 1 bilhão | Proteção imposta pelo sistema | Número máximo de chaves exclusivas por conjunto de dados de pesquisa. Depende do pacote do Customer Journey Analytics (consulte Descrição do produto).<ul><li>Fundação: 10 milhões.</li><li>Select: 100 milhões</li><li>Prime: 250 milhões.</li><li>Ultimate: 1 bilhão</li><ul> |
| Linhas por pessoa | 1 milhão | Proteção imposta pelo sistema | Número máximo de linhas por ID de pessoa única em um determinado mês em uma conexão. |
| Linhas por dia | 2,5 bilhões | Proteção de desempenho | Número médio máximo de linhas por dia em uma conexão. |
| Linhas por conexão por ano | Varia de acordo com o data center atribuído (consulte a descrição para obter mais informações) | Proteção de desempenho | Limite de linha por ano em uma conexão. Os limites listados abaixo podem aumentar com o tempo, para permitir mais linhas por conexão. <p>O limite de linha varia dependendo do data center atribuído, da seguinte maneira:</p><ul><li>**EUA Azure (padrão para clientes dos EUA)**: aproximadamente 500 bilhões (cerca de 42 bilhões por mês)</li><li>**EUA AWS (disponível por solicitação para clientes dos EUA)**: aproximadamente 250 bilhões (cerca de 21 bilhões por mês)</li><li>**Amsterdã**: aproximadamente 250 bilhões (cerca de 21 bilhões por mês)</li><li>**Canadá**: aproximadamente 250 bilhões (cerca de 21 bilhões por mês)</li><li>**Todos os outros data centers**: 25 bilhões (cerca de 2 bilhões por mês)</li></ul><p>Se você espera exceder esses limites e deseja evitar problemas de degradação de desempenho, entre em contato com a equipe de conta da Adobe para discutir configurações alternativas.</p><p>As organizações podem escolher seu data center ao implementar inicialmente o AEP+Apps. Normalmente, essa decisão se baseia nos requisitos de residência de dados de cada cliente. Todos os casos de uso do AEP+Apps (não apenas volumes de linhas no Customer Journey Analytics) devem ser considerados ao escolher um data center.</p><p>Para obter informações sobre como visualizar a qual data center você está atribuído, consulte [locais de hospedagem do Customer Journey Analytics](/help/technotes/data-centers.md).</p> |
| Tamanho da linha | 2 | Proteção de desempenho / Proteção imposta pelo sistema | Tamanho médio em quilobytes por linha de dados assimilados na Customer Journey Analytics (limite flexível). Um limite estático para o tamanho da linha é determinado por medidas de proteção para a assimilação de dados no Experience Platform. |

{style="table-layout:auto"}

Consulte também [Medidas de proteção para assimilação de dados](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=pt-BR) do Experience Platform.


## Exportação de dados de destinos

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Exportação de dados | Total de armazenamentos autorizados do Data Lake | Proteção de desempenho | O Cliente pode usar a Exportação do conjunto de dados de destino para exportar os Dados do cliente no Data Lake até o Armazenamento total autorizado do Data Lake. |
| Conjuntos de dados disponíveis | Perfil e evento | Proteção imposta pelo sistema | Conjuntos de dados de Evento, Perfil ou Pesquisa criados na interface do usuário do Experience Platform após assimilar ou coletar dados por meio de Fontes, Web SDK, Mobile SDK, Conector de dados do Analytics e Audience Manager. |

{style="table-layout:auto"}

Consulte também [Medidas de proteção de exportação do conjunto de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/destinations/guardrails#dataset-exports) do Experience Platform


## Zona de aterrissagem de dados

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Zona de aterrissagem de dados por sandbox | 1 | Proteção imposta pelo sistema | Número máximo de zonas de aterrissagem de dados por sandbox. |
| Armazenamento de dados | 7 | Proteção imposta pelo sistema | Número máximo de dias em que os dados são armazenados na zona de aterrissagem de dados antes de serem excluídos. |

{style="table-layout:auto"}


## Compilação em campo

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Conjuntos de dados compilados | 5 - 50 | Proteção imposta pelo sistema | Número máximo de conjuntos de dados compilados por cliente. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Comprimento do preenchimento retroativo | 6 - 25 | Proteção imposta pelo sistema | Número máximo de meses de dados de preenchimento retroativo. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Janela de repetição / Frequência de repetição | 1/1 - 30/7 | Proteção imposta pelo sistema | Janela de pesquisa máxima em dias / Frequência de repetição. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |

{style="table-layout:auto"}


## Compilação baseada em gráfico

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Conjuntos de dados compilados | 15 - 50 | Proteção imposta pelo sistema | Número máximo de conjuntos de dados compilados por cliente. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Comprimento do preenchimento retroativo | 6 - 25 | Proteção imposta pelo sistema | Número máximo de meses de dados de preenchimento retroativo. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Janela de repetição / Frequência de repetição | 1/1 - 30/7 | Proteção imposta pelo sistema | Janela de pesquisa máxima em dias / Frequência de repetição. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |


## Compilação de pessoa B2B para conta

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Janela de repetição de curto prazo / Frequência de repetição | 7/7 | Proteção imposta pelo sistema | Janela de pesquisa em dias / frequência de repetição em dias. Toda semana, [a pessoa B2B para compilação de conta](../stitching/b2b/b2b-person-to-account-stitching.md#data-update-schedule) atualiza os dados dos últimos 7 dias. |
| Janela de repetição de longo prazo / Frequência de repetição | 3 a 6 meses/mês | Proteção imposta pelo sistema | Todos os meses, a pessoa B2B para compilação de conta atualiza os dados dos últimos 3 meses (Prime) ou 6 meses (Ultimate). |

{style="table-layout:auto"}


## Segmentos e métricas calculada

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Contêineres por segmento | 50 | Proteção imposta pelo sistema | Número máximo de containers por segmento. |
| Métricas por métrica calculada | 25 | Proteção imposta pelo sistema | Número máximo de métricas por métrica calculada. |
| Métricas e dimensões por segmento | 25 | Proteção imposta pelo sistema | Número máximo de métricas e dimensões exclusivas por segmento. |
| Contêineres aninhados por segmento | 10 | Proteção imposta pelo sistema | Número máximo de containers aninhados por segmento. |
| Regras por segmento | 100 | Proteção imposta pelo sistema | Número máximo de regras por segmento. |
| Comparações de strings por Dimension por segmento | 100 | Proteção imposta pelo sistema | Número máximo de comparações de cadeias de caracteres por dimensão por segmento. |
| Métricas calculadas | 50.000 | Proteção imposta pelo sistema | Número máximo de métricas calculadas para uma organização. |
| Segmentos | 50.000 | Proteção imposta pelo sistema | Número máximo de segmentos que você pode definir para uma organização. |
| Chamadas à APIs | 120 | Proteção imposta pelo sistema | Solicitações de API por minuto (12 solicitações a cada 6 segundos). |

{style="table-layout:auto"}


## Aplicativo móvel

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Ladrilhos | 16 | Proteção imposta pelo sistema | Número máximo de blocos por cartão de pontuação. |
| Segmentos | 10 | Proteção imposta pelo sistema | Número máximo de segmentos por cartão de pontuação. |
| Dimensões | 10 | Proteção imposta pelo sistema | Número máximo de dimensões por cartão de pontuação. |

{style="table-layout:auto"}

## Report Builder

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Tamanho do arquivo da pasta de trabalho | 5 | Proteção imposta pelo sistema | Tamanho máximo de arquivo em MB de uma pasta de trabalho agendada. |
| Blocos de Dados | 1000 | Proteção imposta pelo sistema | Número máximo de [blocos de dados](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=pt-BR) por pasta de trabalho. |
| Métricas | 20 | Proteção imposta pelo sistema | Número máximo de métricas por bloco de dados. |
| Intervalo de datas | 13 | Proteção imposta pelo sistema | Número máximo de meses que um intervalo de datas pode abranger por bloco de dados. |
| Linhas | 50.000 | Proteção imposta pelo sistema | Número máximo de linhas por bloco de dados. |

{style="table-layout:auto"}


## Exportação de tabela completa

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Linhas por Relatório | 3 milhões - 300 milhões | Proteção imposta pelo sistema | Número máximo de linhas de relatório por relatório. O valor varia dependendo do pacote do Customer Journey Analytics (consulte Descrição do produto). |
| Dimensões por tabela | 10 | Proteção imposta pelo sistema | Número máximo de dimensões por tabela. |
| Métricas por tabela | 10 | Proteção imposta pelo sistema | Número máximo de métricas por tabela. |
| Frequência de programação | 1 | Proteção imposta pelo sistema | As exportações podem ser agendadas uma vez (1) por dia ou em um agendamento mais longo (por exemplo: uma vez a cada 2 dias ou semanalmente). |

{style="table-layout:auto"}


## Métricas compartilhadas e dimensões compartilhadas

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Biblioteca compartilhada | 1 | Proteção imposta pelo sistema | Número máximo de bibliotecas compartilhadas para uma conexão. |
| Métricas compartilhadas | 10.000 | Proteção imposta pelo sistema | Número máximo de métricas compartilhadas por biblioteca compartilhada. |
| Dimensões compartilhadas | 10.000 | Proteção imposta pelo sistema | Número máximo de dimensões compartilhadas por biblioteca compartilhada. |

{style="table-layout:auto"}


## Data Insights Agent

<!-- FOLLOW-UP: Data Insights Agent has been replaced by Coworker, but the data view setting is still in the UI. Confirm with the SME whether this guardrail still applies. -->

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Visualizações de dados | 50 | Proteção imposta pelo sistema | Número máximo de visualizações de dados que podem ser habilitadas para a Data Insights Agent. Quando mais visualizações de dados são ativadas, somente as visualizações de dados mais usadas ficam disponíveis para a Data Insights Agent. Essa proteção não afeta as [medidas de proteção que definem o número máximo de visualizações de dados que você pode definir para uma conexão ou dentro da sua organização](#connections-data-views-projects). |


## Customer Journey Analytics B2B Edition

| Nome | Valor | Tipo de limite | Descrição |
|---|--:|---|---|
| Linhas a Comunicar do Perfil Empresarial (BPP) | 1 milhão | Proteção de desempenho | Média de linhas reportáveis por 1000 perfis de empresários reportáveis. |
| Linhas Relatáveis por Conta | 1 milhão - 3 milhões | Proteção de desempenho | Número máximo de linhas reportáveis por conta em um determinado mês (limite flexível). |


## Latências

>[!NOTE]
>
>Os tempos de processamento abaixo são medidas de proteção, não contratos de nível de serviço (SLAs). A latência varia dependendo da configuração do cliente, dos volumes de dados e dos aplicativos do consumidor. Os tempos de processamento real geralmente são mais rápidos. Consulte seu contrato com a Customer Journey Analytics para obter os termos contratuais e SLAs específicos. Consulte [Medidas de proteção para assimilação de dados](https://experienceleague.adobe.com/docs/experience-platform/ingestion/guardrails.html?lang=pt-BR) do Experience Platform para obter mais informações.

| Fluxo de dados | Latência esperada |
|---|---|
| Adobe Analytics para o Adobe Analytics Source Connector (habilitado para A4T) | &lt; 30 minutos |
| Conector do Adobe Analytics Source para Perfil do cliente em tempo real (A4T não ativado) | &lt; 2 minutos |
| Conector do Adobe Analytics Source para Perfil do cliente em tempo real (habilitado para A4T) | &lt; 30 minutos |
| Assimilação de dados no Data Lake pela Edge Network ou Assimilação de streaming | &lt; 60 minutos |
| Assimilação de dados no Data Lake pelo Adobe Analytics Source Connector | &lt; 2,25 horas |
| Assimilação de dados no Customer Journey Analytics a partir do Data Lake | &lt; 90 minutos |
| Costura (recurso opcional; consulte [Visão geral da compilação](../stitching/overview.md) para obter mais informações) | &lt; 4 horas |
| Preenchimento retroativo do Adobe Analytics Source Connector de menos de 10 bilhões de eventos (máximo de 13 meses de dados históricos) | &lt; 4 semanas |
| Publicação de público-alvo no perfil do cliente em tempo real, incluindo a criação automática do segmento de transmissão e permitindo que o segmento esteja pronto para receber os dados. | aprox. 60 minutos |
| Frequência de atualização para públicos | Atualize a cada 4 horas, diariamente, semanalmente, mensalmente. |

| Latências do relatório em tempo real | Latência esperada |
|---|---|
| Edge Network SDK/APIs na Edge Network | &lt; 7 minutos |
| Conectores de transmissão | &lt; 17 minutos |
| Conector de origem do Adobe Analytics | &lt; 17 minutos |
| Outros conectores de origem (incluindo dados em lote) | &lt; 25 horas |

{style="table-layout:auto"}
