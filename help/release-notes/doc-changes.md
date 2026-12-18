---
title: Atualizações de documentação do Customer Journey Analytics
description: Lista atualizações de conteúdo do conjunto de documentação do Customer Journey Analytics desde dezembro de 2019.
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '7634'
ht-degree: 90%
---

# Customer Journey Analytics - atualizações de documentação

Foram feitas as seguintes atualizações na documentação do Customer Journey Analytics desde a sua introdução.

## 2026

| Recurso | Descrição |
|---|---|
| **dezembro de 2026** | |
| Transformar e filtrar dados | Adição de [Transformar e filtrar dados](/help/getting-started/transform-filter-data.md), que compara as opções para transformar e filtrar dados no Experience Platform e no Customer Journey Analytics. Para cada opção, o artigo explica onde se aplica no fluxo de dados, se afeta os dados históricos e outros aplicativos da Experience Platform, bem como suas vantagens e limitações. |
| Medidas de proteção para a pessoa B2B para a compilação de conta | Adicionadas [medidas de proteção](/help/technotes/guardrails.md) para linhas reportáveis por conta e para a pessoa B2B para a janela de pesquisa de compilação de conta e frequência de repetição. Também foram removidas linhas duplicadas e esclarecidos os nomes das medidas de proteção da visualização de dados. |
| Grades de proteção para linhas por conexão por ano | Atualização da [garantia para linhas por conexão por ano](/help/technotes/guardrails.md#data-transfer-limits) com limites mais altos para alguns data centers. |
| **novembro de 2026** | |
| Usar o Colaborador ao atualizar para o Customer Journey Analytics | Atualização do [Upgrade do Adobe Analytics para o Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md) com links para novos recursos do Adobe CX Enterprise Coworker, como gerar etapas de atualização e validar seus dados. |
| Escopo de desduplicação de métrica | Removido o cuidado aplicado quando o escopo de desduplicação de uma [métrica era definido como Pessoa](/help/data-views/component-settings/metric-deduplication.md), que afirmava que a métrica era avaliada por meses completos do calendário. Para uma métrica com um escopo de desduplicação definido como Pessoa, a desduplicação agora se aplica somente na janela de relatórios selecionada. |
| **outubro de 2026** | |
| Medidas de proteção para visualizações de dados | Atualizado o [painel de controle](/help/technotes/guardrails.md) para o número máximo de visualizações de dados de uma organização (de 2.000 a 5.000). |
| Associar dados de mídia paga com dados da Web | [Guia do caso de uso](/help/use-cases/cross-channel/paid-media-web.md) sobre como unir dados de mídia paga com dados da Web. |
| Bloquear seleção para visualizações | [Gerenciar fontes de dados](/help/analysis-workspace/visualizations/t-sync-visualization.md) reestruturadas para separar as definições de configuração da fonte de dados do bloqueio da seleção. Também esclareceu como a [seleção de bloqueio](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection) funciona quando uma visualização está bloqueada para linhas em uma tabela de forma livre, incluindo o que acontece quando as linhas de detalhamento bloqueadas não estão mais na tabela. |
| Diferenciação de maiúsculas e minúsculas para operadores de segmento | Esclarecimento de que, quando você usa [operadores padrão](/help/components/segments/seg-operators.md#standard-operators), os resultados não diferenciam maiúsculas de minúsculas, exceto por **[!UICONTROL correspondências]** e **[!UICONTROL não correspondem]**. |
| Navegação do teclado para colunas da tabela | Instruções documentadas sobre como [redimensionar](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns) e [reorganizar](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns) colunas de tabela no Analysis Workspace usando o teclado, incluindo comentários de leitores de tela. Também foi adicionada uma seção [Ações da coluna da tabela](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions) às Teclas de atalho. |
| Assistente de IA e Data Insights Agent substituídos por colega | Remoção do Assistente de IA e dos artigos do Data Insights Agent. O Adobe CX Enterprise Coworker substitui ambos os recursos. Para obter mais informações, consulte [Analisar dados com o Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/analytics-overview). Também atualizado o [suporte ao recurso Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa) para refletir a alteração. |
| Canal de mídia paga do Content Analytics | [Documentação](/help/content-analytics/config/paid-media.md) abrangente sobre a configuração automática de conjuntos de dados e componentes de visualização de dados resultantes do uso de um conector de origem de mídia paga (como o Google Ads ou o Meta Ads) e da configuração e ativação do canal de mídia paga da Content Analytics. |
| Conversation Insights | [Documentação](/help/conversation-insights/overview.md) para Insights de Conversa. |
| Visibilidade da marca | Atualizada a documentação da [integração de entrada do Brand Visibility](/help/integrations/bv/bv.md#inbound-integration) com mais detalhes. |
| **setembro de 2026** | |
| Jornada comparação da tela de desenho em setas e fallout | Atualização da configuração &#39;[!UICONTROL Comparar com]&#39; em [Configurar uma visualização da tela de Jornada](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings) para mostrar que a alteração de porcentagem entre os intervalos de datas agora é exibida em cada nó, seta e fallout na jornada. |
| Publicações de blog incorporadas | Incorporou as seguintes postagens no blog:<ul><li>[O manual completo para lidar com &#39;Nenhum valor&#39; no Adobe CJA](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=pt#M598)</li><li>[Detalhamento dos casos de uso de saída de dados do Adobe Experience Platform e Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=pt)</li></ul>em nosso artigo de casos de uso [exportação de dados](/help/use-cases/data-export/overview.md) e um novo caso de uso [Nenhum valor](/help/use-cases/data-views/no-value.md). |
| Novas ações de atalho de redimensionamento | Os novos atalhos de teclado do Analysis Workspace agora permitem [redimensionar um painel ou uma visualização](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization) de modo mais amplo, mais estreito, mais alto ou mais curto. |
| **agosto de 2026** | |
| Esclarecimento de informações sobre a atualização de públicos | Ao [publicar públicos-alvo](/help/components/audiences/publish.md#audience-builder), o esclareceu que o número de públicos-alvo que podem ser agendados para atualização depende do seu direito ao Customer Journey Analytics e está entre 75 e 150. |
| **julho de 2026** | |
| Visibilidade da marca | Documentação para a [integração de entrada do Brand Visibility](/help/integrations/bv/bv.md#inbound-integration). |
| Interface de uso | Atualizações na documentação da [Interface de uso](/help/connections/manage-connections.md#usage) para Conexões. |
| Análise de sub-evento | Documentação para [análise de subeventos](/help/components/segments/sub-event.md) e [contêineres personalizados](/help/data-views/create-dataview.md#custom-containers). |
| Classificações em linha | Documentação de [classificações embutidas](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications). |
| **junho de 2026** | |
| Novo guia do GA4 | Adicionada a [Transição do Google Analytics 4 para o Customer Journey Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home). |
| **Maio de 2026** | |
| Biblioteca JavaScript para Content Analytics | Documentação sobre como implementar o Content Analytics para o canal da web usando a [Biblioteca JavaScript do Content Analytics](/help/content-analytics/config/tags-agnostic.md) sem precisar das Tags de coleção de dados da Experience Platform. |
| Considerações sobre o Data Mirror | [Documentação](/help/data-mirror/considerations.md) que descreve os fatores que devem ser considerados ao configurar [conjuntos de dados do Data Mirror](/help/data-mirror/data-mirror.md). |
| Canal móvel do Content Analytics | Atualizações na [documentação do Content Analytics](/help/content-analytics/content-analytics.md) para descrever os recursos e a configuração do canal móvel do Content Analytics. |
| **Abril de 2026** | |
| Diretrizes de campos derivados | Adição do artigo com [diretrizes](/help/use-cases/data-views/derived-fields/guidelines.md) (práticas recomendadas, medidas de proteção e armadilhas comuns) para trabalhar com campos derivados. |
| Adição da documentação ausente para dois conjuntos de dados que podem ser incluídos ao integrar o Journey Optimizer | [Dois conjuntos de dados adicionais gerados pelo sistema e que não são relacionados a perfis](/help/integrations/ajo.md#high-throughput-add-on-datasets) são incluídos na conexão quando o complemento de mensagens transacionais de alta taxa de transferência está habilitado para a Organização IMS. |
| Casos de uso de análise de coorte atualizados | Com base no feedback, foram adicionados exemplos de Analysis Workspace aos casos de uso da análise de coorte. |
| **Março de 2026** | |
| Detalhar um painel | Documentação sobre a [área de soltar de um painel](/help/analysis-workspace/c-panels/panels.md#drop-zone) reestruturada para oferecer suporte à nova funcionalidade [detalhar](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel). |
| Nota técnica sobre IDs inválidas (BAVIDs) | Nova [nota técnica sobre IDs inválidas](/help/technotes/badids.md). A nota técnica explica a definição de uma ID inválida, onde as IDs inválidas são usadas na interface do Customer Journey Analytics e como investigar os dados na conexão para IDs inválidas. |
| Redesign da visualização de conjuntos de dados nas Conexões | Atualização da documentação para obter uma experiência aprimorada de visualização de dados ao [adicionar](/help/connections/create-connection.md#add-datasets) ou [editar](/help/connections/create-connection.md#edit-a-dataset) conjuntos de dados em conexões baseadas em pessoa, incluindo a documentação sobre [informações adicionais da visualização de compilação](/help/stitching/use-stitching-ui.md#datasets-preview) para conjuntos de dados habilitados para compilação. |
| Miniaturas e visualizações do Content Analytics | Documentação sobre [miniaturas](/help/content-analytics/report/report.md#thumbnails) e [visualizações](/help/content-analytics/report/report.md#previews) para visualizações adicionais no Content Analytics. |
| **Fevereiro de 2026** | |
| Substituições de cabeçalho | Documentação sobre a [configuração adicional de substituições de cabeçalho](/help/content-analytics/config/guided.md#header-overrides) do Content Analytics. |
| Medidas de proteção de métricas calculadas | Atualização das [medidas de proteção do número máximo de métricas calculadas para uma organização](/help/technotes/guardrails.md#segments-and-calculated-metrics). O máximo agora é de 50.000. |
| Content Analytics independente | Adição de documentação para uma [configuração independente do Content Analytics](/help/content-analytics/config/standalone.md). |
| **Janeiro de 2026** | |
| Projetar um esquema | Adição de informações substanciais e contexto para [Projete o seu esquema para uso com o Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md). |


## 2025

| Recurso | Descrição |
| --- | --- |
| **Dezembro de 2025** | |
| Consequências das alterações na sandbox | Adição das consequências de uma exclusão ou redefinição de sandbox ao artigo [Consequências da exclusão e da redefinição](/help/technotes/deletion.md). |
| **Novembro de 2025** | |
| Medidas de proteção para linhas por dia em uma conexão | [Medidas de proteção para limites de transferência de dados](/help/technotes/guardrails.md) sobre o número médio máximo de linhas por dia em uma conexão foram adicionadas. |
| **Outubro de 2025** | |
| Gerenciar acesso ao Data Insights Agent | Os [requisitos de permissão e o processo para habilitar visualizações de dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai) foram atualizados. |
| Configuração de atribuição | Atualizações adicionais para refletir as novas opções de configuração de atribuição para modelo, container e janela de retrospectiva. |
| Ingerir e usar públicos-alvo da Experience Platform | Artigo de caso de uso atualizado sobre como [ingerir e usar públicos-alvo da Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| Preparar sua organização para atualizar para o Customer Journey Analytics | Adicionadas informações sobre como [preparar uma organização para atualizar para o Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md). |
| Relatório sobre tráfego gerado por LLM e IA | Adicionado [artigo de caso de uso](/help/use-cases/data-views/derived-fields/ai-traffic.md) sobre como relatar o tráfego gerado por LLM e IA usando campos derivados como base. O artigo é baseado no artigo do blog [Tracking and Analyzing LLM and AI-Generated Traffic in Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=pt). |
| **Setembro de 2025** | |
| Datas anteriores a 1900 | Adição de uma [observação](/help/connections/create-connection.md#datasets) sobre como as datas anteriores a 1900 são tratadas pelo Customer Journey Analytics. |
| Relatórios em tempo real | Adição da documentação sobre [relatórios em tempo real](/help/components/real-time/real-time.md) no Customer Journey Analytics. |
| Interface de uso | Documentação adicionada para a [interface de Uso](/help/connections/manage-connections.md#usage) atualizada em Conexões. |
| Compilação de conjuntos de dados do Journey Optimizer | [lista de conjuntos de dados do Journey Optimizer gerados automaticamente](/help/stitching/overview.md#journey-optimizer-datasets) documentada que pode ser usada na compilação. |
| Rótulos de contexto | Foram adicionadas mais informações básicas sobre o uso e a finalidade de [rótulos de contexto](/help/data-views/component-settings/overview.md#context-labels) em componentes de visualização de dados. |
| **Agosto de 2025** | |
| Nova integração com o Adobe Advertising | Adição de informações sobre a [integração com o Adobe Advertising](/help/integrations/advertising.md). |
| Novas funções de campos derivados | Documentação das novas funções de campos derivados: [Matemática de data](/help/data-views/derived-fields/derived-fields.md#date-math), [Profundidade](/help/data-views/derived-fields/derived-fields.md#depth) e [Conversão de tipo](/help/data-views/derived-fields/derived-fields.md#typecast). |
| **Julho de 2025** | |
| Depurador | Novo artigo sobre como habilitar, usar e desabilitar o depurador de projetos no Analysis Workspace. |
| Recomendação de desempenho da visualização de fluxo | Adição de informações que explicam que deixar mais de 10 nós expandidos em uma única visualização de fluxo pode afetar o tempo da geração de relatórios. |
| Método alternativo para conceder acesso à sua chave ao aplicativo do Adobe Azure | Adição de informações sobre a concessão de permissões por meio do consentimento de autorização ao [configurar chaves gerenciadas pelo cliente](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure) para o Customer Journey Analytics no Azure. |
| **Junho de 2025** | |
| Novos atalhos | Os novos atalhos de teclado do Analysis Workspace agora permitem [mover painéis do Workspace](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) para cima e para baixo em um projeto. |
| **Maio de 2025** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | Documentação preliminar sobre a próxima versão do Customer Journey Analytics B2B Edition, incluindo: <ul><li>novos artigos de [visão geral](/help/getting-started/cja-b2b-edition.md), [conceitos e recursos](/help/getting-started/cja-b2b-concepts-features.md), [guia de início rápido](/help/getting-started/cja-b2b-quick-start-guide.md), [guia de transição](/help/getting-started/cja-b2b-transition.md) e [casos de uso](/help/use-cases/b2b/b2b-edition/use-cases-overview.md) e</li><li>várias atualizações na documentação existente.</li></ul>A documentação, os artigos e os recursos do Customer Journey Analytics B2B Edition são rotulados com um emblema [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| Validar compilação | Adição de uma documentação para [validar](/help/stitching/validate.md) como a compilação de identidade afeta as taxas de sucesso da autenticação e o desempenho geral da identificação de pessoas. |
| Dimensão Profundidade do evento | Documentação da nova dimensão Profundidade do evento como parte das [dimensões padrão](/help/components/dimensions/overview.md#standard-dimensions) de uma visualização de dados. |
| **Abril de 2025** | |
| Aumento dos limites de exportação de tabela completa | Alteração do [número de colunas](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics) que clientes podem usar com a exportação de tabela completa de 5 dimensões e 5 métricas para 10 dimensões e 10 métricas. |
| Conexões | Reformulação e atualização da documentação das conexões do Customer Journey para o próximo Customer Journey B2B Edition. |
| Caso de uso de análise de produto | Adição da [Análise de produto no Customer Journey Analytics](/help/use-cases/product-analysis.md). |
| Métricas e dimensões compartilhadas | Adição de uma documentação para o recurso [Métricas e dimensões compartilhadas](/help/data-views/shared-metrics-dimensions/smd-overview.md). |
| Report Builder | Revisão e atualização da documentação do [Report Builder](/help/report-builder/rb-overview.md). |
| Visualizar e gerenciar o uso | A documentação sobre como [exibir](/help/connections/manage-connections.md#usage) e [gerenciar](/help/technotes/estimate-usage.md) o uso do Customer Journey Analytics foi retrabalhada |
| Adobe Content Analytics | O [Content Analytics](/help/content-analytics/content-analytics.md) permite investigar de forma rápida e fácil grandes volumes de dados de conteúdo para descobrir tendências, detectar anomalias, identificar a fadiga de conteúdo e obter insights sobre a exposição do conteúdo. |
| Campos XDM atualizados para coleta de dados de transmissão de mídia na Adobe Experience Platform | Ao coletar dados de mídia de streaming na Adobe Experience Platform, os caminhos de campos de XDM mostrados na seção “Caminho do campo de XDM” da documentação de parâmetros de mídia de streaming não devem mais ser usados. Esses caminhos de campo são encontrados nas seguintes páginas e estão marcados como “Obsoletos”: [Parâmetros de áudio e vídeo](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/implementation/variables/audio-video-parameters), [Parâmetros de anúncios](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/implementation/variables/ad-parameters), [Parâmetros de capítulo](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/implementation/variables/chapter-parameters), [Parâmetros de estado do player](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/implementation/variables/player-state-parameters) e [Parâmetros de qualidade](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/implementation/variables/quality-parameters). |
| Coleção de mídia: atualizações do conector de origem da Adobe para o novo XDM de relatórios de mídia | O Conector de origem do Analytics mapeia automaticamente dados de mídia de streaming no Adobe Analytics para os mesmos campos usados pelo SDK da web. Antes, os dados eram mapeados para os locais antigo e novo, mas somente o novo local será usado no futuro. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| Alteração de terminologia: “Filtros” para “Segmentos” | Anteriormente, o Adobe Customer Journey Analytics chamava os segmentos de “filtros”. Essa terminologia foi alinhada com o Adobe Analytics. Agora, os “filtros” são chamados de “segmentos”. (Obviamente, os filtros de pesquisa ainda são chamados de &quot;filtros&quot;.) A interface e a documentação foram atualizadas. |
| **Março de 2025** | |
| Casos de uso do Quantum Metric | Adição de casos de uso para coleta de dados do [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md). |
| Modelo de uso do produto | Um novo modelo do Workspace permite exibir como o produto Customer Journey Analytics é usado na sua organização. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/use-templates). |
| Guia de atualização do Customer Journey Analytics | Permite gerar um guia passo a passo para atualizar do Adobe Analytics para o Customer Journey Analytics. Para começar a gerar seu guia personalizado, faça logon no [!DNL Customer Journey Analytics] e selecione **[!UICONTROL Atualizar para o Customer Journey Analytics]** na guia **[!UICONTROL Workspace]**. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| Atualizações do item de linha “Nenhum valor” em dimensões numéricas | Para dimensões numéricas, essa atualização permite usar o item de dimensão “Nenhum valor” em um segmento e executar um detalhamento em um relatório no item de linha “Nenhum valor”. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| Coleção de mídia: atualizações do conector de origem da Adobe para o novo XDM de relatórios de mídia | O Conector de origem do Analytics mapeia automaticamente dados de mídia de streaming no Adobe Analytics para os mesmos campos usados pelo SDK da web. Antes, os dados eram mapeados para os locais antigo e novo, mas somente o novo local será usado no futuro. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **Fevereiro de 2025** |  |
| Coleção de mídia: atualizações do conector de origem da Adobe para o novo XDM de relatórios de mídia | O conector de origem do Analytics [mapeia os dados de transmissão de mídia no Adobe Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics/implementation/aep-edge/xdm-var-mapping) automaticamente para os mesmos campos usados pelo SDK da web. Antes, os dados eram mapeados para os locais antigo e novo, mas somente o novo local será usado no futuro. |
| Extensão BI: compatibilidade expandida | A extensão BI do Customer Journey Analytics agora é compatível com [Looker, Jupyter Notebook e R Studio](/help/use-cases/data-views/bi-extension-usecases.md). |
| **Janeiro de 2025** |  |
| Experiência de uso de conexões atualizada | A guia [Uso](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) em Conexão agora fornece visualizações aprimoradas para estes tipos de linhas reportáveis: dados históricos, assimilados e principais. Você também pode exibir e analisar os dados de uso por conexão, conjunto de dados, sandbox ou tag. |
| Métricas de uso | Atualização da documentação sobre a interface de [métricas de uso](/help/connections/manage-connections.md#usage) aprimorada. |
| Uso do produto | [Uso do produto](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/tools/product-usage/usage-overview) mostra como sua organização utiliza o Customer Journey Analytics. |
| Análise guiada | Atualização da documentação com a disponibilidade da [Análise guiada](/help/guided-analysis/overview.md) na Análise guiada. |
| Documentação sobre o uso de modelos personalizados do Customer Journey Analytics na página de relatórios do Journey Optimizer | Agora, é possível personalizar a nova interface de relatórios no Adobe Journey Optimizer, [criando-se ou editando-se um modelo no Customer Journey Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/create-templates), e salvando-se o modelo a ser usado na página de relatórios do Journey Optimizer. Anteriormente, não era possível personalizar a nova interface de relatórios no Adobe Journey Optimizer. |
| Modelos do Analysis Workspace | [Modelos pré-criados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/use-templates) e [modelos da empresa](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/create-templates) agora estão disponíveis no Customer Journey Analytics. |
| Legendas inteligentes v2 | As [legendas inteligentes](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en) agora são compatíveis com as seguintes visualizações: multilinhas, barras, barras horizontais, rosca, área, fluxo e fallout. É possível optar por mostrar todas as legendas inteligentes de uma vez em uma visualização expandida ou mostrar as legendas inteligentes individualmente em uma visualização. |

## 2024

| Recurso | Descrição |
| --- | --- |
| **Novembro de 2024** | |
| Casos de uso da extensão do BI | Documentação de vários [casos de uso da extensão do BI](/help/use-cases/data-views/bi-extension-usecases.md) para ferramentas do BI, como o Power BI Desktop e o Tableau Desktop. |
| Solicitações de compilação e privacidade | Adicionado aviso sobre [alterações futuras no processo de descompilação](/help/stitching/faq.md#frequently-asked-questions) que são resultado de solicitações de privacidade. |
| **Outubro de 2024** | |
| Visualização da tela da jornada | [Tela da jornada](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas) é uma visualização no Analysis Workspace que permite analisar como as pessoas avançam ou abandonam uma jornada definida. |
| Transferência de ativos | Permite [transferir a propriedade](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/tools/asset-transfer/transfer-assets) de componentes como projetos, segmentos e métricas calculadas para outros usuários para garantir continuidade e acesso apropriado. |
| Interface de uso aprimorada | Atualização do artigo sobre a interface aprimorada para mostrar o [uso de linhas assimiladas e relatáveis em todas as conexões](/help/connections/manage-connections.md#usage) |
| Dispositivos compartilhados | Adição de um [artigo de caso de uso](/help/use-cases/stitching/shared-devices.md) que fornece contexto sobre dispositivos compartilhados, sobre como manipular e mitigar dados de dispositivos compartilhados usando a compilação e sobre como entender a exposição de dispositivos compartilhados em seus dados usando o Serviço de consultas. |
| Novas informações sobre fatores de solicitação no desempenho do Analysis Workspace | Uma nova seção de [Fatores de solicitação](/help/technotes/optimizing-performance.md#request-factors) no artigo [Otimizar o desempenho do Analysis Workspace](/help/technotes/optimizing-performance.md) explica como as solicitações são processadas e os vários fatores que influenciam os tempos de processamento. |
| Espaço de trabalho e componentes | Atualização da documentação sobre projetos do Analysis Workspace (projetos, visualizações e painéis) e componentes (anotações, dimensões, métricas (calculadas), segmentos, intervalos de datas, alertas, projetos agendados e públicos-alvo). |
| Análise guiada | Atualização da documentação com a disponibilidade da [Análise guiada](/help/guided-analysis/overview.md) no Analysis Workspace. |
| Atualização da documentação de público-alvo | Ao [criar um público-alvo](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-components/audiences/publish) a partir de uma visualização no Analysis Workspace, os segmentos de painel e segmentos de coluna agora são incluídos como critérios adicionais. |
| **Setembro de 2024** | |
| Atualização de dados de resumo | Atualização de artigos de dados de resumo com informações sobre como usar corretamente [dados de pesquisa](/help/data-views/summary-data.md#lookup-data) ao gerar relatórios sobre dados de resumo. |
| Atualização de extensão do BI | Adição da seção [padrões e limitações](/help/data-views/bi-extension.md#defaults-and-limitations) à documentação de extensão do BI. |
| Alertas | Adição de documentação para a funcionalidade [Alertas](/help/components/c-intelligent-alerts/intelligent-alerts.md), agora disponível no Customer Journey Analytics. |
| Informações adicionais na coluna “Usado em” no gerenciador de métricas calculadas e no gerenciador de segmentos | A coluna “Usado em” no [gerenciador de métricas calculadas](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager) e no [gerenciador de segmentos](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-components/cja-filters/manage-filters) contém as seguintes novas áreas de relatórios: Report Builder e componentes ad-hoc |
| **Agosto de 2024** | |
| Um exemplo de projeto B2B | Adição de um [caso de uso](/help/use-cases/b2b/example.md) documentando como definir, configurar e relatar dados B2B baseados em nível de perfil (pessoa) no Customer Journey Analytics usando a nova funcionalidade [Transformar conjuntos de dados para pesquisas B2B](/help/connections/transform-datasets-b2b-lookups.md). |
| Casos de uso de exportação de dados atualizados | Adição de exemplos de consulta mais detalhados ao [Serviço de consultas (Destilador de dados) e Conjuntos de dados de exportação](/help/use-cases/data-export/queryservice-export-datasets.md) para ilustrar como aplicar corretamente a atribuição entre sessões usando uma janela de retrospectiva. |
| Dados de resumo | Adição de documentação sobre [dados de resumo](/help/data-views/summary-data.md), [configurações do componente do grupo de dados de resumo](/help/data-views/component-settings/summary-data-group.md) e um [caso de uso de dados de resumo](/help/use-cases/data-views/summary-data.md). |
| **Julho de 2024** | |
| Adição de informações sobre métricas calculadas rápidas | Atualização das informações em [Métricas](/help/components/apply-create-metrics.md) para esclarecer a diferença entre [métricas calculadas criadas no construtor de métricas calculadas](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects) e [as criadas como métricas calculadas rápidas em um determinado projeto](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project). Também foram adicionados mais detalhes sobre como criar métricas calculadas rápidas.<p>As métricas calculadas criadas no construtor de métricas calculadas estão disponíveis na lista de componentes e podem ser aplicadas aos projetos em toda a organização, enquanto as métricas calculadas criadas como métricas calculadas rápidas estão disponíveis somente no projeto em que foram criadas.</p><p>As informações encontradas em [Criar métricas](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md) também foram atualizadas para fornecer esclarecimentos semelhantes.</p> |
| Função de desduplicação de campo derivado | Adição de documentação sobre a função [desduplicar](/help/data-views/derived-fields/derived-fields.md#deduplicate) campo derivado. |
| Mensagens de erro comuns atualizadas | Atualizações secundárias feitas nas [mensagens de erro comuns](/help/analysis-workspace/workspace-faq/error-messages.md). |
| **Junho de 2024** | |
| Atualização do nome do produto que se refere aos recursos de mídia de streaming | As instâncias do “Media Analytics” e da “Mídia de streaming” foram substituídas pelo nome “Complemento da Coleção de mídia de streaming” e “Coleção da mídia de streaming” ao se referirem ao conjunto de recursos de mídia de streaming que coletam dados de mídia de streaming e os exibem no Analysis Workspace. <p>Essas atualizações estão disponíveis na documentação do Customer Journey Analytics, bem como na documentação da [Coleção de mídia de streaming](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/media-overview).</p> |
| Compilação baseada em gráfico | Atualização e reestruturação da [documentação de compilação](/help/stitching/overview.md) com a introdução da compilação baseada em gráfico. |
| Assistente de IA | Adição de [documentação](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant) sobre o Assistente de IA para o Customer Journey Analytics. |
| Transformar conjunto de dados para pesquisas B2B | Adição de documentação sobre como oferecer suporte a [pesquisas com base em pessoas em dados B2B](/help/connections//transform-datasets-b2b-lookups.md) (incluindo contas, oportunidades, listas de marketing e campanhas) usando a transformação de conjuntos de dados de pesquisa B2B. |
| Funções de campo derivado e modelos de função | Adição de documentação sobre as funções de campo derivado adicionais ([Matemática](/help/data-views/derived-fields/derived-fields.md#math), [Próxima ou Anterior](/help/data-views/derived-fields/derived-fields.md#next-or-previous) e [Resumir](/help/data-views/derived-fields/derived-fields.md#summarize)) e [modelos de função](/help/data-views/derived-fields/derived-fields.md#function-templates). |
| **Maio de 2024** | |
| Integração do Target | Adição do [artigo à seção de integração da Adobe](/help/integrations/at.md) sobre como integrar o Target ao Customer Journey Analytics. |
| Informações necessárias ao exportar relatórios do Customer Journey Analytics para a Google Cloud Platform ao usar restrições de política da organização | Adição da ID de organização da Google Cloud Platform de propriedade da Adobe à documentação [Configurar locais de exportação da nuvem](/help/components/exports/cloud-export-locations.md) para exportar relatórios do Customer Journey Analytics para a Google Cloud Platform. <p>Essas informações são necessárias somente para organizações que estejam usando as [Restrições de política da organização](https://cloud.google.com/storage/docs/org-policy-constraints) na Google Cloud Platform.</p> |
| Documentação sobre a adição de componentes a projetos | Adição de informações gerais sobre como [adicionar os vários tipos de componente a projetos no Analysis Workspace](/help/components/use-components-in-workspace.md). |
| Casos de uso de exportação de dados | Conjunto de novos artigos que descrevem [casos de uso de exportação de dados](/help/use-cases/data-export/overview.md) e como usar as funcionalidades da Experience Platform e do Customer Journey Analytics para implementar esses casos de uso |
| Nova documentação para atualização do Adobe Analytics para o Customer Journey Analytics | Para organizações que estão atualizando do Adobe Analytics para o Customer Journey Analytics, há várias opções de atualização e várias considerações a serem levadas em conta com base na implementação atual do Adobe Analytics em uma organização e nas metas de longo prazo.<p>Novos recursos de documentação agora estão disponíveis para ajudar você a entender melhor:</p><ul><li>Os vários caminhos de atualização existentes</li><li>Quais caminhos de atualização estão disponíveis com base na implementação atual do Adobe Analytics de uma organização</li><li>As vantagens e desvantagens de cada caminho de atualização</li><li>Orientação passo a passo para cada caminho de atualização</li><li>Considerações para manuseio de dados históricos</li><li>E muito mais.</li></ul><p>[Introdução à atualização para o Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md).</p> |
| Atualização da documentação sobre intervalos de datas personalizados | Atualização de capturas de tela e procedimentos relacionados a [exemplos de intervalos de datas](/help/components/date-ranges/custom-date-ranges.md) para corresponder aos recursos e ao design atuais do produto. |
| Informações gerais sobre Dimensões | Adição de informações sobre [dimensões](/help/components/dimensions/overview.md). |
| Exemplos de conectores de origem | Adição de exemplos de conectores de origem disponíveis ao descrever como [usar um conector de origem](/help/data-ingestion/sources.md#use-a-source-connector) para assimilar dados. |
| **Abril de 2024** | |
| Previsão de técnicas estatísticas | Adição de artigo que descreve as [técnicas estatísticas usadas no serviço de previsão](../analysis-workspace/c-forecast/statistics-forecasting.md). |
| Adição de informações recomendando a Exportação de tabela completa para dimensões de alta cardinalidade | Adição de marcador em [Práticas recomendadas para dimensões de alta cardinalidade](/help/components/dimensions/high-cardinality.md) para recomendar o uso da Exportação de tabela completa em dimensões de alta cardinalidade. |
| Adição de documentação sobre Legendas inteligentes em cartões de pontuação móveis | As [Legendas inteligentes](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions) podem ajudar leigos a entender melhor seus dados sem a ajuda de analistas. |
| Nova documentação dos recursos do Adobe Product Analytics | <ul><li>[Matriz de recursos](/help/guided-analysis/types/funnel.md)</li><li>[Retenção](/help/guided-analysis/types/retention.md) aprimorada</li><li>[Insights aprimorados no funil](/help/guided-analysis/types/funnel.md)</li><li>Comparar eventos em uma única etapa de funil</li></ul> |
| **Março de 2024** | |
| A coluna “Usado em” disponibiliza informações de uso apenas a partir de setembro de 2023. | Esclarecimento de que as informações de uso relacionadas à coluna **Usado em** na [página de destino de projetos](/help/getting-started/landing.md) mostram apenas dados a partir de setembro de 2023. |
| Adição de documentação sobre o aprimoramento de permissões para componentes do espaço de trabalho somente de projeto | Se você compartilhar um projeto com outros usuários, esses usuários poderão editar [segmentos rápidos](/help/components/segments/seg-quick.md) e outros componentes exclusivos do projeto que estão incorporados no projeto compartilhado. |
| **Fevereiro de 2024** | |
| Atualizações na documentação de compartilhamento do projeto | Adição de informações sobre como [exibir projetos compartilhados com você](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you).<p>Simplificação das informações sobre [compartilhamento de projetos individuais ou de vários projetos](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role).</p> |
| Adição de requisitos de permissão para fazer upload de arquivos no Azure SAS e no Azure RBAC ao configurar locais de exportação para a nuvem | Adição de requisitos de permissão exatos para fazer upload de arquivos no Azure SAS e no Azure RBAC ao [configurar contas de exportação para a nuvem](/help/components/exports/cloud-export-accounts.md) e [configurar locais de exportação para a nuvem](/help/components/exports/cloud-export-locations.md). |
| Adição de requisitos de permissão para fazer upload de arquivos em buckets GCP e Amazon S3 Role ARN ao configurar locais de exportação para a nuvem | Adição de requisitos de permissão exatos para fazer upload de arquivos em buckets Amazon S3 Role ARN e da Google Cloud Platform ao [configurar locais de exportação para a nuvem](/help/components/exports/cloud-export-locations.md). |
| Esclarecimento de que os administradores de produtos sempre têm acesso à exportação de tabelas completas | As seguintes alterações foram feitas para esclarecer que os usuários com a função de Administrador de produto atribuída têm acesso à exportação de tabelas completas do Analysis Workspace por padrão: <ul><li>Adição de um novo marcador a [Permissões padrão de administrador de produto](/help/technotes/access-control.md#product-admin-default-permissions).</li><li>Adição de uma observação nos [requisitos mínimos para exportar tabelas completas para a nuvem](/help/analysis-workspace/export/export-cloud.md#minimum-requirements).</li></ul> |
| Esclarecimento de que os segmentos são recriados durante a migração de componentes do Adobe Analytics | No [Guia do usuário do Adobe Analytics](/help/getting-started/aa-to-cja-user.md), foi esclarecido que os segmentos são recriados automaticamente no Adobe Analytics como parte do processo de migração de componentes e não precisam ser recriados manualmente. |
| Detalhes dos registros ignorados | Adição de documentação sobre a funcionalidade de detalhes de registros ignorados em Conexões. Consulte [Detalhes de conexão](../connections/manage-connections.md#connection-details) para obter mais informações. |
| **Janeiro de 2024** | |
| Previsão | Adição de documentação sobre [previsão](../analysis-workspace/c-forecast/forecasting.md), o novo recurso do Analysis Workspace para prever uma métrica padrão ou calculada com qualquer granularidade de tempo aceita (por hora, dia, semana, mês e ano) para tabelas de forma livre e gráficos de linhas. |
| Atualização da documentação para adicionar contas e locais ao exportar tabelas completas | Atualização da documentação para refletir pequenas atualizações de interface ao configurar uma nova conta ou local ao [exportar tabelas completas do Analysis Workspace](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace).<p>Uma nova opção [!UICONTROL **Adicionar conta**] está disponível no menu suspenso [!UICONTROL **Conta**]. A opção [!UICONTROL **Adicionar local**], que estava disponível anteriormente como um botão ao lado do menu suspenso [!UICONTROL **Nome do local**], agora está disponível no próprio menu. |
| Novas informações de migração de componente ao migrar do Adobe Analytics | Adição de informações sobre a [Evolução do Adobe Analytics](/help/getting-started/aa-to-cja.md) que faz referência aos novos recursos de [migração de componentes](https://experienceleague.adobe.com/pt-br/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration) documentados no Guia de administração do Adobe Analytics. |
| Esclarecimento de que determinadas informações estão disponíveis somente para administradores | Adição de informações notificando que as colunas “Usado pela última vez” e “Usado em” descritas no [Gerenciador de métricas calculadas](/help/components/calc-metrics/cm-workflow/cm-manager.md) e [Gerenciador de segmentos](/help/components/segments/seg-manage.md) estão disponíveis somente para admins de sistema. |
| Permissões necessárias para exportar conjuntos de dados | Adição de informações explicando as [permissões necessárias](/help/technotes/access-control.md) para exportar conjuntos de dados para destinos na nuvem. |
| Gerenciar conexões | Atualização do artigo [Gerenciar conexões](../connections/manage-connections.md) com base no feedback do cliente. |
| Campos derivados | Adição de resumo das [limitações](/help/data-views/derived-fields/derived-fields.md#limitations) da função e explicação sobre como determinar o número de [operadores](/help/data-views/derived-fields/derived-fields.md#operators) usados em uma função. |

{style="table-layout:auto"}


## 2023

| Recurso | Descrição |
| --- | --- |
| **Dezembro de 2023** | |
| Data centers | Adição de um artigo sobre [locais de hospedagem](../technotes/data-centers.md) do Customer Journey Analytics. |
| Medidas de proteção | Adição de artigo listando as [medidas de proteção](../technotes/guardrails.md) do Customer Journey Analytics. |
| Atualizações de conversão de moeda | Esclarecimento da documentação sobre como [configurar a conversão de moeda](/help/data-views/component-settings/format.md). |
| Atualizações na documentação de Detecção de anomalias | A documentação de Detecção de anomalias estava localizada anteriormente em uma seção sobre o Virtual Analyst. Foram feitas as seguintes alterações: <ul><li>O termo Virtual Analyst foi removido da documentação.</li><li>A seção sobre [Detecção de anomalias](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md) foi movida para diretamente abaixo da seção do Analysis Workspace.</li></ul> |
| **Outubro de 2023** | |
| Uso de campo derivado para definir metas/objetivos | Adição do artigo de [caso de uso](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md) ilustrando como usar campos derivados para definir metas/objetivos e gerar relatórios sobre eles. |
| Exportação de tabelas completas para a nuvem | Adição de documentação sobre a exportação de tabelas completas com milhões de linhas do Espaço de trabalho para destinos na nuvem. <p>A exportação de tabelas completas oferece entregas únicas ou agendadas de tabelas de dados projetadas no espaço de trabalho com suporte para até cinco detalhamentos, cinco métricas, segmentos e métricas calculadas, tudo em uma tabela concatenada. Essa é a evolução dos relatórios do Data Warehouse no Adobe Analytics, com muitos recursos novos e frequentemente solicitados que não estão disponíveis no Data Warehouse atualmente.</p><p>Para obter mais informações, consulte [Exportação de relatórios do Customer Journey Analytics para a nuvem](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=pt-BR). |
| Gerenciador de atividades de relatórios | Adição de documentação para o Gerenciador de atividades de relatórios. <p>O Gerenciador de atividades de relatórios permite ver a capacidade de geração de relatórios de cada conexão na sua organização. Ele oferece visibilidade detalhada do consumo de relatórios à administração para maior facilidade no diagnóstico e na correção de problemas de capacidade durante os horários de pico de relatórios.</p> <p>Os seguintes novos artigos foram adicionados:<ul><li>[Visão geral do Gerenciador de atividades de relatórios](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[Exibir atividade de relatórios no Gerenciador de atividades de relatórios](/help/reporting-activity-manager/reporting-activity.md)</li><li>[Cancelar solicitações no Gerenciador de atividades de relatórios](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| Novas colunas em páginas de gerenciamento | Novas colunas documentadas agora estão disponíveis no [Gerenciador de métricas calculadas](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=pt-BR) e no [Gerenciador de segmentos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=pt-BR). |
| Comparação com o Adobe Analytics | Adição de uma [página de visão geral](../getting-started/aa-vs-cja/overview.md) como introdução sobre como comparar e entender as diferenças entre o Customer Journey Analytics e o Adobe Analytics. |
| Funcionalidade adicional de campos derivados | Atualização da documentação da nova função [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup). |
| **Setembro de 2023** | |
| Estrutura de artigos atualizada para o painel Tempo gasto com reprodução de mídia | A pasta chamada Tempo gasto com reprodução de mídia foi removida e seu conteúdo foi combinado em um único artigo: [Painel Tempo gasto com reprodução de mídia](/help/analysis-workspace/c-panels/media-playback-time-spent.md). <p>Essa alteração está mais de acordo com a documentação de outros painéis.</p> |
| Funcionalidade adicional de campos derivados | Atualização da documentação das novas funções de [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) e [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim), e dos recursos de CSV adicionados à função de [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify). |
| Coleta de dados regionais | [Perguntas frequentes](../getting-started/cja-faq.md#12-regional-data-collection) atualizadas com informações sobre a coleta de dados regionais ao usar o Customer Journey Analytics. |
| **Agosto de 2023** | |
| Painel Tempo gasto com a reprodução da mídia | O conteúdo do [Painel Tempo gasto com reprodução de mídia](/help/analysis-workspace/c-panels/media-playback-time-spent.md) foi atualizado para melhorar a legibilidade. |
| Aprimoramentos do Report Builder | O conteúdo de [Agendar pastas de trabalho](/help/report-builder/schedule-reportbuilder.md) foi atualizado para fornecer informações sobre como baixar tarefas agendadas. O conteúdo de [Criar um bloco de dados](/help/report-builder/create-a-data-block.md) foi atualizado para fornecer informações sobre como usar a data inicial como uma dimensão. |
| O conteúdo sobre gerenciamento de projetos programados foi movido | Um novo artigo no Guia de componentes do Analytics chamado [Projetos programados](/help/components/scheduled-projects-manager.md) foi criado. Este conteúdo estava anteriormente localizado no artigo [Agendar projetos](/help/analysis-workspace/export/t-schedule-report.md) do Guia de ferramentas do Analytics. |
| Compatibilidade com recursos do Adobe Customer Journey Analytics | Foram adicionadas mais informações na tabela *Compatível de uma nova maneira* sobre os recursos de sessão no Customer Journey Analytics em comparação ao Adobe Analytics. [Saiba mais](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| Evolução a partir do Adobe Analytics | Atualização da seção *(Re)configurar canais de marketing* com uma referência ao modelo de função Canais de marketing de campos derivados. [Saiba mais](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| Guias de início rápido de ingestão de dados para aplicativos móveis e outras plataformas | Adição de guias de início rápido para ingestão de dados, que descrevem como ingerir e usar dados de aplicativos móveis ou outras plataformas (como aplicativos de desktop, jogos em consoles, aplicativos em decodificadores de sinais e dispositivos de IoT) no Customer Journey Analytics. [Saiba mais](../data-ingestion/data-ingestion.md) |
| **Julho de 2023** | |
| Configurações da sessão | Adição de um tópico para esta configuração de visualização de dados. [Saiba mais](/help/data-views/session-settings.md) |
| Adobe Product Analytics | O Adobe Product Analytics fornece uma nova maneira de interagir com dados e insights de vários canais no Customer Journey Analytics. Esses novos recursos permitem que as equipes de produtos utilizem o autoatendimento de dados e insights sobre a experiência do produto por meio de fluxos de trabalho de [análise guiada](/help/guided-analysis/overview.md). |
| Campos derivados | Um [campo derivado](/help/data-views/derived-fields/derived-fields.md) permite definir manipulações de dados (muitas vezes complexas) a qualquer momento, por meio de um construtor de regras personalizável. |
| A compatibilidade de pesquisa foi expandida para dados de perfil e pesquisa | Fornece a capacidade de adicionar conjuntos de dados como pesquisas de campos nos conjuntos de dados de perfil ou pesquisa. Anteriormente, somente os conjuntos de dados de eventos eram compatíveis. [Saiba mais](/help/connections/create-connection.md) |
| Aprimoramentos do Report Builder | <ul><li>[Filtrar a partir da célula para vários blocos de dados](/help/report-builder/select-data-view.md)</li><li>[Mostrar e ocultar cabeçalhos de linha e de coluna](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block#build-the-data-block)</li></ul> |
| Pesquisas geográficas da Edge Network | As [Configurações de sequência de dados](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=pt-BR) têm um serviço de pesquisa geográfica que fornece dados geográficos unificados. |
| **Junho de 2023** | |
| Análise de vários canais e compilação | Em antecipação às próximas alterações que habilitarão a compilação e para esclarecer ainda mais como a análise de vários canais pode ser elevada usando a compilação, a documentação relacionada a esta funcionalidade foi editada para se referir à [análise de vários canais](../use-cases/cross-channel/cross-channel.md) como um recurso e caso de uso do Customer Journey Analytics e à [compilação](../stitching/overview.md) como uma funcionalidade importante para alcançar esse objetivo. |
| Acesso do Power BI e do Tableau às visualizações de dados do Customer Journey Analytics | A extensão do BI para o Customer Journey Analytics permite acesso SQL às exibições de dados que você definiu no Customer Journey Analytics. [Saiba mais](/help/data-views/bi-extension.md) |
| Visualizações de dados do Adobe Journey Optimizer | Admins do Customer Journey Analytics têm acesso a algumas visualizações de dados adicionais, chamadas de “Visualização de dados do AJO (nome da sandbox)”. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration). |
| Conversão de moeda | Atualização da documentação sobre compatibilidade com [conversão de moeda](../data-views/component-settings/format.md#currency). |
| Atualizações de métricas calculadas | As seguintes atualizações foram feitas na documentação das métricas calculadas para alinhá-la à funcionalidade atual do Customer Journey Analytics: <ul><li>Atualização da lista de [métricas calculadas padrão](/help/components/calc-metrics/default-calcmetrics.md) disponível no Customer Journey Analytics</li><li>Atualização dos procedimentos e capturas de tela em vários artigos de métricas calculadas </li></ul> |
| **Maio de 2023** | |
| Documentação do Deep Linking (aplicativo para dispositivos móveis) | Permite que usuários enviem links para cartões de pontuação que os levarão diretamente ao projeto do cartão de pontuação no aplicativo. [Saiba mais](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=pt-BR#share-scorecards-using-a-shareable-link) |
| Documento sobre “Selecionar visualização de dados da célula” no Construtor de relatórios | Esse recurso permite que os usuários selecionem a visualização de dados para um bloco de dados de uma célula. [Saiba mais](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=pt-BR) |
| Documentação para Tela inicial atualizada do aplicativo de painéis do Analytics (aplicativo para dispositivos móveis) | A nova tela inicial atualizada permite visualizar todos os cartões de pontuação em uma lista consolidada. [Saiba mais](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=pt-BR#use-dashboards) |
| Atualização de otimização | Artigo atualizado sobre [Otimização de desempenho do Customer Journey Analytics](/help/technotes/optimizing-performance.md) |
| Visão geral do Analysis Workspace | [Visão geral do Analysis Workspace](/help/analysis-workspace/home.md) atualizado para incluir informações gerais e links para o conteúdo relevante. |
| Criar projetos | Criou um novo artigo que explica detalhadamente como [Criar projetos](/help/analysis-workspace/build-workspace-project/create-projects.md) no Analysis Workspace. |
| Classificar componentes no painel esquerdo | Foram adicionadas informações sobre como classificar a lista de componentes no painel esquerdo.Consulte a seção “Pesquisar, filtrar e classificar a lista de componentes” em [Visão geral dos componentes](/help/components/overview.md). |
| Excluir linhas que contenham dimensões dinâmicas em uma tabela de forma livre | Foram adicionadas informações sobre como excluir rapidamente linhas específicas que contenham dimensões dinâmicas usando o ícone x. Consulte a seção “Excluir rapidamente linhas específicas de uma tabela” em [Filtrar e classificar tabelas](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). |
| Botão para adicionar uma visualização dentro de um painel | Foram adicionadas informações sobre um novo botão na parte inferior de cada painel no Analysis Workspace que permite adicionar uma visualização rapidamente. Consulte a seção “Adicionar visualizações a um painel” em [Visão geral das visualizações](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md). |
| Documentação das legendas inteligentes | Enriqueça a narrativa para usuários com [resumos em linguagem natural](/help/analysis-workspace/visualizations/intelligent-captions.md) de uma visualização em linha. |
| Campos derivados | Adição de documentação para a funcionalidade de [campos derivados](../data-views/derived-fields/derived-fields.md). |
| **Abril de 2023** |  |
| Vídeo sobre como usar segmentos como dimensões | Atualização do vídeo sobre o uso de segmentos como dimensão. <p>Este vídeo está vinculado à página [Criar segmentos](/help/components/segments/seg-create.md).</p> <p>Este é um link direto para o vídeo: [Usar segmentos como dimensões no Analysis Workspace](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=pt-BR).</p> |
| Documentação do segmento | Adição de um artigo sobre o uso do [Construtor de segmentos](/help/components/segments/seg-builder.md). <p>Documentação simplificada em [Criar segmentos](/help/components/segments/seg-create.md) e [Visão geral de segmentação](/help/components/segments/seg-overview.md).</p> |
| Atualização da documentação do painel Experimentação | Adição de uma seção sobre [interpretação de dimensões não aleatórias](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/panels/experimentation#non-randomized). |
| Segmentos do projeto (segmentos rápidos e ad hoc) | Documentação simplificada sobre segmentos do projeto e remoção de informações duplicadas. As etapas para criar segmentos ad hoc agora estão combinadas com as etapas de [criação de segmentos rápidos](/help/components/segments/seg-quick.md). |
| **Março de 2023** | |
| Integrar dados da Gestão de decisões | Adição de um conteúdo que explica como [integrar os dados da gestão de decisões do Adobe Journey Optimizer no Customer Journey Analytics](/help/integrations/ajo-od.md). |
| Criar histórias de dados em cartões de pontuação móveis | Uma [história de dados](/help/mobile-app/create-scorecard.md#create-data-stories) é uma coleção de pontos de dados de suporte, contexto comercial e métricas relacionadas com base em um tema ou métrica central. |
| Compatibilidade de recursos atualizada | Atualização do [suporte a recursos do Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) com uma tabela de recursos disponíveis no Customer Journey Analytics, mas não disponíveis ou compatíveis com o AA. |
| Métricas calculadas padrão | Adição de conteúdo explicando as [métricas calculadas padrão fornecidas pela Adobe](/help/components/calc-metrics/default-calcmetrics.md). |
| Dicionário de dados | <p>Adição de uma nova documentação para o Dicionário de dados, incluindo uma [Visão geral](/help/components/data-dictionary/data-dictionary-overview.md), [Exibição](/help/components/data-dictionary/view-data-dictionary.md), [Edição](/help/components/data-dictionary/edit-entries-data-dictionary.md) e [Monitoramento](/help/components/data-dictionary/monitor-data-dictionary-health.md) do Dicionário de dados.</p><p>As informações sobre [Adição de descrições de componentes](/help/components/add-component-descriptions.md) foram atualizadas para considerar a funcionalidade do Dicionário de dados.</p> |
| Compartilhamento de links para projetos (sem necessidade de logon) | <p>Atualização da documentação existente para explicar como compartilhar um link de somente leitura de um projeto com pessoas que não têm acesso ao Analysis Workspace.</p> <p>A documentação do usuário atualizada inclui [Compartilhar projetos](/help/analysis-workspace/curate-share/share-projects.md) e [Criar links compartilháveis](/help/analysis-workspace/curate-share/shareable-links.md).</p> <p>As opções para administradores foram adicionadas a [Preferências](/help/analysis-workspace/user-preferences.md).</p> |
| **Fevereiro de 2023** | |
| Comparar soluções do Customer Journey Analytics às soluções de BI | Novo documento que apresenta uma [comparação](../getting-started/cja-vs-bi.md) do Customer Journey Analytics com soluções típicas de BI. |
| Atualização da documentação do Audiences | Nova seção sobre [considerações de latência](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-components/audiences/publish#latency). |
| Atualização da documentação do Audiences | Depois de criar um público-alvo, a Adobe cria um [segmento de transmissão da Experience Platform para cada novo público-alvo do Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=pt-BR#after-audience-created). |
| Calendários e intervalos de datas do Espaço de trabalho | Conteúdo atualizado para descrever intervalos de datas relativas, atualizações de cálculo de fórmulas e alterações na interface do calendário. Consulte [Sobre intervalos de datas relativas do painel](/help/components/date-ranges/overview.md#custom-date-ranges). |
| Cartões de pontuação para dispositivos móveis | Nova seção de documentação para descrever como mostrar e ocultar intervalos de datas de comparação. Consulte [Mostrar intervalos de datas de comparação](/help/mobile-app/create-scorecard.md#show-comparison-dates) no Customer Journey Analytics. |
| **Janeiro de 2023** | |
| Filtrar e classificar tabelas | Conteúdo atualizado (incluindo a adição de procedimentos e a explicação das opções disponíveis) no artigo [Filtrar e classificar tabelas](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md). Anteriormente, o nome desse artigo era “Paginação, filtragem e classificação de tabelas”. |
| Guias de início rápido de ingestão de dados | Nova seção de documentação sobre como [assimilar e usar dados](/help/data-ingestion/data-ingestion.md) no Customer Journey Analytics. |
| Pastas do espaço de trabalho | Páginas dedicadas para [Gerenciamento de pastas](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md). |
| Preferências do usuário do espaço de trabalho | Várias preferências adicionais de usuário estão disponíveis em [Preferências](/help/analysis-workspace/user-preferences.md). |
| Salvar automaticamente projetos do espaço de trabalho | Conteúdo atualizado para incluir a funcionalidade de salvamento automático em [Salvar projetos](/help/analysis-workspace/build-workspace-project/save-projects.md). |
| Página de destino | Novas atualizações da [página de destino](/help/getting-started/landing.md). |
| Programar pastas de trabalho | Página dedicada para descrever como [Programar pastas de trabalho](/help/report-builder/schedule-reportbuilder.md) no Report Builder. |
| Compatibilidade da matriz de objetos com conjuntos de dados de perfil e pesquisa | Atualização do [Uso de matrizes de objetos](/help/use-cases/object-arrays.md) e da [Assimilação de públicos-alvo da Adobe Experience Platform](/help/use-cases/data-ingestion/ingest-aep-segments.md) para refletir a compatibilidade de matrizes de objetos com conjuntos de dados de perfil e pesquisa. |

{style="table-layout:auto"}

## 2022

| Data | Atualizar descrição |
| --- | --- |
| **Dezembro de 2022** |  |
| 16 de dezembro de 2022 | Novo tópico sobre [gerenciamento do uso de dados do Customer Journey Analytics](/help/technotes/estimate-usage.md). |
| **Outubro de 2022** | |
| Outubro de 2022 | Novo tópico sobre [proteção por senha de projetos agendados](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=pt-BR#password). Este recurso é compatível com a [preparação para a HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Outubro de 2022 | Novo tópico sobre [Chaves gerenciadas pelo cliente](/help/privacy/cmk.md). Este recurso é compatível com a [preparação para a HIPAA](https://www.adobe.com/trust/compliance/hipaa-ready.html). |
| Outubro de 2022 | Novo tópico sobre [logs de auditoria do Customer Journey Analytics](/help/privacy/audit-log.md). |
| Outubro de 2022 | Novo tópico sobre visualização do [Resumo da métrica principal](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=pt-BR). |
| Outubro de 2022 | Nova seção sobre [funcionalidades data e data-hora em visualizações de dados](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-usecases/data-views/data-views-usecases#date) |
| Outubro de 2022 | Aplicativo móvel: Novo tópico sobre [exibições de detalhes personalizados](https://experienceleague.adobe.com/pt-br/docs/analytics/analyze/mobapp/create-scorecard#view-detail-slides). |
| Outubro de 2022 | Atualizações do tópico [Suporte a recursos do Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| **Setembro de 2022** | |
| Setembro de 2022 | Novo caso de uso sobre a [migração de dados do Google Analytics para o Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md). |
| Setembro de 2022 | Novo tópico sobre [Gráficos de combinação](/help/analysis-workspace/visualizations/combo-charts.md) no espaço de trabalho. |
| Setembro de 2022 | Novo tópico sobre o [Painel de experimentação](/help/analysis-workspace/c-panels/experimentation.md) no espaço de trabalho. |
| **Agosto de 2022** | |
| Agosto de 2022 | Artigo da Adobe Experience Platform sobre [Suporte entre regiões do conector de origem do Analytics](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=pt-BR). |
| Agosto de 2022 | Atualização significativa do artigo sobre [controle de acesso do Customer Journey Analytics](/help/technotes/access-control.md). |
| Agosto de 2022 | Novo artigo sobre [compatibilidade do Customer Journey Analytics com rótulos e políticas de governança de dados](/help/data-views/data-governance.md). |
| Agosto de 2022 | Novo artigo sobre [Comparação da terminologia de dados do Analytics transmitidos pelo conector de origem do Analytics](/help/getting-started/aa-vs-cja/terminology.md). |
| Agosto de 2022 | Nova documentação sobre [Publicação de público-alvo no perfil do cliente em tempo real](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=pt-BR). |
| **Julho de 2022** | |
| Julho de 2022 | Documentação do [painel Tempo gasto com a reprodução de mídia](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=pt-BR). |
| Julho de 2022 | Documentação do [painel Visualizador simultâneo de mídia](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=pt-BR). |
| Julho de 2022 | Documentação de relatórios de [primeira sessão](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=pt-BR#new-repeat). |
| **Junho de 2022** | |
| Junho de 2022 | Novo artigo sobre [AAID, ECID, AACUSTOMID e o conector de origem do Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=pt-BR) |
| Junho de 2022 | Novo artigo sobre [Regras de processamento do Adobe Analytics, VISTA e classificações em relação ao preparo de dados do conector de origem do Analytics](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md). |
| Junho de 2022 | Novo artigo sobre [ambientes de relatórios virtuais e ambientes de sandbox](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md). |
| Junho de 2022 | Novo artigo sobre [comparação do processamento de dados entre os recursos de relatório do Adobe Analytics e do Customer Journey Analytics](/help/getting-started/aa-vs-cja/data-processing-comparisons.md). |
| Junho de 2022 | Novo artigo sobre [combinação de conjuntos de relatórios com esquemas diferentes](/help/use-cases/aa-data/combine-report-suites.md). |
| Junho de 2022 | Novo artigo sobre [compartilhamento de anotações em cartões de pontuação para dispositivos móveis](/help/components/annotations/mobile-annotations.md). |
| Junho de 2022 | Novo artigo sobre [Labs do Analytics no Customer Journey Analytics](/help/labs/labs.md). |
| Junho de 2022 | Nova seção sobre [suporte para campos numéricos como chaves de pesquisa e valores de pesquisa](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=pt-BR#numeric). |
| Junho de 2022 | Atualizações do [Fluxo de trabalho de visualização](/help/analysis-workspace/visualizations/c-flow/create-flow.md). |
| **Maio de 2022** | |
| Maio de 2022 | Atualização significativa do artigo sobre [criação de conexões](/help/connections/create-connection.md) no Customer Journey Analytics. |
| Maio de 2022 | Novo artigo sobre como [gerenciar blocos de dados no Report Builder do Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=pt-BR). |
| Maio de 2022 | Novo artigo sobre [ingestão de públicos-alvo da Adobe Experience Platform no Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md). |
| **Abril de 2022** | |
| Abril de 2022 | Documentação sobre [substrings de dimensão](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=pt-BR). |
| Abril de 2022 | Novo [guia do usuário do Customer Journey Analytics para usuários do Adobe Analytics](/help/getting-started/aa-to-cja-user.md). |
| **Março de 2022** | |
| Março de 2022 | Nova [documentação da API de anotações do Customer Journey Analytics](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/). |
| Março de 2022 | Nova documentação sobre [Anotações no Espaço de trabalho](/help/components/annotations/overview.md). |
| Março de 2022 | Conteúdo com muitas atualizações sobre [estimativa do tamanho da conexão](/help/getting-started/cja-faq.md). |
| **Fevereiro de 2022** | |
| Fevereiro de 2022 | Um novo guia destinado a admins que estão migrando do Adobe Analytics para o Customer Journey Analytics: [Evolução do Adobe Analytics para o Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=pt-BR) |
| **Janeiro de 2022** | |
| Janeiro de 2022 | Novo caso de uso para a [utilização de dimensões e métricas de ligação no Customer Journey Analytics](/help/use-cases/data-views/binding-dimensions-metrics.md) |
| Janeiro de 2022 | Foi adicionada uma nova documentação de recursos sobre [dimensões e métricas de ligação](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=pt-BR#binding-dimension) e sobre as novas configurações de alocação de [[!UICONTROL Primeiro conhecimento] e [!UICONTROL Último conhecimento]](/help/data-views/component-settings/persistence.md#allocation-settings) |
| Janeiro de 2022 | Novo artigo sobre [comparação dos dados do Adobe Analytics com os dados de análise no Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=pt-BR) |

{style="table-layout:auto"}

## 2021

| Data | Atualizar descrição |
| --- | --- |
| **Novembro de 2021** | |
| Novembro de 2021 | Atualização da documentação de [[!UICONTROL Registros ignorados]](/help/connections/manage-connections.md) na página Detalhes das conexões. |
| **Outubro de 2021** | |
| Outubro de 2021 | Documentação sobre o [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=pt-BR#) no Customer Journey Analytics. |
| Outubro de 2021 | Documentação da API do [Log de auditoria](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) do Customer Journey Analytics |
| Outubro de 2021 | [Visualizações documentadas para painéis do Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=pt-BR#apply-visualizations) |
| Outubro de 2021 | Documento para a janela contínua de [retenção de dados](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=pt-BR#set-rolling-window-for-connection-data-retention) de [!UICONTROL conexão]. |
| **Setembro de 2021** | |
| Setembro de 2021 | Documento de [desduplicação de métrica](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=pt-BR) |
| Setembro de 2021 | [Suporte a horário de verão para relatórios](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=pt-BR#calendar) |
| Setembro de 2021 | Documentação de [calendários do cliente](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=pt-BR#calendar) |
| Setembro de 2021 | Documentação de [campos booleanos](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=pt-BR) |
| Setembro de 2021 | Divida as configurações do componente nas visualizações de dados em arquivos individuais:<ul><li>Visão geral das configurações de [[!UICONTROL Componente]](/help/data-views/component-settings/overview.md)</li><li>Configurações do componente de [[!UICONTROL Atribuição]](/help/data-views/component-settings/attribution.md)</li><li>Configurações do componente de [[!UICONTROL Comportamento]](/help/data-views/component-settings/behavior.md)</li><li>Configurações do componente de [[!UICONTROL Formato]](/help/data-views/component-settings/format.md)</li><li>Configurações do componente de [[!UICONTROL Inclusão/exclusão]](/help/data-views/component-settings/include-exclude-values.md)</li><li>Configurações do componente de [[!UICONTROL Desduplicação de métrica]](/help/data-views/component-settings/metric-deduplication.md)</li><li>Configurações do componente de [[!UICONTROL Valor nulo]](/help/data-views/component-settings/no-value-options.md)</li><li>Configurações do componente de [[!UICONTROL Persistência]](/help/data-views/component-settings/persistence.md)</li><li>Configurações do componente [[!UICONTROL Agrupamento de valores em buckets]](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| Setembro de 2021 | Nova seção sobre as [implicações da mesclagem de conjuntos de relatórios](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2c-overview/cja-faq#6.-considerations-when-merging-report-suites-in-cja) no Customer Journey Analytics. |
| **Agosto de 2021** | |
| Agosto de 2021 | Nova seção sobre a experiência aprimorada das [Conexões](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=pt-BR) no Customer Journey Analytics. |
| Agosto de 2021 | Nova seção sobre [distinção entre maiúsculas e minúsculas nas dimensões da Visualização de dados](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=pt-BR#configure-behavior-settings). |
| **Junho de 2021** | |
| Junho de 2021 | Nova documentação sobre [versões anteriores do projeto](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=pt-BR#previous-version) no Espaço de trabalho. |
| **Abril de 2021** | |
| Abril de 2021 | Novo tópico sobre [persistência](/help/data-views/component-settings/persistence.md). |
| Abril de 2021 | Nova documentação sobre suporte a projetos agendados no Espaço de trabalho. |
| Abril de 2021 | Novos tópicos sobre a [experiência aprimorada das Visualizações de dados](/help/data-views/data-views.md). |
| Abril de 2021 | Novos tópicos sobre [Assimilação de dados do Google Analytics](/help/use-cases/third-party/ga/overview.md) e [análise desses dados](/help/use-cases/third-party/ga/report.md). |
| Abril de 2021 | Adição de tópico sobre [relatórios agendados](/help/analysis-workspace/export/t-schedule-report.md) no Espaço de trabalho. |
| Abril de 2021 | Novo tópico sobre [dimensões de alta cardinalidade no Customer Journey Analytics](/help/components/dimensions/high-cardinality.md). |
| **Março de 2021** | |
| Março de 2021 | Adição de tópico sobre suporte para [Painéis do Analytics](/help/mobile-app/home.md) (aplicativo móvel). |
| Março de 2021 | Novo tópico sobre [preferências do usuário](/help/analysis-workspace/user-preferences.md) no Espaço de trabalho. |
| **Fevereiro de 2021** | |
| Fevereiro de 2021 | Novo tópico sobre como usar [dimensões do Canal de marketing na Adobe Experience Platform](/help/use-cases/aa-data/marketing-channels.md). |
| Fevereiro de 2021 | Publicação da nova documentação da [API do Customer Journey Analytics](https://www.adobe.io/cja-apis/docs/). |
| **Janeiro de 2021** | |
| Janeiro de 2021 | Novo tópico sobre a [adição de pesquisas globais ao conjunto de dados](/help/connections/standard-lookups.md). |

{style="table-layout:auto"}

## 2020

| Data | Atualizar descrição |
| --- | --- |
| 13 de novembro de 2020 | Novos tópicos sobre [Análise entre canais](/help/stitching/overview.md) permitem recodificar a ID de pessoa de um conjunto de dados e possibilitam uma combinação perfeita de vários conjuntos de dados. |
| 13 de novembro de 2020 | Um novo caso de uso sobre [Importação de dados da central de atendimento e da Web](/help/use-cases/cross-channel/call-center.md) foi adicionado. |
| 10 de novembro de 2020 | Adição de uma seção sobre as implicações da exclusão de componentes de dados nas [Perguntas frequentes](/help/getting-started/cja-faq.md). |
| 2 de novembro de 2020 | Atualizações na página de [suporte de recursos do Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md). |
| Novembro de 2020 | Adição de conteúdo sobre [remoção de limitações de preenchimento retroativo](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=pt-BR#backfill-historical-data) para conexões. |
| 7 de outubro de 2020 | Adição de um tópico sobre [conjuntos de dados de evento combinados](/help/connections/combined-dataset.md). |
| 15 de setembro de 2020 | Adição de um tópico sobre [ingestão de dados](/help/data-ingestion/data-ingestion.md). |
| 2 de setembro de 2020 | Atualização da seção sobre [permissões do usuário](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=pt-BR). |
| Julho de 2020 | Adição de informações sobre a opção [Mapa de identidade para ID de pessoa](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=pt-BR). |
| Julho de 2020 | Adição de um novo tópico sobre [matrizes de objetos](/help/use-cases/object-arrays.md) ou “hierarquias de dados”. |
| 14 de abril de 2020 | Atualizações na interface de usuário mais recente no tópico [Criar conexões](/help/connections/create-connection.md). |
| 27 de fevereiro de 2020 | Atualizações no [suporte de recursos do Customer Journey Analytics](/help/getting-started/aa-vs-cja/cja-aa.md) |
| Dezembro de 2019 | Primeiro rascunho da documentação do Customer Journey Analytics |

{style="table-layout:auto"}
