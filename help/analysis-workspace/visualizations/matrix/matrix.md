---
title: Visão geral da visualização de matriz no Analysis Workspace
description: Saiba mais sobre a visualização de matriz no Customer Journey Analytics Analysis Workspace, incluindo o que ela mostra, quando usá-la e como ela se compara a outras visualizações.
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
source-wordcount: '1816'
ht-degree: 2%
---

# Visão geral da matriz {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="Matriz"
>abstract="Mostra como os itens de dimensão de duas dimensões se sobrepõem ou se correlacionam, com base em uma métrica escolhida."

<!-- markdownlint-enable MD034 -->

A visualização de matriz no Analysis Workspace permite visualizar como os itens de dimensão de duas dimensões se sobrepõem ou se correlacionam entre si.

Os itens de Dimension para uma dimensão são mostrados como linhas (ao longo do eixo Y), enquanto os itens de dimensão para a outra dimensão são mostrados como colunas (ao longo do eixo X). Cada célula de interseção mostra dados de sobreposição ou dados de correlação, com base na métrica escolhida.

Por exemplo, a visualização de matriz a seguir mostra a contagem de sobreposição de eventos para nomes de dispositivos por código de país.

* Dimension 1 (dimensão de linha): nome do dispositivo

* Dimension 2 (dimensão da coluna): código do país

* Métrica: Eventos

![Visão geral da matriz](assets/matrix-overview.png)

## Recursos principais

* **Comparar duas dimensões diferentes**: veja como os itens de dimensão em uma dimensão se relacionam com os itens de dimensão em outra dimensão.

* **Comparar uma dimensão com ela mesma**: veja como os itens de dimensão na mesma dimensão se relacionam entre si.

* **Escolha os itens de dimensão para comparar**: por padrão, os itens de dimensão com os valores de métrica mais altos são incluídos na Matriz. Como alternativa, você pode pesquisar os itens de dimensão específicos que deseja comparar. Para obter mais informações, consulte [Criar uma visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization).

* **Sobreposição**: veja o valor da métrica escolhida para as pessoas, sessões ou eventos que incluem um item de dimensão de linha e um item de dimensão de coluna. Para obter mais informações, consulte [Entender a contagem de sobreposição e a intensidade da correlação](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Correlação**: veja a proximidade entre a tendência dos itens de dimensão, em uma escala de -1 (sempre mover em direções opostas) a +1 (sempre mover juntos). Para obter mais informações, consulte [Entender a contagem de sobreposição e a intensidade da correlação](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

* **Cores do mapa de calor**: a cor da célula mostra se a sobreposição é alta ou baixa, se a correlação é positiva ou negativa e se ela é forte. A sobreposição e a correlação têm paletas de cores separadas. Para obter mais informações, consulte [Entender a contagem de sobreposição e a intensidade da correlação](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength).

## Possíveis insights

### Sobreposição

Escolha [!UICONTROL **Contagem de sobreposição**] ao criar a visualização de matriz para descobrir onde os itens de dimensão ocorrem juntos no contêiner selecionado.

| Insight | Exemplos | Configuração de matriz |
|---------|----------|---------|
| Analisar quais produtos foram comprados ou visualizados juntos. | <ul><li>Quais produtos são comprados juntos na mesma ordem?</li><li>Quais pares de produtos as mesmas pessoas visualizam, adicionam ao carrinho ou compram em qualquer combinação?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quais produtos são comprados juntos na mesma ordem:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Contagem de sobreposição**]</li><li>[!UICONTROL **Dimensão da linha**]: _Nome do produto_</li><li>[!UICONTROL **Dimensão da coluna**]: _Nome do produto_</li><li>[!UICONTROL **Métrica**]: _Pedidos_</li><li>[!UICONTROL **Contêiner**]: [!UICONTROL **Evento**]</li></ul><p>Cada célula mostra o número de pedidos que incluíam ambos os produtos.</p><p>Para ver com quais pares de produtos as mesmas pessoas interagem, use _Pessoas_ como métrica e [!UICONTROL **Pessoa**] como contêiner. Cada célula mostra o número de pessoas que tinham ambos os produtos em qualquer um dos eventos, por exemplo, visualizando um produto e comprando o outro.</p> |
| Analise o comportamento entre canais. | <ul><li>Quantas pessoas vieram de cada combinação de canais de marketing?</li><li>Quantas pessoas usam cada combinação de dispositivos ou fontes de dados (como um celular e um tablet) na mesma sessão?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quantas pessoas vieram de cada combinação de canais de marketing:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Contagem de sobreposição**]</li><li>[!UICONTROL **Dimensão da linha**]: _Canal de marketing_</li><li>[!UICONTROL **Dimensão da coluna**]: _Canal de marketing_</li><li>[!UICONTROL **Métrica**]: _Pessoas_</li><li>[!UICONTROL **Contêiner**]: [!UICONTROL **Pessoa**]</li></ul><p>Cada célula mostra o número de pessoas que vieram de ambos os canais de marketing.</p><p>Você pode usar os seguintes componentes e valores para ver quantas pessoas usam cada combinação de dispositivos ou fontes de dados (como um celular e um tablet) na mesma sessão:</p> <ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Contagem de sobreposição**]</li><li>[!UICONTROL **Dimensão da linha**]: _Dispositivo_</li><li>[!UICONTROL **Dimensão da coluna**]: _Dispositivo_</li><li>[!UICONTROL **Métrica**]: _Pessoas_</li><li>[!UICONTROL **Contêiner**]: [!UICONTROL **Sessão**]</li></ul> <p>Cada célula mostra o número de pessoas que usaram ambos os dispositivos na mesma sessão.</p> |
| Encontre padrões e lacunas em duas dimensões. | <ul><li>Quais campanhas têm bom desempenho em algumas regiões, mas não em outras?</li><li>Quais tipos de conteúdo têm melhor desempenho em cada tipo de dispositivo?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quais campanhas têm bom desempenho em algumas regiões, mas não em outras:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Contagem de sobreposição**]</li><li>[!UICONTROL **Dimensão da linha**]: _Campanha_</li><li>[!UICONTROL **Dimensão da coluna**]: _Região_</li><li>[!UICONTROL **Métrica**]: _Pedidos_</li><li>[!UICONTROL **Contêiner**]: [!UICONTROL **Sessão**]</li></ul><p>Cada célula mostra os pedidos de sessões que incluíam a campanha e a região. Compare as células na linha de uma campanha para ver as regiões em que a campanha tem bom ou mau desempenho.</p> |

