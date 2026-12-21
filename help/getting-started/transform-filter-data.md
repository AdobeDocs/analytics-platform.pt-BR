---
title: Transformar e filtrar dados para o Customer Journey Analytics
description: Compare as opções para transformar e filtrar dados no Experience Platform e no Customer Journey Analytics e saiba quais alterações se aplicam aos dados históricos.
feature: Basics
role: Admin
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '1185'
ht-degree: 8%
---
# Transformar e filtrar dados

É possível transformar e filtrar dados em vários pontos entre o momento em que os dados são coletados na Adobe Experience Platform e a exibição dos relatórios no Customer Journey Analytics.

As opções **Transformar** alteram ou adicionam valores. As opções de **Filtrar** roteiam, removem ou ocultam linhas.

Quando você faz uma alteração, determina o seguinte:

* **Dados afetados**: se a alteração se aplica aos dados que você já coletou (dados históricos) ou apenas aos novos dados (dados progressivos)
* **Aplicativos afetados**: se a alteração está disponível para outros aplicativos da Experience Platform ou somente para o Customer Journey Analytics

## Entender as opções de transformação e filtragem {#compare}

O diagrama a seguir mostra as opções para transformar e filtrar dados no Experience Platform e no Customer Journey Analytics, e onde cada opção se aplica. Cada número corresponde a uma linha na tabela que segue o diagrama.

![Diagrama de 12 opções numeradas para transformar ou filtrar dados, colocado onde cada uma se aplica no Experience Platform e no Customer Journey Analytics.](assets/data-transform-filter-options.png){zoomable="yes"}

A tabela a seguir lista cada opção na ordem do fluxo de dados, desde a coleção até os relatórios.

