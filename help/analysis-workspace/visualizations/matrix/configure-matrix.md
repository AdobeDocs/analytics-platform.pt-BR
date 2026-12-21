---
title: Configurar uma visualização de matriz no Analysis Workspace
description: Saiba como configurar a visualização de matriz no Customer Journey Analytics Analysis Workspace, incluindo seus componentes, opções de exibição e configurações.
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '2077'
ht-degree: 11%
---

# Configurar uma visualização de matriz

A visualização de matriz é uma grade de valores que mostra como os itens de dimensão de duas dimensões se sobrepõem ou se correlacionam entre si. Cada célula mostra a interseção de um item de dimensão de linha e um item de dimensão de coluna.

![Visualização de matriz](assets/matrix-overview.png)

## Visão geral da matriz

Consulte [Visão geral da matriz](/help/analysis-workspace/visualizations/matrix/matrix.md) para saber mais sobre a visualização de matriz, incluindo:

* Recursos principais

* Possíveis insights

* Diferenças entre as visualizações Matriz, Tabela de forma livre, Venn e Dispersão

## Criar uma visualização de matriz

1. Adicione um painel em branco ao projeto, selecione o ícone [!UICONTROL **Visualizações**] no painel à esquerda e arraste a visualização [!UICONTROL **Matriz**] para o painel. <!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   Ou

   Adicione uma visualização de Matriz de qualquer uma das maneiras descritas na seção [Adicionar visualizações a um painel](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel) em [Visão geral das visualizações](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md).

   <!-- add screenshot of the Matrix configuration fields -->