{style="table-layout:auto"}

### Correlação

Escolha [!UICONTROL **Força de correlação**] ao criar a visualização de matriz para encontrar itens de dimensão cujas linhas de tendência se movem juntas ou em direções opostas. Você pode clicar com o botão direito do mouse em qualquer célula da visualização para [exibir os dados de tendência](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data).

| Insight | Exemplos | Configuração de matriz |
|---------|----------|---------|
| Compare os gastos com marketing por canal, como os dados de gastos que você usa no [Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/pt-br/docs/marketing-campaign-analytics/using/overview). | <ul><li>Quais canais de marketing gastaram valores que seguem essa tendência em conjunto? Isso pode ajudá-lo a entender perguntas como: a TV e os gastos com redes sociais pagas aumentam durante uma campanha de fim de ano?</li><li>Quais canais foram gastos e se movem independentemente de outros canais ou na direção oposta? Isso pode ajudá-lo a entender questões como, quando você muda o orçamento da TV para o social pago, os gastos da TV caem conforme os gastos sociais pagos aumentam?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quais canais de marketing têm valores de gastos que tendem juntos:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Força de correlação**]</li><li>[!UICONTROL **Dimensão da linha**]: _Canal de marketing_</li><li>[!UICONTROL **Dimensão da coluna**]: _Canal de marketing_</li><li>[!UICONTROL **Métrica**]: _Gastos_</li></ul><p>Cada célula mostra quão próximo gasto para as duas tendências de canais de marketing juntas, de -1 a +1.</p> |
| Compare a tendência de páginas ou produtos. | <ul><li>Quais páginas têm exibições de página que tendem juntas? Isso pode ajudá-lo a entender perguntas como: quando as exibições de página de um novo produto surgem após um lançamento, as exibições de página da página de perguntas frequentes do produto também surgem?</li><li>Quais produtos têm vendas que tendem juntas e quais tendências em direções opostas? Isso pode ajudá-lo a entender questões como, quando as vendas de um novo modelo de telefone aumentam, as vendas do modelo anterior caem?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quais páginas têm exibições de página com tendência conjunta:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Força de correlação**]</li><li>[!UICONTROL **Dimensão da linha**]: _Página_</li><li>[!UICONTROL **Dimensão da coluna**]: _Página_</li><li>[!UICONTROL **Métrica**]: _Exibições de Página_</li></ul><p>Cada célula mostra a proximidade das visualizações de página para as duas páginas em conjunto, de -1 a +1.</p> |
| Encontre uma influência externa compartilhada, como sazonalidade ou uma campanha. Os itens do Dimension podem ser direcionados em conjunto mesmo quando raramente ocorrem juntos. | <ul><li>Quais produtos têm vendas que crescem e se encaixam, mesmo que raramente sejam comprados juntos? Isso pode ajudá-lo a entender questões como, as vendas de protetor solar e maiôs aumentam no verão?</li></ul> | Por exemplo, ao [configurar a visualização de matriz](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization), você pode usar os seguintes componentes e valores para ver quais produtos têm vendas que se juntam e crescem:<ul><li>[!UICONTROL **Tipo de matriz**]: [!UICONTROL **Força de correlação**]</li><li>[!UICONTROL **Dimensão da linha**]: _Nome do produto_</li><li>[!UICONTROL **Dimensão da coluna**]: _Nome do produto_</li><li>[!UICONTROL **Métrica**]: _Receita_</li></ul><p>Cada célula mostra a proximidade da tendência da receita dos dois produtos, de -1 a +1. Uma forte correlação entre produtos raramente comprados em conjunto pode indicar uma influência externa partilhada, como a sazonalidade.</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## Escolha entre as visualizações Matriz, Tabela de forma livre, Venn ou Dispersão