| # | Opção | O que ele faz | Em que | Tipo | Aplicável a |
| --- | --- | --- | --- | --- | --- |
| 1 | [Detecção de bot da sequência de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/datastreams/bot-detection) | Adiciona uma pontuação de bot a cada evento coletado pela Edge Network. | Edge Network | Transformar | Somente dados progressivos |
| 2 | [Configurações de Fluxo de Dados Dinâmico](https://experienceleague.adobe.com/pt-br/docs/experience-platform/datastreams/configure-dynamic-datastream) | Descarta eventos ou os encaminha para outros conjuntos de dados ou serviços com base em regras. | Edge Network | Filtro | Somente dados progressivos |
| 3 | [Preparação de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/data-prep/home) | Mapeia e transforma valores de campo antes que sejam gravados em um conjunto de dados. | Edge Network ou conectores de origem | Transformar | Somente dados progressivos |
| 4 | [Distiller de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/query/data-distiller/overview) | Usa SQL para gravar dados transformados em novos conjuntos de dados. Exige o complemento Data Distiller. | Data lake | Transformar | Dados históricos e progressivos, gravados em um novo conjunto de dados |
| 5 | [Filtrar em Conexões](/help/connections/create-connection.md#enable-row-filtering) (Beta) | Exclui linhas de evento que não correspondem às suas condições antes de serem assimiladas. | Conexão | Filtro | Avançar apenas dados, a menos que o Adobe execute um preenchimento retroativo |
| 6 | [Filtragem por consentimento](/help/connections/consent-reporting-filtering/consent-overview.md#consent-filtering) | Exclui pessoas que não correspondem às políticas de consentimento aplicáveis antes que seus dados sejam assimilados. Exige o Adobe Healthcare Shield ou o Privacy &amp; Security Shield. | Conexão | Filtro | Somente dados progressivos |
| 7 | [Dados de pesquisa](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md) | Adiciona campos a eventos ao corresponder um campo chave a um conjunto de dados de pesquisa. | Conexão | Transformar | Dados históricos e progressivos |
| 8 | [Campos derivados](/help/data-views/derived-fields/derived-fields.md) | Substitui, combina ou classifica valores de campo com regras. | Exibição de dados | Transformar | Dados históricos e progressivos |
| 9 | [Configurações de componente](/help/data-views/component-settings/overview.md) | Formata ou agrupa valores e define persistência e atribuição. | Exibição de dados | Transformar | Dados históricos e progressivos |
| 10 | [Incluir/excluir valores](/help/data-views/component-settings/include-exclude-values.md) | Limita uma dimensão ou métrica a valores que correspondem aos seus critérios. | Exibição de dados | Filtro | Dados históricos e progressivos |
| 11 | [Segmentos de visualização de dados](/help/data-views/create-dataview.md#segment-settings) | Inclui ou exclui dados em cada relatório que usa a visualização de dados. | Exibição de dados | Filtro | Dados históricos e progressivos |
| 12 | [Segmentos](/help/components/segments/seg-overview.md) | Filtra uma solicitação de painel, visualização ou API. | Workspace e APIs | Filtro | Dados históricos e progressivos |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm "Applies to" for Data Distiller, Lookup data, and Component settings. -->

## Decidir quando usar cada opção de transformação e filtragem {#choose}

Considere as seguintes vantagens e limitações ao decidir quais opções usar para transformação e filtragem de dados.

>[!TIP]
>
>As opções no nível da visualização de dados são as mais flexíveis para transformar e filtrar dados, pois todas as configurações selecionadas ou alteradas em uma visualização de dados são retroativas e não destrutivas. Em outras palavras, as alterações na visualização de dados não alteram permanentemente os dados subjacentes.
>
>No entanto, cada opção tem suas próprias vantagens e limitações.

| Em que | Usar quando | Vantagens | Limitações |
| --- | --- | --- | --- |
| Exibição de dados<ul><li>Campos derivados</li><li>Configurações de componente</li><li>Incluir/excluir valores</li><li>Segmentos de visualização de dados</li></ul> | Você deseja que a alteração seja aplicada a todos os relatórios que usam a visualização de dados, incluindo dados históricos. | <ul><li>Aplica-se a dados históricos e progressivos sem alterar os conjuntos de dados existentes.</li><li>É possível alterar ou remover opções a qualquer momento sem reprocessar os dados.</li></ul> | <ul><li>Somente os relatórios que usam a visualização de dados verão a alteração.</li><li>Campos derivados complexos podem retardar relatórios. Se isso acontecer, mova a lógica para o Preparo de dados ou um conjunto de dados de pesquisa. Para obter orientação, consulte [Diretrizes de campos derivados](/help/use-cases/data-views/derived-fields/guidelines.md).</li></ul> |
| Conexão (filtragem)<ul><li>Filtrar em Conexões</li><li>Filtragem de consentimento</li></ul> | Você deseja manter os dados fora do Customer Journey Analytics. | <ul><li>Reduz a quantidade de dados assimilados na Customer Journey Analytics.</li><li>Ajuda a atender aos requisitos de consentimento.</li></ul> | <ul><li>Aplica-se somente a dados progressivos (um novo filtro de linha se aplica a dados históricos somente se o Adobe executar um preenchimento retroativo).</li><li>Não é possível recuperar dados excluídos removendo o filtro.</li></ul> |
| Conexão (dados de pesquisa)<ul><li>Dados de pesquisa</li></ul> | Você deseja adicionar atributos de um conjunto de dados separado, como detalhes do produto ou da campanha, aos seus eventos. | <ul><li>Aplica-se a dados históricos e progressivos sem alterar os conjuntos de dados do evento.</li><li>Podem substituir campos derivados complexos que retardam relatórios.</li></ul> | <ul><li>Requer um campo de chave que corresponda a um campo em seu conjunto de dados de evento.</li><li>Os valores de pesquisa não são baseados em tempo. Uma alteração em um registro de pesquisa se aplica a todos os dados históricos.</li></ul> |
| Edge Network ou conectores de origem<ul><li>Detecção de bot da sequência de dados</li><li>Configurações de fluxo de dados dinâmico</li><li>Preparação de dados</li></ul> | Você deseja que outros aplicativos da Experience Platform vejam a alteração. | Altera os dados antes que sejam gravados em um conjunto de dados, para que cada aplicativo que usa o conjunto de dados veja a alteração. | <ul><li>Aplica-se somente a dados progressivos.</li><li>A detecção de bot de sequência de dados e as Configurações dinâmicas de sequência de dados se aplicam apenas aos dados coletados pelo Edge Network.</li></ul> |
| Data lake<ul><li>Destilador de dados</li></ul> | Você deseja transformar dados históricos antes que eles cheguem à Customer Journey Analytics. | Aplica-se a dados históricos e progressivos sem alterar os conjuntos de dados existentes. | <ul><li>Grava os resultados em um novo conjunto de dados, que você deve adicionar à conexão.</li><li>Se sua conexão também incluir o conjunto de dados original, remova-o para que os eventos não sejam contados duas vezes.</li><li>Exige o complemento Data Distiller.</li></ul> |
| Workspace e APIs<ul><li>Segmentos</li></ul> | Você deseja que a alteração se aplique somente a um painel, visualização ou solicitação de API específica. | <ul><li>Aplicável a dados históricos e progressivos sem alterar os conjuntos de dados existentes ou a visualização de dados.</li><li>Afeta somente os relatórios nos quais você o aplica.</li></ul> | <ul><li>Você deve aplicar o segmento a cada painel, visualização ou solicitação onde quiser.</li><li>Outros relatórios que usam a visualização de dados não visualizam a alteração.</li></ul> |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm that keeping both the original dataset and the Data Distiller output dataset in a connection counts events twice. Confirm that lookup values aren't time-based, so a change to a lookup record applies to all historical data. -->

## Exemplo: excluir tráfego de bot {#bot-example}

As opções a seguir mostram como uma mesma meta funciona em pontos diferentes do fluxo:

| Opção | How | Resultado |
| --- | --- | --- |
| Configurações de fluxo de dados dinâmico | Crie uma regra que remova eventos com uma alta pontuação de bot a partir de [detecção de bot de sequência de dados](https://experienceleague.adobe.com/pt-br/docs/experience-platform/datastreams/bot-detection). | Os eventos de bot nunca atingem seu conjunto de dados. Nenhum aplicativo do Experience Platform pode usá-los. |
| Segmentos de visualização de dados | Crie um segmento que exclua eventos com uma alta pontuação de bot e [adicione-o à sua visualização de dados](/help/data-views/create-dataview.md#segment-settings). | Os eventos de bot permanecem no conjunto de dados, mas são excluídos de todos os relatórios que usam a visualização de dados, incluindo dados históricos. |
| Campos derivados | Use o modelo de função [Detecção de bot simples](/help/data-views/derived-fields/derived-fields.md#botdetection) para sinalizar o tráfego de bot. | Os eventos de bot permanecem em seus relatórios, e você pode segmentar ou detalhar pelo sinalizador. |

{style="table-layout:auto"}

Para saber como o processamento de dados do Customer Journey Analytics difere do Adobe Analytics, consulte [Comparar processamento de dados](/help/getting-started/aa-vs-cja/data-processing-comparisons.md).