1. Especifique as informações a seguir para configurar a visualização de matriz. Por exemplo, configurações, consulte [Possíveis insights](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) na [Visão geral da matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

   | Campo | Função |
   |---------|----------|
   | [!UICONTROL **Tipo de matriz**] | Se a visualização de Matriz mostra a contagem de sobreposição ou a intensidade da correlação. Algumas configurações estão disponíveis somente para um tipo.<ul><li>[!UICONTROL **Contagem de sobreposição**]: cada célula mostra o quanto o item de dimensão de linha e o item de dimensão de coluna se sobrepõem, como o valor da métrica selecionada.</li><li>[!UICONTROL **Intensidade da correlação**]: cada célula mostra a proximidade entre o item de dimensão de linha e a tendência do item de dimensão de coluna ao longo do tempo para a métrica selecionada.</li></ul><p>Para obter mais informações, consulte [Entender a contagem de sobreposição e a intensidade da correlação](#understand-overlap-count-and-correlation-strength).</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **Dimensão da linha**] | A dimensão cujos itens aparecem como linhas na Matriz. |
   | [!UICONTROL **Dimensão da coluna**] | A dimensão cujos itens aparecem como colunas na Matriz. <p>Se você selecionar a mesma dimensão para as dimensões de linha e de coluna, a visualização de matriz comparará os itens de dimensão entre si. Por exemplo, se ambas as dimensões forem _Tipo de Dispositivo_, cada célula mostrará a sobreposição ou correlação entre dois tipos de dispositivo, como _Celular_ e _Tablet_. Os valores acima e abaixo da diagonal se espelham.</p> |
   | [!UICONTROL **Métrica**] | A métrica que cada célula mostra para a combinação de seu item de dimensão de linha e item de dimensão de coluna.<ul><li>**Contagem de sobreposição:** a métrica é calculada para as pessoas, sessões ou eventos (dependendo do contêiner) que tinham o item de dimensão de linha e o item de dimensão de coluna. Com o container Pessoa ou Sessão, isso inclui todos os eventos dessas pessoas ou sessões, incluindo eventos com outros itens de dimensão. Para contar as próprias pessoas ou sessões, escolha _Pessoas_ ou _Sessões_.</li><li>**Intensidade da correlação:** a métrica tem tendência ao longo do tempo para cada item de dimensão.</li></ul><p>Para obter mais informações, consulte [Entender a contagem de sobreposição e a intensidade da correlação](#understand-overlap-count-and-correlation-strength).</p> |
   | [!UICONTROL **Container**]<p>Disponível somente para contagem de sobreposição</p> | O contêiner que determina o escopo da sobreposição entre os itens de dimensão de linha e os itens de dimensão de coluna. Cada célula funciona como um segmento de pessoas, sessões ou eventos que tinham itens de dimensão e mostra o valor da métrica selecionada para esse segmento. (Se os nomes dos containers forem diferentes dos nomes padrão mostrados abaixo, eles serão personalizados na visualização de dados.)<ul><li>**Pessoa:** (padrão) um item de dimensão de linha e um item de dimensão de coluna se sobrepõem quando a mesma pessoa tem ambos, em qualquer ordem e em qualquer número de sessões. Por exemplo, produtos visualizados ou comprados pela mesma pessoa.</li><li>**Sessão:** um item de dimensão de linha e um item de dimensão de coluna se sobrepõem quando ambos ocorrem na mesma sessão, em qualquer ordem. Por exemplo, produtos visualizados na mesma sessão.</li><li>**Evento:** um item de dimensão de linha e um item de dimensão de coluna se sobrepõem quando ambos ocorrem no mesmo evento. Por exemplo, produtos comprados na mesma ordem.</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. (Opcional) Escolha quais itens de dimensão aparecem como linhas ou colunas. Por padrão, a visualização de Matriz mostra os itens de dimensão com os valores mais altos para a métrica selecionada. Para mostrar itens de dimensão específicos ou somente itens de dimensão que correspondam a uma pesquisa:

   1. Select o ícone **Filtro** ![Filtro](/help/assets/icons/Filter.svg) ao lado do campo [!UICONTROL **Dimensão de linha**] ou do campo [!UICONTROL **Dimensão de coluna**]. O ícone é exibido depois de selecionar uma dimensão. Ele não está disponível para dimensões de tempo, como _Dia_ ou _Semana_.

   1. Na caixa de diálogo [!UICONTROL **Pesquisar**], digite uma palavra ou frase em [!UICONTROL **Pesquisar palavra ou frase**].

      Para pesquisar por mais de um critério ou sempre excluir itens de dimensão específicos, selecione [!UICONTROL **Mostrar avançado**]. As opções avançadas são as mesmas de quando você filtra uma tabela de forma livre. Para obter mais informações, consulte [Aplicar filtragem simples ou avançada a uma tabela](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table).

      Para mostrar itens de dimensão específicos, adicione um critério [!UICONTROL **Igual**] para cada item de dimensão e selecione [!UICONTROL **Se algum critério for atendido**] para [!UICONTROL **Corresponder**].

   1. Selecione [!UICONTROL **Aplicar**].

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. (Opcional) Altere qualquer uma das seguintes configurações:

   | Campo | Função |
   |---------|----------|
   | [!UICONTROL **Limite de linhas**] | O número máximo de linhas que a visualização de Matriz mostra. O padrão é 10 e o máximo é 25. |
   | [!UICONTROL **Paleta de sobreposição**]<p>Disponível somente para contagem de sobreposição</p> | A escala de cores das células que mostram [contagem de sobreposição](#understand-overlap-count-and-correlation-strength). |
   | [!UICONTROL **Paleta de correlação**]<p>Disponível somente para intensidade de correlação</p> | A escala de cores das células que mostram [intensidade de correlação](#understand-overlap-count-and-correlation-strength). Correlações negativas e positivas usam cores diferentes. |
   | [!UICONTROL **Granularidade de correlação**]<p>Disponível somente para intensidade de correlação</p> | A granularidade de tempo usada para calcular [intensidade de correlação](#understand-overlap-count-and-correlation-strength). Por padrão, a granularidade que melhor corresponde ao intervalo de datas do painel é selecionada. Você pode selecionar uma granularidade diferente. <p>As seguintes granularidades estão disponíveis:</p><ul><li>[!UICONTROL **Hora**]: o padrão para intervalos de datas de 7 dias ou menos</li><li>[!UICONTROL **Dia**]: o padrão para intervalos de datas maiores que 7 dias, até 3 meses</li><li>[!UICONTROL **Semana**]: o padrão para intervalos de datas maiores que 3 meses, até 1 ano</li><li>[!UICONTROL **Mês**]: o padrão para intervalos de datas maiores que 1 ano</li></ul><p>Para obter mais informações sobre como a granularidade afeta a correlação, consulte [Entender a contagem de sobreposição e a intensidade da correlação](#understand-overlap-count-and-correlation-strength).</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **Valores de célula diagonal**] | Como a visualização de Matriz mostra células em que um item de dimensão se encontra. Essa configuração só estará disponível quando as dimensões de linha e de coluna forem iguais.<ul><li>**[!UICONTROL Mostrar]:** Mostra o valor.</li><li>**[!UICONTROL Traço]:** Mostra um traço em vez do valor.</li><li>**[!UICONTROL Em branco]:** Deixa a célula vazia.</li></ul> |

1. Selecione [!UICONTROL **Criar**].

   <!-- add screenshot -->

1. Continue com a seguinte seção, [Entenda a contagem de sobreposição e a intensidade da correlação](#understand-overlap-count-and-correlation-strength).

## Entender a contagem de sobreposição e a intensidade da correlação

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="Contagem de sobreposição versus intensidade da correlação"
>abstract="<p>**Contagem de sobreposição** é o valor da métrica selecionada para pessoas, sessões ou eventos (dependendo do container) que tinham tanto o item de dimensão de linha quanto o item de dimensão de coluna. Para pessoas e sessões, isso inclui todos os eventos, não apenas os eventos com esses dois itens de dimensão.</p><p>**A intensidade da correlação** é uma correlação linear, de -1 a +1, do quão próximos os dois itens de dimensão se movem juntos ao longo do tempo para a métrica. Um valor de +1 significa que eles variam na mesma direção, 0 significa que não há relação entre eles e -1 significa que variam em direções opostas. A intensidade da correlação é calculada separadamente da sobreposição, de modo que os itens de dimensão com pouca sobreposição ainda podem apresentar uma correlação forte.</p>"

<!-- markdownlint-enable MD034 -->

Ao [criar uma visualização de matriz](#build-a-matrix-visualization), você escolhe se ela mostra a contagem de sobreposição ou a intensidade da correlação no campo [!UICONTROL **Tipo de matriz**].

* [!UICONTROL **Contagem de sobreposição**]: mostra a quantidade de sobreposição existente para cada item de dimensão de linha com cada item de dimensão de coluna, dentro do contêiner selecionado. Cada célula mostra o valor da métrica selecionada para as pessoas, sessões ou eventos (dependendo do contêiner) que tinham o item de dimensão de linha e o item de dimensão de coluna. Com o container Pessoa ou Sessão, isso inclui todos os eventos dessas pessoas ou sessões, incluindo eventos com outros itens de dimensão. Para alterar quais pessoas, sessões ou eventos contam como sobreposição, altere a configuração [!UICONTROL **Contêiner**]. Para obter mais informações, consulte [Criar uma visualização de matriz](#build-a-matrix-visualization).

* [!UICONTROL **Intensidade da correlação**]: mostra a proximidade entre cada item de dimensão de linha e cada item de dimensão de coluna ao longo do intervalo de datas do painel para a métrica selecionada, como uma correlação linear de -1 a +1. Um valor de +1 significa que os dois itens de dimensão sempre sobem e caem juntos, 0 significa que não há relação e -1 significa que eles sempre se movem em direções opostas. A intensidade da correlação é calculada separadamente da sobreposição, de modo que os itens de dimensão com pouca sobreposição ainda podem ter uma forte correlação. <!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  A correlação é calculada usando a granularidade de tempo selecionada na configuração [!UICONTROL **Granularidade de correlação**], que pode afetar o resultado. Por exemplo, os dados diários normalmente flutuam mais do que os dados mensais, de modo que os mesmos dois itens de dimensão podem mostrar uma correlação mais fraca com a granularidade do dia e uma correlação mais forte com a granularidade do mês. Por padrão, a granularidade é baseada no intervalo de datas do painel, portanto, alterar o intervalo de datas também pode alterar a intensidade da correlação. Para ver a correlação em uma granularidade diferente, altere a configuração [!UICONTROL **Granularidade da correlação**]. Para obter mais informações, consulte [Editar as configurações de Matriz](#edit-the-matrix-settings).

Uma legenda no canto superior direito da visualização Matriz mostra a escala de cores: baixa a alta para contagem de sobreposição ou negativa (-1) a positiva (+1) para intensidade de correlação.

Por exemplo, configurações, consulte [Possíveis insights](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights) na [Visão geral da matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

## Exibir insights

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Um cartão insight na parte inferior da visualização de matriz descreve padrões notáveis nos dados de matriz.

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

Para exibir insights:

1. Em uma visualização de Matriz, visualize o cartão do insight na parte inferior da visualização.

1. Use as setas no cartão do insight para percorrer os insights disponíveis.

## Editar as configurações de matriz

Depois de criar uma visualização de matriz, é possível alterar suas configurações, como tipo de matriz, dimensões, métrica ou contêiner.

Para editar as configurações de Matriz:

1. Em uma visualização de Matriz, selecione o ícone **Editar** ![Editar](/help/assets/icons/Edit.svg) ao lado do subtítulo na parte superior da visualização. O subtítulo resume as configurações atuais, como a métrica e as dimensões.

1. Altere qualquer uma das configurações descritas em [Criar uma visualização de matriz](#build-a-matrix-visualization).

1. Selecione [!UICONTROL **Criar**].

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## Visualizar dados de tendência

Você pode exibir os dados de tendência de uma célula em uma [visualização de linha](/help/analysis-workspace/visualizations/line.md). A visualização de linha mostra como a métrica selecionada muda ao longo do intervalo de datas do painel. As linhas exibidas dependem se a Matriz mostra [contagem de sobreposição ou intensidade de correlação](#understand-overlap-count-and-correlation-strength).

Para visualizar os dados de tendência:

1. Em uma visualização de Matriz, clique com o botão direito do mouse na célula para a qual deseja exibir dados de tendência.

1. Selecione [!UICONTROL **Tendência**].

   Uma visualização de linha é adicionada ao painel, acima da visualização de Matriz:

   * [!UICONTROL **Contagem de sobreposição**]: uma única linha mostra a métrica selecionada, filtrada pelo item de dimensão de linha e pelo item de dimensão de coluna.

   * [!UICONTROL **Intensidade da correlação**]: duas linhas mostram a métrica selecionada, uma para o item de dimensão de linha e outra para o item de dimensão de coluna. Compare as linhas para ver a proximidade da tendência dos dois itens de dimensão.

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## Visualizar a sobreposição em uma visualização Venn

Você pode visualizar a sobreposição entre o item de dimensão de linha e o item de dimensão de coluna para uma célula em uma [visualização Venn](/help/analysis-workspace/visualizations/venn.md).

Para obter mais informações sobre quando usar uma visualização de Matriz ou Venn, consulte [Escolher entre as visualizações de Matriz, Tabela de forma livre, Venn ou Dispersão](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations) na [Visão geral da matriz](/help/analysis-workspace/visualizations/matrix/matrix.md).

Para exibir a sobreposição em uma visualização Venn:

1. Em uma visualização de Matriz, clique com o botão direito do mouse na célula cuja sobreposição você deseja exibir.

1. Select [!UICONTROL **Programa em Venn**].

   Uma visualização de Venn é adicionada ao painel. Um círculo representa o item de dimensão da linha e o outro círculo representa o item de dimensão da coluna. A visualização de Venn usa a mesma métrica que a visualização de Matrix. <!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## Aplicar um detalhamento

É possível analisar os dados de uma célula por outra dimensão para ver quais itens de dimensão contribuem para o valor da célula.

Para aplicar um detalhamento:

1. Em uma visualização de Matriz, clique com o botão direito do mouse na célula à qual deseja aplicar um detalhamento.

1. Selecione [!UICONTROL **Detalhamento**].

1. Selecione a dimensão que deseja usar para o detalhamento.

   Os itens de dimensão principais para a dimensão de detalhamento são mostrados em uma nova tabela de forma livre. <!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## Criar um segmento

Você pode criar um segmento baseado no item de dimensão de linha e no item de dimensão da coluna para uma célula. Depois de criar o segmento, você pode usá-lo em qualquer lugar do Analysis Workspace.

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

Para criar um segmento:

1. Em uma visualização de Matriz, clique com o botão direito do mouse na célula que deseja usar para criar o segmento.

1. Select [!UICONTROL **Criar segmento**].

   O Construtor de segmentos é aberto. Na seção [!UICONTROL **Definição**], a definição de segmento é criada com base no item de dimensão da linha e no item de dimensão da coluna para a célula selecionada.

1. Especifique um título para o segmento e faça quaisquer outras alterações desejadas. Para obter mais informações sobre como criar um segmento, consulte [Construtor de segmentos](/help/components/segments/seg-builder.md).

1. Clique em [!UICONTROL **Salvar**] para salvar o segmento.

## Criar um público-alvo

Você pode criar um público-alvo das pessoas incluídas em uma célula, com base no item de dimensão da linha e no item de dimensão da coluna para a célula.

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

Para criar um público-alvo:

1. Em uma visualização de Matriz, clique com o botão direito do mouse na célula para a qual deseja criar um público-alvo.

1. Select [!UICONTROL **Criar público-alvo**].

1. Continue criando e publicando o público-alvo conforme descrito em [Criar e publicar públicos-alvo](/help/components/audiences/publish.md).