A visualização de matriz tem semelhanças com [o uso de várias colunas de dimensão em uma tabela de forma livre](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md), a [visualização de Venn](/help/analysis-workspace/visualizations/venn.md) e a [visualização de dispersão](/help/analysis-workspace/visualizations/scatterplot.md). Todas essas visualizações mostram como os componentes se relacionam entre si, mas diferem nos componentes que usam e como exibem os resultados.

### Quando usar cada visualização

Escolha a visualização que melhor se adapta à sua análise:

| Visualização | Quando usar |
| --- | --- |
| **Matriz** | Para uma determinada métrica, veja como cada item de dimensão em uma dimensão está relacionado a cada item de dimensão em outra, incluindo lacunas e itens de dimensão que tendem juntos.<p>![Visualização de matriz que mostra uma grade de itens de dimensão de 2 dimensões](assets/matrix-overview.png){width="600"}</p> |
| **Tabela de forma livre com várias colunas de dimensão** | É possível adicionar até 5 dimensões como colunas separadas a uma tabela de forma livre. Os itens do Dimension que aparecem na mesma linha da tabela são concatenados. Adicione qualquer número de métricas à tabela para exibir dados de métrica para cada item de dimensão concatenado. Filtre, classifique e adicione detalhamentos a itens de dimensão concatenados.<p>![Tabela de forma livre com várias colunas de dimensão, onde cada linha combina um item de dimensão de cada dimensão](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **Venn** | Para uma única métrica, visualize a sobreposição de até três segmentos.<p>![Visualização de Venn que mostra a sobreposição de 3 segmentos](../assets/venn.png){width="600"}</p> |
| **Dispersão** | Compare itens de dimensão entre duas ou três métricas para encontrar padrões e valores atípicos.<p>![Visualização de dispersão que representa os itens de dimensão por 2 métricas](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### Entenda as diferenças

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| Função | Matriz | Várias colunas de dimensão em uma tabela de forma livre | Venn | Dispersão |
| --- | --- | --- | --- | --- |
| **Componentes usados** | 2 dimensões; 1 métrica<p>Compara itens de dimensão de duas dimensões ou de uma dimensão com ela mesma.</p> | Até 5 dimensões; qualquer número de métricas<p>Os itens de Dimension que aparecem na mesma linha são concatenados e se comportam como um único item de dimensão. As linhas concatenadas são comparadas por seus valores de métrica.</p> | Até 3 segmentos; 1 métrica<p>Compara a sobreposição entre segmentos.</p> | 1 dimensão; até 3 métricas<p>Compara itens de dimensão entre métricas.</p> |
| **Container** | Definido na visualização: Pessoa (padrão), Sessão ou Evento<p>Os itens do Dimension se sobrepõem somente quando ambos estão presentes para a mesma pessoa, na mesma sessão ou no mesmo evento. Para Pessoa e Sessão, os itens de dimensão podem ocorrer em qualquer sequência. Cada célula funciona como um segmento que inclui ambos os itens de dimensão no container.</p><p>Disponível somente para contagem de sobreposição.</p> | Nenhuma configuração de container<p>Cada linha combina os itens de dimensão que se aplicam ao mesmo evento. A métrica escolhida, como Pessoas ou Sessões, determina o que é contado.</p> | Definir em cada segmento<p>Cada segmento usa seu próprio [container](/help/components/segments/seg-overview.md#containers) (Pessoa, Sessão ou Evento). A métrica determina o que é contado em cada sobreposição.</p> | Nenhuma configuração de container<p>As métricas escolhidas determinam o que é contado.</p> |
| **Layout** | Grade, semelhante a uma tabela dinâmica<p>Os itens de Dimension de uma dimensão são linhas e os itens de dimensão de outra dimensão são colunas.</p> | Lista<p>Cada linha combina um item de dimensão de cada coluna de dimensão.</p> | Círculos sobrepostos | Pontos no eixo X e no eixo Y |
| **Mostra a sobreposição** | Sim<p>Mostra a sobreposição entre cada item de dimensão nas linhas e cada item de dimensão nas colunas.</p><p>Escolha **[!UICONTROL Contagem de sobreposição]** ao criar a Matriz.</p> | Sim<p>Mostra a métrica para cada combinação de itens de dimensão, uma combinação por linha.</p> | Sim<p>Mostra a sobreposição entre segmentos.</p> | Não |
| **Mostra a correlação** | Sim, entre itens de dimensão<p>Mostra a proximidade entre a tendência dos itens de dimensão ao longo do tempo, em uma escala de -1 (direções opostas) a +1 (juntos).</p><p>Escolha **[!UICONTROL Força de correlação]** ao criar a Matriz.</p> | Não | Não | Sim, entre métricas<p>Mostra como as métricas estão relacionadas umas com as outras. Cada ponto é um item de dimensão representado por até 3 métricas.</p> |

{style="table-layout:auto"}

