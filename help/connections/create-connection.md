---
title: Criar Ou Editar Uma Conexão
description: Saiba como criar ou editar uma conexão com um conjunto de dados do Experience Platform no Customer Journey Analytics.
exl-id: b4ac37ca-213b-4118-85e1-8e8f98553c6c
solution: Customer Journey Analytics
feature: Connections
role: Admin
TQID: 'https://experienceleague.adobe.com/90JULA8fFxPQSbVLHr3hJ8o5algJAfNz9SjjLFecyJc'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: cb6c7d24-631f-46e5-9e39-3a2705f73962
    internal-label: Calendar
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 95fa3554038b5e0e9336b8685a19c8fb783a8058
workflow-type: tm+mt
source-wordcount: '11058'
ht-degree: 85%
---
# Criar ou editar uma conexão {#create-or-edit-a-connection}

>[!CONTEXTUALHELP]
>id="cja_connections_recordsadded"
>title="Registros adicionados"
>abstract="O número de registros (linhas) adicionados a uma conexão durante o intervalo de tempo selecionado para os conjuntos de dados escolhidos."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsskipped"
>title="Registros ignorados"
>abstract="O número de registros (linhas) ignorados durante a transferência de dados para uma conexão durante o intervalo de tempo selecionado para os conjuntos de dados escolhidos."

>[!CONTEXTUALHELP]
>id="cja_connections_recordsdeleted"
>title="Registros excluídos"
>abstract="A quantidade de registros (linhas) removidos de uma conexão durante o intervalo selecionado para os conjuntos de dados selecionados."

>[!CONTEXTUALHELP]
>id="cja_connection_lastadded"
>title="Última adição"
>abstract="O carimbo de data e hora do lote mais recente de qualquer conjunto de dados transferido para uma conexão."

>[!CONTEXTUALHELP]
>id="cja_connection_enablerollingdatawindow"
>title="Habilitar janela de dados contínuos"
>abstract="Defina a retenção de dados como uma janela contínua em meses no nível da conexão."

>[!CONTEXTUALHELP]
>id="cja_connection_averagenumberofdailyuses"
>title="Número médio de usos diários"
>abstract="Selecione um intervalo para o número de eventos diários esperados para toda a conexão."

>[!CONTEXTUALHELP]
>id="connections_recordsadded"
>title="Registros adicionados"
>abstract="O número de registros (linhas) adicionados a uma conexão durante o intervalo de tempo selecionado para os conjuntos de dados escolhidos."

>[!CONTEXTUALHELP]
>id="connections_recordsskipped"
>title="Registros ignorados"
>abstract="O número de registros (linhas) ignorados durante a transferência de dados para uma conexão durante o intervalo de tempo selecionado para os conjuntos de dados escolhidos."

>[!CONTEXTUALHELP]
>id="connections_recordsdeleted"
>title="Registros excluídos"
>abstract="O número de registros (linhas) removidos de uma conexão durante o intervalo de tempo selecionado para os conjuntos de dados escolhidos"

>[!CONTEXTUALHELP]
>id="connection_lastadded"
>title="Última adição"
>abstract="O carimbo de data e hora do lote mais recente de qualquer conjunto de dados transferido para uma conexão."

>[!CONTEXTUALHELP]
>id="connection_enablerollingdatawindow"
>title="Habilitar janela de dados contínuos"
>abstract="Defina a retenção de dados como uma janela contínua em meses no nível da conexão."

>[!CONTEXTUALHELP]
>id="connection_averagenumberofdailyuses"
>title="Número médio de usos diários"
>abstract="Selecione um intervalo para o número de eventos diários esperados para toda a conexão."

>[!CONTEXTUALHELP]
>id="connection_change_personid"
>title="Alterar configurações de identidade "
>abstract="Depois de salvar as modificações na interface Conexões, uma alteração na configuração de identidade exclui os dados de conexão desse conjunto de dados. É necessário iniciar manualmente um preenchimento retroativo de dados para o conjunto de dados, com base nas novas configurações.<br/><br/>Pode acontecer um atraso nos relatórios até que o processo de exclusão seja concluído."

>[!CONTEXTUALHELP]
>id="connection_change_accountid"
>title="Alterar ID da conta"
>abstract="Uma alteração na ID da conta exclui todos os dados existentes na conexão e assimila novamente todos os dados do conjunto de dados com base na nova ID da conta. Essa ação pode ter implicações de custos. <br/><br/>Ao selecionar **[!UICONTROL Continuar]**, é possível atrasar os relatórios até que o processo seja concluído."

>[!CONTEXTUALHELP]
>id="connection_change_globalaccountid"
>title="Alterar ID da conta global"
>abstract="Uma alteração na ID da conta global exclui todos os dados existentes na conexão e assimila novamente todos os dados do conjunto de dados com base na nova ID da conta global. Essa ação pode ter implicações de custos. <br/><br/>Ao selecionar **[!UICONTROL Continuar]**, é possível atrasar os relatórios até que o processo seja concluído."

>[!CONTEXTUALHELP]
>id="connection_change_opportunityid"
>title="Alterar ID de oportunidade"
>abstract="Uma alteração da ID de oportunidade exclui todos os dados existentes na conexão e assimila novamente todos os dados do conjunto de dados com base na nova ID de oportunidade. Essa ação pode ter implicações de custos. <br/><br/>Ao selecionar **[!UICONTROL Continuar]**, é possível atrasar os relatórios até que o processo seja concluído."

>[!CONTEXTUALHELP]
>id="connection_change_buyinggroupid"
>title="Alterar ID de grupo de compras"
>abstract="Uma alteração da ID de grupo de compras exclui todos os dados existentes na conexão e assimila novamente todos os dados do conjunto de dados com base na nova ID de grupo de compras. Essa ação pode ter implicações de custos. <br/><br/>Ao selecionar **[!UICONTROL Continuar]**, é possível atrasar os relatórios até que o processo seja concluído."

>[!CONTEXTUALHELP]
>id="connection_change_persistentid"
>title="Alterar ID persistente"
>abstract="Uma alteração da ID persistente exclui todos os dados existentes na conexão e assimila novamente todos os dados do conjunto de dados com base na nova ID persistente. Essa ação pode ter implicações de custos. <br/><br/>Ao selecionar **[!UICONTROL Continuar]**, é possível atrasar os relatórios até que o processo seja concluído."


>[!CONTEXTUALHELP]
>id="connection_use_primary_identity_namespace"
>title="Usar namespace de identidade primário"
>abstract="Detecte e use automaticamente um namespace identityMap definido como **[!UICONTROL primário]**, em cada nível de evento."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/experience-platform/identity/features/namespaces" text="Visão geral do namespace de identidade"


<!-- Start of contextual help entries for CJA connection dialogs -->

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo"
>title="Usar esta conexão no Customer Journey Analytics"
>abstract="Esta opção permite utilizar os recursos de relatório avançados do Customer Journey Analytics com a sua conexão do Journey Optimizer. Esses recursos permitem:<ul><li>Realizar uma análise detalhada dos dados do Journey Optimizer no Customer Journey Analytics.</li><li>Editar a conexão do Journey Optimizer e as visualizações de dados associadas.</li><li>Analisar eventos de jornadas, caminhos de conversa e desempenho da campanha.</li></ul>**Quando esta opção está habilitada, cada linha de dados da conexão conta para as linhas de dados da licença de cada mês para o Customer Journey. E aparece na interface de uso de conexões.**<br><br/> Explore esta opção somente se estiver à vontade com o uso adicional de linhas de dados no Customer Journey Analytics. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_ajo"
>title="Remover esta conexão do Customer Journey Analytics"
>abstract="No momento, esta conexão com o Journey Optimizer está sendo usada no Customer Journey Analytics. A conexão permite:<ul><li>Realizar uma análise detalhada dos dados do Journey Optimizer no Customer Journey Analytics.</li><li>Editar a conexão do Journey Optimizer e as visualizações de dados associadas.</li><li>Analisar eventos de jornadas, caminhos de conversa e desempenho da campanha.</li></ul>**Se você remover a conexão, não será mais possível realizar análises detalhadas no Customer Journey Analytics. A conexão e quaisquer visualizações de dados associadas são redefinidas para o estado padrão e não podem mais ser editadas.**<br/><br/>**O faturamento desta conexão no Customer Journey Analytics inclui o mês inteiro no qual a conexão foi removida.**<br/><br/> A conexão continua habilitada no Journey Optimizer. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/integrations/ajo){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge"
>title="Usar esta conexão no Customer Journey Analytics"
>abstract="Esta opção permite utilizar os recursos avançados de geração de relatórios do Customer Journey Analytics com a sua conexão com o Brand Concierge. Esses recursos permitem:<ul><li>Realizar uma análise detalhada dos dados do Brand Concierge no Customer Journey Analytics.</li><li>Editar a conexão com o Brand Concierge e as visualizações de dados associadas.</li><li>Analisar o engajamento nas conversas, o sentimento e as métricas de conversão.</li></ul>**Quando esta opção está habilitada, cada linha de dados da conexão conta para as linhas de dados da licença de cada mês para o Customer Journey. E aparece na interface de uso de conexões.**<br><br/> Explore esta opção somente se estiver à vontade com o uso adicional de linhas de dados no Customer Journey Analytics. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_brand_concierge"
>title="Remover esta conexão do Customer Journey Analytics"
>abstract="No momento, esta conexão com o Brand Concierge está sendo usada no Customer Journey Analytics. A conexão permite:<ul><li>Realizar uma análise detalhada dos dados do Brand Concierge no Customer Journey Analytics.</li><li>Editar a conexão com o Brand Concierge e as visualizações de dados associadas.</li><li>Analisar o engajamento nas conversas, o sentimento e as métricas de conversão.</li></ul>**Se você remover a conexão, não será mais possível realizar análises detalhadas no Customer Journey Analytics. A conexão e quaisquer visualizações de dados associadas são redefinidas para o estado padrão e não podem mais ser editadas.**<br/><br/>**O faturamento desta conexão no Customer Journey Analytics inclui o mês inteiro no qual a conexão foi removida.**<br/><br/> A conexão continua habilitada no Brand Concierge. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage"
>title="Usar esta conexão no Customer Journey Analytics"
>abstract="Esta opção permite utilizar os recursos de geração de relatórios avançados do Customer Journey Analytics com a sua conexão de uso do produto. Esses recursos permitem:<ul><li>Realizar uma análise detalhada dos dados de uso do produto no Customer Journey Analytics.</li><li>Editar a conexão de uso do produto e as visualizações de dados associadas.</li></ul>**Quando esta opção está habilitada, cada linha de dados da conexão conta para as linhas de dados da licença de cada mês para o Customer Journey. E aparece na interface de uso de conexões.**<br><br/> Explore esta opção somente se estiver à vontade com o uso adicional de linhas de dados no Customer Journey Analytics. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_disableuseincja_exl_product_usage"
>title="Remover esta conexão do Customer Journey Analytics"
>abstract="No momento, esta conexão de uso do produto está sendo usada no Customer Journey Analytics. A conexão permite:<ul><li>Realizar uma análise detalhada dos dados de uso do produto no Customer Journey Analytics.</li><li>Editar a conexão de uso do produto e as visualizações de dados associadas.</li></ul>**Se você remover a conexão, não será mais possível realizar análises detalhadas no Customer Journey Analytics. A conexão e quaisquer visualizações de dados associadas são redefinidas para o estado padrão e não podem mais ser editadas.**<br/><br/>**O faturamento desta conexão no Customer Journey Analytics inclui o mês inteiro no qual a conexão foi removida.**<br/><br/> A conexão continua habilitada para uso do produto. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/tools/product-usage/usage-overview){target="_blank"}."

>[!CONTEXTUALHELP]
>id="connections_useincja_legal_section_section"
>title="Implicações judiciais"
>abstract="O uso do Customer Journey Analytics pode resultar em encargos adicionais com base nos volumes de dados de integração. Consulte [detalhes do faturamento e uso do Customer Journey Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)"


>[!CONTEXTUALHELP]
>id="connections_useincja_exl_ajo_learn_more"
>title="Saiba mais"
>abstract="[Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/manage-connections#connections-usage)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_brand_concierge_learn_more"
>title="Saiba mais"
>abstract="[Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-workspace/templates/use-templates#brand-concierge-templates)."

>[!CONTEXTUALHELP]
>id="connections_useincja_exl_product_usage_learn_more"
>title="Saiba mais"
>abstract="[Saiba mais](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/tools/product-usage/usage-overview)."

<!-- End of contextual help entries for CJA connection dialogs -->


A experiência de criação e edição de conexão reúne todos os conjuntos de dados e configurações de conexão no centro da tela com um fluxo de trabalho auxiliar. O fluxo de trabalho fornece seleção, configuração e experiência de revisão detalhadas do conjunto de dados. O fluxo de trabalho permite especificar informações críticas como [tipo de conjunto de dados](#dataset-types), tamanho, esquema, ID, status e identidades para reduzir erros de configuração. Esta é uma visão geral dos recursos:

* Você pode habilitar uma janela de retenção de dados sem interrupção ao criar a conexão.
* Você pode adicionar e remover conjuntos de dados de uma conexão. (A remoção de um conjunto de dados o remove da conexão e afeta qualquer visualização de dados associada e projetos subjacentes do Analysis Workspace.)
* Você pode habilitar e solicitar dados de preenchimento retroativo por conjunto de dados.
* Para solicitar outro preenchimento retroativo, é possível editar conjuntos de dados.
* É possível importar dados existentes por conjunto de dados.


>[!BEGINSHADEBOX]

Consulte ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Conectar-se a fontes de dados](https://experienceleague.adobe.com/pt-br/docs/customer-journey-analytics-learn/tutorials/connections/connecting-customer-journey-analytics-to-data-sources-in-platform){target="_blank"} para ver um vídeo de demonstração.

>[!ENDSHADEBOX]


## Pré-requisitos

O número máximo de conjuntos de dados que você pode adicionar a uma conexão é limitado a 100. A combinação depende de qual pacote do Customer Journey Analytics sua empresa comprou.

Entre em contato com sua administração se não tiver certeza de qual pacote do Customer Journey Analytics você possui.

| **Selecionar** pacote | Pacote **Foundation** |
| --- | --- |
| Qualquer combinação de conjuntos de dados de events, perfil, pesquisa ou resumo cuja soma seja de até 100 | Um conjunto de dados de evento por conexão |
|  | Até 99 conjuntos de dados de perfil, pesquisa ou resumo por conexão |

{style="table-layout:auto"}

## Criar uma conexão {#create-connection}

Para criar uma conexão:

1. No Customer Journey Analytics, selecione **[!UICONTROL Conexões]**, ou utilize a seção **[!UICONTROL Gerenciamento de dados]** no menu superior.
1. Selecione **[!UICONTROL Criar nova conexão]**.

Agora, você pode [editar os detalhes da sua conexão](#edit-a-connection).

## Editar uma conexão {#edit-connection}

A edição da conexão depende do pacote do Customer Journey Analytics para o qual você possui uma licença:

* [Customer Journey Analytics](#customer-journey-analytics)
* [Customer Journey Analytics B2B Edition](#customer-journey-analytics-b2b-edition)

### Customer Journey Analytics

Na tela **[!UICONTROL Conexões]** > **[!UICONTROL *Nome da conexão *]**:

![Configurações de conexão sem título](assets/create-conn1.png)

1. Defina as configurações de conexão.

   | Configuração | Descrição |
   | --- | --- |
   | **[!UICONTROL Nome da conexão]** | Digite um nome exclusivo para a conexão. |
   | **[!UICONTROL Descrição da conexão]** | Descreva a finalidade desta conexão. |
   | **[!UICONTROL Tags]** | Especifique tags para adicionar tags à sua conexão a fim de usá-las para pesquisar a conexão posteriormente. |
   | **[!UICONTROL Habilitar janela de dados contínuos]** | Essa caixa de seleção, se marcada, permite definir a retenção de dados do Costumer Journey Analytics como uma janela contínua em meses (1 mês, 3 meses, 6 meses etc.), no nível da conexão.<p>A retenção de dados tem por base os carimbos de data e hora do conjunto de dados do evento e se aplica somente aos conjuntos de dados do evento. Não existe configuração de janela de dados contínuos para conjuntos de dados de perfil ou pesquisa, pois não há carimbos de data/hora aplicáveis. No entanto, se sua conexão incluir qualquer perfil ou conjuntos de dados de pesquisa (além de um ou mais conjuntos de dados de evento), esses dados serão retidos pelo mesmo período.<p> O principal benefício é armazenar ou relatar apenas dados que sejam aplicáveis e úteis, além de excluir dados mais antigos que não sejam mais úteis. Isso ajuda você a ficar dentro dos limites do contrato e reduz o risco de custo excedente.<p><ul><li>Se deixar o padrão (desmarcado), a configuração de retenção de dados da Adobe Experience Platform terá precedência sobre o período de retenção. Se você tiver dados correspondentes a 25 meses na Experience Platform, o Customer Journey Analytics obterá 25 meses de dados por meio de preenchimento retroativo. Se você tiver excluído 10 desses meses na Experience Platform, o Customer Journey Analytics manterá os 15 meses restantes.</li><li>Se você habilitar uma janela de dados contínua, especifique em **[!UICONTROL Selecione o número de meses]** o número de meses para os quais deseja habilitar a janela de dados contínua. |
   | **[!UICONTROL Sandbox]** | Escolha uma sandbox na Experience Platform que contenha os conjuntos de dados para os quais você deseja criar uma conexão.<p>A Adobe Experience Platform fornece [sandboxes](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sandbox/home) que particionam uma única instância da Platform em ambientes virtuais separados para ajudar a desenvolver e evoluir aplicativos de experiência digital. Você pode considerar as sandboxes como “silos de dados” que contêm conjuntos de dados. As sandboxes são usadas para controlar o acesso aos conjuntos de dados.<p>Depois que você selecionar a sandbox, o painel esquerdo mostrará todos os conjuntos de dados que você pode obter dela. |
   | **[!UICONTROL Adicionar conjuntos de dados]** | Selecione ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Adicionar conjuntos de dados]** para adicionar conjuntos de dados. Se a conexão ainda não tiver nenhum conjunto de dados, você também poderá selecionar **[!UICONTROL Adicionar conjuntos de dados]** na tabela de conjuntos de dados. |


   Para os conjuntos de dados que você configurou, a tabela de conjuntos de dados mostra as seguintes colunas:

   | Coluna | Descrição |
   |---|---|
   | **[!UICONTROL Nome do conjunto de dados]** | Selecione um ou mais conjuntos de dados que você deseja inserir no Customer Journey Analytics e clique em **[!UICONTROL Adicionar]**.<p>(Se você tiver vários conjuntos de dados, poderá pesquisar os corretos por meio da barra de consulta “Pesquisar conjuntos de dados” acima da lista de conjuntos de dados.) |
   | ![Mais](/help/assets/icons/More.svg) | Selecione ![Mais](/help/assets/icons/More.svg) para abrir um menu de contexto referente ao conjunto de dados selecionado. Com base no (tipo de) conjunto de dados, você pode selecionar:<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Excluir conjunto de dados]** para [excluir um conjunto de dados](#delete-a-dataset).</li><li>![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conjunto de dados]** para [editar um conjunto de dados](#edit-a-dataset).</li><li>![Histórico](/help/assets/icons/History.svg) **[!UICONTROL Preenchimentos retroativos anteriores]** para exibir [preenchimentos retroativos anteriores do conjunto de dados](#past-backfills). |
   | **[!UICONTROL Última atualização]** | Somente para conjuntos de dados de eventos, essa configuração é definida automaticamente para o campo de carimbo de data e hora padrão em esquemas baseados em eventos na Experience Platform. “N/A” significa que esse conjunto de dados não contém dados. |
   | **[!UICONTROL Número de registros]** | O total de registros no mês anterior do conjunto de dados na Experience Platform. |
   | **[!UICONTROL Esquema]** | O [esquema](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/schema/composition) que foi usado como base para criar o conjunto de dados na Adobe Experience Platform. |
   | **[!UICONTROL Tipo de conjunto de dados]** | Para cada conjunto de dados adicionado a esta conexão, o Customer Journey Analytics definirá automaticamente o [tipo de conjunto de dados](#dataset-types) de acordo com os dados recebidos. Há 3 tipos diferentes de conjunto de dados: dados de Evento, dados de Perfil e dados de Pesquisa. Consulte a tabela abaixo para obter uma explicação dos tipos de conjunto de dados. |
   | **[!UICONTROL Compilado]** | Se um conjunto de dados estiver [habilitado para compilação na Interface do Usuário de Conexão](/help/stitching/use-stitching-ui.md), o valor será **[!UICONTROL true]**. Caso contrário, o valor será **[!UICONTROL false]**. Os conjuntos de dados compilados que são o resultado da [solicitação para compilar o procedimento](/help/stitching//use-stitching.md) não são identificados como compilados nesta tabela e, por padrão, têm um valor de **[!UICONTROL false]**. |
   | **[!UICONTROL Granularidade]** | A granularidade dos dados no conjunto de dados, aplicável somente para conjuntos de dados de resumo. |
   | **[!UICONTROL Tipo de fonte de dados]** | O tipo de fonte de dados do conjunto de dados. Não aplicável para conjuntos de dados de resumo. |
   | **[!UICONTROL ID de pessoa]** | A ID de pessoa usada para oferecer suporte a relatórios baseados em pessoas para o conjunto de dados. |
   | **[!UICONTROL Chave]** | A chave usada para um conjunto de dados de pesquisa. |
   | **[!UICONTROL Chave correspondente]** | A chave correspondente usada para um conjunto de dados de pesquisa. |
   | **[!UICONTROL Importar novos dados]** | O status de importação de novos dados para o conjunto de dados: <p>![Status verde](assets/status-green.svg)   **[!UICONTROL _x _Ativado]**&#x200B;se o conjunto de dados estiver configurado para importar novos dados e<p>![Status cinza](assets/status-gray.svg)   **[!UICONTROL _x Desativado_]** se o conjunto de dados estiver configurado para não importar novos dados. |
   | **[!UICONTROL Dados de preenchimento retroativo]** | O status dos dados de preenchimento retroativo do conjunto de dados.<p>![Status vermelho](assets/status-red.svg)   **[!UICONTROL _x _preenchimentos retroativos com falha]**&#x200B;para o número de preenchimentos retroativos com falha,<p>![Status vermelho](assets/status-orange.svg)   **[!UICONTROL _x _processamento de preenchimentos retroativos]**&#x200B;para o número de preenchimentos retroativos em processamento,<p>![Status verde](assets/status-green.svg)   **[!UICONTROL _x _preenchimentos retroativos concluídos]**&#x200B;para o número de preenchimentos retroativos concluídos e<p>![Status cinza](assets/status-gray.svg)   **[!UICONTROL _Desativado_]** caso nenhum preenchimento retroativo esteja configurado. |

   Você pode pesquisar um conjunto de dados específico usando o campo ![Pesquisa](/help/assets/icons/Search.svg).

### Customer Journey Analytics B2B Edition

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

Na tela **[!UICONTROL Conexões]** > **[!UICONTROL *Nome da conexão *]**:

![Configurações de conexão sem título](assets/create-conn1-b2b.png)

1. Defina as configurações de conexão.

   | Configuração | Descrição |
   | --- | --- |
   | **[!UICONTROL Nome da conexão]** | Digite um nome exclusivo para a conexão. |
   | **[!UICONTROL Descrição da conexão]** | Descreva a finalidade desta conexão. |
   | **[!UICONTROL Tags]** | Especifique tags para adicionar tags à sua conexão a fim de usá-las para pesquisar a conexão posteriormente. |
   | **[!UICONTROL ID primária]** | Selecione a ID primária apropriada para sua conexão: <ul><li>![Usuário](/help/assets/icons/User.svg) **[!UICONTROL Pessoa]** para uma conexão baseada em pessoas que você normalmente usa em um caso de B2C.</li><li> ![Compilação](/help/assets/icons/Building.svg) **[!UICONTROL Conta]** para uma conexão baseada em contas que você normalmente usa em um caso de B2B.</li></ul>Assim que você adicionar um ou mais conjuntos de dados à conexão, não será mais possível alterar a ID primária. <br/>A seleção da ID primária define se a conexão é baseada em pessoas ou em contas. A base da conexão determina as [configurações](#dataset-settings) disponíveis para determinados tipos de conjunto de dados. |
   | **[!UICONTROL Containers opcionais]** | Se você tiver selecionado ![Compilação](/help/assets/icons/Building.svg) **[!UICONTROL Conta]** como a **[!UICONTROL ID primária]**, selecione containers adicionais.<ul><li>**[!UICONTROL Conta global]**: habilita a configuração de contas globais em uma conexão.</li><li>**[!UICONTROL Oportunidade]**: habilita a configuração de oportunidades em uma conexão.</li><li>**[!UICONTROL Grupo de compras]**: habilita a configuração de grupos de compras em uma conexão.</li><ul> |
   | **[!UICONTROL Sandbox]** | Escolha uma sandbox na Experience Platform que contenha os conjuntos de dados para os quais você deseja criar uma conexão.<p>A Adobe Experience Platform fornece [sandboxes](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sandbox/home) que particionam uma única instância da Platform em ambientes virtuais separados para ajudar a desenvolver e evoluir aplicativos de experiência digital. Você pode considerar as sandboxes como “silos de dados” que contêm conjuntos de dados. As sandboxes são usadas para controlar o acesso aos conjuntos de dados.<p>Depois que você selecionar a sandbox, o painel esquerdo mostrará todos os conjuntos de dados que você pode obter dela. |
   | **[!UICONTROL Habilitar janela de dados contínuos]** | Essa caixa de seleção, se marcada, permite definir a retenção de dados do Costumer Journey Analytics como uma janela contínua em meses (1 mês, 3 meses, 6 meses etc.), no nível da conexão.<p>A retenção de dados tem por base os carimbos de data e hora do conjunto de dados do evento e se aplica somente aos conjuntos de dados do evento. Não existe configuração de janela de dados contínuos para conjuntos de dados de perfil ou pesquisa, pois não há carimbos de data/hora aplicáveis. No entanto, se sua conexão incluir qualquer perfil ou conjuntos de dados de pesquisa (além de um ou mais conjuntos de dados de evento), esses dados serão retidos pelo mesmo período.<p> O principal benefício é armazenar ou relatar apenas dados que sejam aplicáveis e úteis, além de excluir dados mais antigos que não sejam mais úteis. Isso ajuda você a ficar dentro dos limites do contrato e reduz o risco de custo excedente.<p><ul><li>Se deixar o padrão (desmarcado), a configuração de retenção de dados da Adobe Experience Platform terá precedência sobre o período de retenção. Se você tiver dados correspondentes a 25 meses na Experience Platform, o Customer Journey Analytics obterá 25 meses de dados por meio de preenchimento retroativo. Se você excluiu 10 desses meses na Platform, o Customer Journey Analytics manterá os 15 meses restantes.</li><li>Se você habilitar uma janela de dados contínua, especifique em **[!UICONTROL Selecione o número de meses]** o número de meses para os quais deseja habilitar a janela de dados contínua. |
   | **[!UICONTROL Adicionar conjuntos de dados]** | Selecione ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Adicionar conjuntos de dados]** para [adicionar conjuntos de dados](#add-datasets). Se a conexão ainda não tiver nenhum conjunto de dados, você também poderá selecionar **[!UICONTROL Adicionar conjuntos de dados]** na tabela de conjuntos de dados. |


   Para os conjuntos de dados que você configurou, a tabela de conjuntos de dados mostra as seguintes colunas:

   | Coluna | Descrição |
   |---|---|
   | **[!UICONTROL Nome do conjunto de dados]** | Selecione um ou mais conjuntos de dados que você deseja inserir no Customer Journey Analytics e clique em **[!UICONTROL Adicionar]**.<p>(Se você tiver vários conjuntos de dados, poderá pesquisar os corretos por meio da barra de consulta “Pesquisar conjuntos de dados” acima da lista de conjuntos de dados.) |
   | ![Mais](/help/assets/icons/More.svg) | Selecione ![Mais](/help/assets/icons/More.svg) para abrir um menu de contexto referente ao conjunto de dados selecionado. Com base no (tipo de) conjunto de dados, você pode selecionar:<ul><li>![CrossSize75](/help/assets/icons/CrossSize400.svg)  **[!UICONTROL Excluir conjunto de dados]** para [excluir um conjunto de dados](#delete-a-dataset).</li><li>![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conjunto de dados]** para [editar um conjunto de dados](#edit-a-dataset).</li><li>![Histórico](/help/assets/icons/History.svg) **[!UICONTROL Preenchimentos retroativos anteriores]** para exibir [preenchimentos retroativos anteriores do conjunto de dados](#past-backfills). |
   | **[!UICONTROL Última atualização]** | Somente para conjuntos de dados de eventos, essa configuração é definida automaticamente para o campo de carimbo de data e hora padrão em esquemas baseados em eventos na Experience Platform. “N/A” significa que esse conjunto de dados não contém dados. |
   | **[!UICONTROL Número de registros]** | O total de registros no mês anterior do conjunto de dados na Experience Platform. |
   | **[!UICONTROL Esquema]** | O [esquema](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/schema/composition) que foi usado como base para criar o conjunto de dados na Adobe Experience Platform. |
   | **[!UICONTROL Tipo de conjunto de dados]** | Para cada conjunto de dados adicionado a esta conexão, o Customer Journey Analytics definirá automaticamente o [tipo de conjunto de dados](#dataset-types) de acordo com os dados recebidos. |
   | **[!UICONTROL Granularidade]** | A granularidade dos dados no conjunto de dados, aplicável somente para conjuntos de dados de resumo. |
   | **[!UICONTROL Tipo de fonte de dados]** | O tipo de fonte de dados do conjunto de dados. Não aplicável para conjuntos de dados de resumo. |
   | **[!UICONTROL ID de conta]** | (exibida somente para conexões baseadas em contas) A ID de conta usada para permitir a geração de relatórios baseados em contas referentes ao conjunto de dados. |
   | **[!UICONTROL ID de conta global]** | (exibida somente para conexões baseadas em contas) A ID de conta global usada para permitir a geração de relatórios baseados em contas referentes ao conjunto de dados. |
   | **[!UICONTROL ID do grupo de compra]** | (exibida somente para conexões baseadas em contas) A ID do grupo de compra usada para pesquisar dados do grupo de compra. |
   | **[!UICONTROL ID da oportunidade]** | (exibido somente para conexões baseadas em contas) A ID da oportunidade usada para pesquisar dados da oportunidade. |
   | **[!UICONTROL ID de pessoa]** | A ID de pessoa usada para oferecer suporte a relatórios baseados em pessoas para o conjunto de dados. |
   | **[!UICONTROL Chave]** | A chave usada para um conjunto de dados de pesquisa. |
   | **[!UICONTROL Chave correspondente]** | A chave correspondente usada para um conjunto de dados de pesquisa. |
   | **[!UICONTROL Importar novos dados]** | O status de importação de novos dados para o conjunto de dados: <p>![Status verde](assets/status-green.svg)   **[!UICONTROL _x _Ativado]**&#x200B;se o conjunto de dados estiver configurado para importar novos dados e<p>![Status cinza](assets/status-gray.svg)   **[!UICONTROL _x Desativado_]** se o conjunto de dados estiver configurado para não importar novos dados. |
   | **[!UICONTROL Dados de preenchimento retroativo]** | O status dos dados de preenchimento retroativo do conjunto de dados.<p>![Status vermelho](assets/status-red.svg)   **[!UICONTROL _x _preenchimentos retroativos com falha]**&#x200B;para o número de preenchimentos retroativos com falha,<p>![Status vermelho](assets/status-orange.svg)   **[!UICONTROL _x _processamento de preenchimentos retroativos]**&#x200B;para o número de preenchimentos retroativos em processamento,<p>![Status verde](assets/status-green.svg)   **[!UICONTROL _x _preenchimentos retroativos concluídos]**&#x200B;para o número de preenchimentos retroativos concluídos e<p>![Status cinza](assets/status-gray.svg)   **[!UICONTROL _Desativado_]** caso nenhum preenchimento retroativo esteja configurado. |

   Você pode pesquisar um conjunto de dados específico usando o campo ![Pesquisa](/help/assets/icons/Search.svg).

## Conjuntos de dados {#datasets}

Você [adiciona um ou mais conjuntos de dados](#add-datasets) ou [edita conjuntos de dados existentes](#edit-a-dataset) como parte do fluxo de trabalho de conexão.

>[!NOTE]
>
>Valores anteriores a 1900 para os campos Data e Data e hora são substituídos por `null` antes da assimilação.<br/>As linhas em um evento ou conjunto de dados de resumo com carimbo de data/hora anterior a 1900 são descartadas.


{{relational-model-based}}


>[!CONTEXTUALHELP]
>id="cja_connection_primaryid"
>title="ID primária"
>abstract="Selecione a ID principal adequada para a sua conexão: pessoa para um cenário B2C. Conta para um cenário B2B."

>[!CONTEXTUALHELP]
>id="cja_connection_optionalcontainers"
>title="Contêineres opcionais"
>abstract="Selecione contêineres adicionais.<br/><br/>**[!UICONTROL Conta global &#x200B;]**: habilita a configuração de contas globais em uma conexão.<br/>**[!UICONTROL Oportunidade]**: habilita a configuração de oportunidades em uma conexão.<br/>**[!UICONTROL Grupo de compras &#x200B;]**: habilita a configuração de grupos de compras em uma conexão."

>[!CONTEXTUALHELP]
>id="cja_connection_accountid"
>title="ID de conta"
>abstract="Selecione uma ID de conta entre os campos disponíveis que não sejam de identidade ou de identidade de pessoa, definidos no esquema do conjunto de dados na Experience Platform. Os valores contidos são usados como identificadores exclusivos de conta no nível da linha sempre que as informações da ID de conta relacionada não estiverem disponíveis no conjunto de dados de Pessoa para Conta."

>[!CONTEXTUALHELP]
>id="cja_connection_accountfield"
>title="Campo conta"
>abstract="Selecione um campo que representa a ID da conta (o identificador exclusivo de uma conta)."

>[!CONTEXTUALHELP]
>id="cja_connection_globalaccountid"
>title="ID de conta global"
>abstract="Selecione uma ID de conta global (o identificador exclusivo de uma conta global) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_opportunityid"
>title="ID de oportunidade"
>abstract="Selecione uma ID de oportunidade (o identificador exclusivo de uma oportunidade) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_buyinggroupid"
>title="ID de grupo de compras"
>abstract="Selecione uma ID de grupo de compra (o identificador exclusivo de um grupo de compra) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_personid"
>title="ID da pessoa"
>abstract="Selecione uma ID de pessoa (o identificador exclusivo de uma pessoa) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="cja_connection_matchingkey"
>title="Chave correspondente"
>abstract="Selecione o campo para associar a um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento."

>[!CONTEXTUALHELP]
>id="cja_connection_importnewdata"
>title="Importar novos dados"
>abstract="Quaisquer novos lotes adicionados ao conjunto de dados da Experience Platform serão automaticamente inseridos nesta conexão e disponibilizados para análise."

>[!CONTEXTUALHELP]
>id="cja_connection_datasetbackfill"
>title="Preenchimento retroativo do conjunto de dados"
>abstract="Esta opção preencherá retroativamente os dados existentes (históricos) da Experience Platform para este conjunto de dados na conexão."

>[!CONTEXTUALHELP]
>id="cja_connection_transformdataset"
>title="Transformar conjunto de dados"
>abstract="Esta opção transformará o conjunto de dados para que ele possa ser usado em pesquisas baseadas em pessoas nos cenários de B2B. Uma vez ativada, a transformação do conjunto de dados é irreversível."

>[!CONTEXTUALHELP]
>id="cja_connection_connectionmap"
>title="Mapa de conexão"
>abstract="O Mapa de conexão visualiza as relações entre evento, pessoa, conta e conjuntos de dados de pesquisa relevantes (como oportunidades, membros da campanha e muito mais)."

>[!CONTEXTUALHELP]
>id="connection_primaryid"
>title="ID primária"
>abstract="Selecione a ID principal adequada para a sua conexão: pessoa para um cenário B2C. Conta para um cenário B2B."

>[!CONTEXTUALHELP]
>id="connection_optionalcontainers"
>title="Contêineres opcionais"
>abstract="Selecione contêineres adicionais.<br/><br/>**[!UICONTROL Conta global &#x200B;]**: habilita a configuração de contas globais em uma conexão.<br/>**[!UICONTROL Oportunidade]**: habilita a configuração de oportunidades em uma conexão.<br/>**[!UICONTROL Grupo de compras &#x200B;]**: habilita a configuração de grupos de compras em uma conexão."

>[!CONTEXTUALHELP]
>id="connection_personid"
>title="ID da pessoa"
>abstract="Selecione uma ID de pessoa entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_accountid"
>title="ID da Conta"
>abstract="Selecione uma ID de conta (o identificador exclusivo de uma conta) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_personid"
>title="ID de pessoa persistente"
>abstract="Selecione um campo do tipo identidade ou identityMap que esteja disponível em todos os eventos, como o campo que contém ECIDs. Esses identificadores serão elevados às IDs de pessoa do namespace de identificador de pessoa configurado anteriormente."

>[!CONTEXTUALHELP]
>id="connection_b2bstitching_accountid"
>title="ID de conta"
>abstract="Opcionalmente, selecione uma ID de conta entre os campos disponíveis que não sejam de identidade ou de identidade de pessoas definidos no esquema XDM. Os valores contidos serão usados como identificador exclusivo de conta no nível da linha sempre que as informações da ID de conta relacionada não estiverem disponíveis no conjunto de dados de pessoa para conta."

>[!CONTEXTUALHELP]
>id="connection_accountfield"
>title="Campo conta"
>abstract="Selecione um campo que representa a ID da conta (o identificador exclusivo de uma conta)."

>[!CONTEXTUALHELP]
>id="connection_globalaccountid"
>title="ID de conta global"
>abstract="Selecione uma ID de conta global (o identificador exclusivo de uma conta global) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_opportunityid"
>title="ID de oportunidade"
>abstract="Selecione uma ID de oportunidade (o identificador exclusivo de uma oportunidade) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_buyinggroupid"
>title="ID de grupo de compras"
>abstract="Selecione uma ID de grupo de compra (o identificador exclusivo de um grupo de compra) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform."

>[!CONTEXTUALHELP]
>id="connection_matchingkey"
>title="Chave correspondente"
>abstract="Selecione o campo para associar a um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento."

>[!CONTEXTUALHELP]
>id="connection_matchingkeytype"
>title="Tipo de chave correspondente"
>abstract="Selecione como associar: com base em uma correspondência por campo ou por container.<br/><br/>**[!UICONTROL Correspondência por campo &#x200B;]**: selecione um campo para associar com um dos conjuntos de dados de eventos. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento.<br/>**[!UICONTROL Corresponder por container]**: selecione um container a ser associado a um dos conjuntos de dados de evento."

>[!CONTEXTUALHELP]
>id="connection_importnewdata"
>title="Importar novos dados"
>abstract="Quaisquer novos lotes adicionados ao conjunto de dados da Experience Platform serão automaticamente inseridos nesta conexão e disponibilizados para análise."

>[!CONTEXTUALHELP]
>id="connection_datasetbackfill"
>title="Preenchimento retroativo do conjunto de dados"
>abstract="Esta opção preencherá retroativamente os dados existentes (históricos) da Experience Platform para este conjunto de dados na conexão."

>[!CONTEXTUALHELP]
>id="connection_transformdataset"
>title="Transformar conjunto de dados"
>abstract="Esta opção transformará o conjunto de dados para que ele possa ser usado em pesquisas baseadas em pessoas nos cenários de B2B. Uma vez ativada, a transformação do conjunto de dados é irreversível."

>[!CONTEXTUALHELP]
>id="connection_connectionmap"
>title="Mapa de conexão"
>abstract="O Mapa de conexão visualiza as relações entre evento, pessoa, conta e conjuntos de dados de pesquisa relevantes (como oportunidades, membros da campanha e muito mais)."

>[!CONTEXTUALHELP]
>id="connection_stitching_enable"
>title="Habilitar compilação de identidades"
>abstract="Habilite a compilação de identidades para encaminhar este conjunto de dados de eventos para análise entre canais."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"

>[!CONTEXTUALHELP]
>id="connection_stitching_dialog"
>title="Unificação de identidades"
>abstract="A unificação de identidades deriva informações de identidade do usuário a partir de um conjunto de dados ou do gráfico de identidades. Este processo pode incluir a mesclagem de dados de usuários de sessões autenticadas e não autenticadas.<br/><br/>Você é responsável por cumprir as leis e regulamentos cabíveis. Essa conformidade inclui a obtenção das permissões de usuário final necessárias antes de ativar a unificação de identidades em um conjunto de dados."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"

>[!CONTEXTUALHELP]
>id="connection_persistentid"
>title="ID persistente"
>abstract="Selecione uma ID persistente entre as identidades disponíveis. Uma ID persistente é um identificador que está disponível em todos os eventos do conjunto de dados de eventos."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"

>[!CONTEXTUALHELP]
>id="connection_lookbackwindow"
>title="Janela de repetição"
>abstract="Selecione o período apropriado para a janela de repetição a ser usada na unificação."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"

>[!CONTEXTUALHELP]
>id="connection_namespace_map"
>title="Mapa de identidade do namespace"
>abstract="Selecione o namespace a ser usado para escolher o identificador no mapa de identidade."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"

>[!CONTEXTUALHELP]
>id="connection_namespace_graph"
>title="Gráfico de identidade do namespace"
>abstract="Selecione o namespace para escolher o identificador no gráfico de identidade."
>additional-url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/stitching/overview" text="Visão geral da compilação"


### Tipos de conjunto de dados {#dataset-types}

Para cada conjunto de dados adicionado a essa conexão, o [!UICONTROL Customer Journey Analytics] define automaticamente o tipo de conjunto de dados, de acordo com os dados recebidos.

>[!IMPORTANT]
>
>Adicione pelo menos um conjunto de dados de evento ou resumo (padrão ou do tipo ad hoc ou relacional) à sua conexão.

Há diferentes tipos de conjunto de dados: dados de [!UICONTROL Evento], dados de [!UICONTROL Perfil], dados de [!UICONTROL Pesquisa] e dados de [!UICONTROL Resumo], cada um com base em seu esquema baseado em XDM correspondente.

| Tipo de conjunto de dados | Descrição | Carimbo de data e hora | Esquema | ID de pessoa <br/> ID da conta [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} |
|---|---|---|---|---|
| **[!UICONTROL Evento]** | Dados que representam eventos no tempo. Por exemplo, visitas à web, interações, transações, dados de POS, dados de pesquisa, dados de impressão publicitária e assim por diante. Esses dados podem ser dados típicos de fluxo de cliques, com uma ID de cliente ou uma ID de cookie e um registro de data e hora. Com os dados do evento, você tem flexibilidade para saber qual ID é usada como a ID de pessoa. | Definido como o campo de carimbo de data e hora padrão em esquemas baseados em eventos na [!UICONTROL Experience Platform]. | Qualquer esquema integrado ou personalizado baseado em uma classe XDM com o comportamento *Série temporal*. Os exemplos incluem *Evento de experiência XDM* e *Evento de decisão XDM*. | Você pode escolher a ID de pessoa ou a ID de conta da [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} que deseja incluir. Cada esquema de conjunto de dados definido na Experience Platform pode ter seu próprio conjunto de uma ou mais identidades definidas e associadas a um namespace de identidade. Qualquer uma dessas identidades pode ser usada como ID de pessoa ou ID de conta da [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. Os exemplos incluem ID de cookie, ID compilada, ID de usuário, código de rastreamento, ID de conta da [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} etc. |
| **[!UICONTROL Pesquisa]** | Você pode adicionar conjuntos de dados como pesquisas de campos em todos os tipos de conjuntos de dados: conjuntos de dados de perfil, pesquisa e evento (este último sempre foi compatível). Esse recurso adicional expande a capacidade de o Customer Journey Analytics aceitar modelos de dados complexos, incluindo B2B. Esses dados são usados para procurar valores ou chaves encontrados nos dados de evento, perfil ou pesquisa. Você pode adicionar até três níveis de pesquisa. Por exemplo, você pode fazer o upload de dados de pesquisa que mapeiam IDs numéricas nos dados do evento para nomes de produtos. Consulte o [Exemplo de B2B](/help/use-cases/b2b/example.md). <br/><br/>**Nota**: <ul><li>[Campos Derivados](/help/data-views/derived-fields/derived-fields.md) não podem ser usados como chaves correspondentes para pesquisas em Conexões.</li><li>Pesquisas grandes não são suportadas para [Chaves gerenciadas pelo cliente](/help/privacy/cmk.md) e [Conjuntos de dados ad hoc](#ad-hoc-dataset).</li></ul> | N/A | Qualquer esquema integrado ou personalizado baseado em uma classe XDM com o comportamento *Registro*, exceto a classe *Perfil individual XDM*. | N/A |
| **[!UICONTROL Perfil]** | Dados que são aplicados à sua conta, pessoas, usuários ou clientes nos dados do [!UICONTROL evento]. Por exemplo, permite carregar dados do CRM sobre seus clientes. | N/A | Qualquer esquema integrado ou personalizado baseado na classe *Perfil individual XDM*. | É possível escolher qual ID de pessoa ou de conta da [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} você deseja incluir. Cada conjunto de dados (exceto conjuntos de dados de resumo) definido em [!DNL Experience Platform] tem seu próprio conjunto de uma ou mais IDs de pessoa ou de conta [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} definido. Por exemplo, ID de cookie, ID compilada, ID de usuário, código de rastreamento, ID de conta etc.<br>![ID de pessoa &#x200B;](assets/person-id.png)**Observação**: se você criar uma conexão que inclui conjuntos de dados com IDs diferentes, o relatório refletirá isso. Para mesclar conjuntos de dados, é necessário usar a mesma ID de pessoa ou ID de conta [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}. |
| **Resumo** | Dados de série temporal que não estão associados a uma ID de pessoa individual. Os dados de resumo representam dados agregados em um nível diferente de agregação, por exemplo, campanhas. Você pode usar esses dados no Customer Journey Analytics para oferecer suporte a vários casos de uso. Veja [Dados resumidos](/help/data-views/summary-data.md) para obter mais informações. | Automaticamente definido como o campo de carimbo de data e hora padrão de esquemas de métricas de resumo baseados em eventos na Experience Platform. Somente a granularidade por hora ou por dia é aceita. | Qualquer esquema integrado ou personalizado baseado na classe *Métrica de resumo do XDM*. | N/A |

Alternativamente, os tipos de conjunto de dados listados acima podem ser baseados em um esquema ad hoc ou relacional, em vez de em um esquema genérico baseado em XDM.

| Tipo de conjunto de dados | Descrição | Carimbo de data e hora | Esquema | ID da pessoa |
|---|---|---|---|---|
| **[!UICONTROL Ad hoc]** | Dados ad hoc baseados em um [esquema ad hoc](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/api/ad-hoc) com campos com namespace para uso apenas por um mesmo conjunto de dados. | Depende do tipo de conjunto de dados selecionado para o conjunto de dados ad hoc. | Qualquer esquema ad hoc baseado em uma classe baseada no comportamento *ad hoc* | Depende do tipo de conjunto de dados selecionado para o conjunto de dados ad hoc. |
| **[!UICONTROL Relacional]** | Dados relacionais baseados em um esquema relacional. | Depende do tipo de conjunto de dados selecionado para o conjunto de dados relacional. | Qualquer esquema relacional. | Depende do tipo de conjunto de dados selecionado para o conjunto de dados relacional. |

{{relational-dataset-important}}

### Adicionar conjuntos de dados

É possível adicionar um ou mais conjuntos de dados da Experience Platform durante a criação ou edição de uma conexão.

#### Para conexões com base em pessoas

1. Na interface **[!UICONTROL Conexão]** > **[!UICONTROL _Nome da conexão_]**, selecione ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Adicionar conjuntos de dados]**.

1. Na etapa ➊ **[!UICONTROL Selecionar conjuntos de dados]**, você verá uma lista dos conjuntos de dados da Experience Platform.

   ![Selecionar conjuntos de dados](assets/select-datasets.png)

   Para cada conjunto de dados, a lista mostra:

   | Coluna | Descrição |
   |---|---|
   | **[!UICONTROL Conjunto de dados]** | Nome do conjunto de dados. Selecione o nome para acessar o conjunto de dados na Experience Platform. Select ![InfoOutline](/help/assets/icons/InfoOutline.svg) para exibir um pop-up com mais detalhes para o conjunto de dados. Você pode selecionar **[!UICONTROL Editar na plataforma]** para editar o conjunto de dados diretamente na Experience Platform. |
   | **[!UICONTROL Tipo de conjunto de dados]** | O tipo de conjunto de dados: [Evento](#event-dataset), [Perfil](#profile-dataset), [Pesquisa](#lookup-dataset), [Resumo](#summary-dataset), [Ad hoc](#ad-hoc-dataset) ou [Relacional](#relational-dataset). |
   | **[!UICONTROL Número de registros]** | O total de registros no mês anterior do conjunto de dados na Experience Platform. |
   | **[!UICONTROL Esquema]** | O esquema do conjunto de dados. Selecione o nome para acessar o esquema na Experience Platform. |
   | **[!UICONTROL Último lote]** | O estado do último lote assimilado na Experience Platform. Consulte [Estados dos lotes](https://experienceleague.adobe.com/pt-br/docs/experience-platform/ingestion/batch/troubleshooting#batch-states) para mais informações. |
   | **[!UICONTROL ID do conjunto de dados]** | A ID do conjunto de dados. |
   | **[!UICONTROL Última atualização]** | O último carimbo de data e hora atualizado do conjunto de dados. |

   * Para alterar as colunas exibidas para a lista de conjuntos de dados, selecione ![ColumnSetting](/help/assets/icons/ColumnSetting.svg) e selecione as colunas a serem exibidas na caixa de diálogo [!UICONTROL Personalizar tabela].
   * Para pesquisar um conjunto de dados específico, use o campo ![Pesquisar](/help/assets/icons/Search.svg).
   * Para alternar entre mostrar ou ocultar os conjuntos de dados selecionados, selecione ![SelectBoxAll](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL Ocultar selecionados]** ou **[!UICONTROL Mostrar selecionados]**.
   * Para remover um conjunto de dados da lista de conjuntos de dados selecionados, use ![Fechar](/help/assets/icons2/Close.svg). Para remover todos os conjuntos de dados selecionados, clique em **[!UICONTROL Limpar tudo]**.
   * Para exibir os detalhes de um conjunto de dados, selecione ![InfoOutline](/help/assets/icons/InfoOutline.svg).


1. Selecione um ou mais conjuntos de dados e clique em **[!UICONTROL Próximo]**. Pelo menos um conjunto de dados de evento ou resumo precisa fazer parte da conexão.

1. Configure as [configurações de cada um dos conjuntos de dados selecionados](#dataset-settings), um por um, na etapa ➋ **[!UICONTROL Configurações do conjunto de dados]** da caixa de diálogo **[!UICONTROL Adicionar conjuntos de dados]**.

   ![Adicionar conjuntos de dados](assets/add-dataset.png)

   * Para remover um conjunto de dados da conexão, selecione ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Para voltar atrás, selecione **[!UICONTROL Voltar]**.
   * Para cancelar a adição de conjuntos de dados a uma conexão, selecione **[!UICONTROL Cancelar]**.

1. Você precisa especificar todas as configurações necessárias para os conjuntos de dados selecionados antes de continuar. Se a entrada obrigatória estiver ausente, você verá um número vermelho que indica quantos conjuntos de dados de um tipo específico estão ausentes nessa entrada obrigatória. Um ![AlertRed](/help/assets/icons/AlertRed.svg) e uma explicação em vermelho identificam campos obrigatórios que não têm entrada ou um valor selecionado. Depois de definir todas as configurações necessárias para todos os conjuntos de dados, selecione **[!UICONTROL Próximo]**.
1. Em ❸ **[!UICONTROL Visualização dos conjuntos de dados]**, você verá uma visualização para cada conjunto de dados com base em um conjunto simples de dados assimilados recentemente.

   ![Visualização de um conjunto de dados ao adicionar conjuntos de dados como parte de uma conexão](/help/connections/assets/add-dataset-preview.png)

   * Para mostrar namespaces para cada uma das colunas na tabela, habilite **[!UICONTROL Mostrar namespace da coluna]**.
   * Para pesquisar nos dados de exemplo, use ![Pesquisar](/help/assets/icons/Search.svg).
   * Para configurar quais colunas serão exibidas, selecione ![ColumnSetting](/help/assets/icons/ColumnSetting.svg). <br/>Na caixa de diálogo **[!UICONTROL Personalizar tabela]**:
     1. Select as colunas que deseja mostrar na tabela.
     1. Select **[!UICONTROL Aplicar]** para aplicar a seleção ou **[!UICONTROL Cancelar]** para cancelar a seleção.
   * Para exibir os dados de colunas que contêm dados de matriz ou objeto, selecione **[!UICONTROL Valores]**.

   O painel **[!UICONTROL Informações do conjunto de dados]** mostra detalhes sobre o conjunto de dados. Select o valor de **[!UICONTROL Schema]** ou **[!UICONTROL Conjunto de Dados]** para abrir a interface relevante no Experience Platform em uma nova guia do navegador.

   * Para remover um conjunto de dados da conexão, selecione ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Para voltar atrás, selecione **[!UICONTROL Voltar]**.
   * Para cancelar a adição de conjuntos de dados a uma conexão, selecione **[!UICONTROL Cancelar]**.


1. Selecione **[!UICONTROL Adicionar conjuntos de dados]** para adicionar os conjuntos de dados configurados à conexão.



#### Para conexões baseadas em conta

É possível adicionar um ou mais conjuntos de dados da Experience Platform durante a criação ou edição de uma conexão.


1. Na interface **[!UICONTROL Conexão]** > **[!UICONTROL _Nome da conexão_]**, selecione ![DataAdd](/help/assets/icons/DataAdd.svg) **[!UICONTROL Adicionar conjuntos de dados]**.

1. Na etapa ➊ **[!UICONTROL Selecionar conjuntos de dados]**, você verá uma lista dos conjuntos de dados da Experience Platform.

   ![Selecionar conjuntos de dados](assets/select-datasets.png)

   Para cada conjunto de dados, a lista mostra:

   | Coluna | Descrição |
   |---|---|
   | **[!UICONTROL Conjunto de dados]** | Nome do conjunto de dados. Selecione o nome para acessar o conjunto de dados na Experience Platform. Selecione ![Informações](/help/assets/icons/InfoOutline.svg) para exibir uma janela pop-up com mais detalhes sobre o conjunto de dados. Você pode selecionar **[!UICONTROL Editar na plataforma]** para editar o conjunto de dados diretamente na Experience Platform. |
   | **[!UICONTROL Tipo de conjunto de dados]** | O tipo de conjunto de dados: [Evento](#event-dataset), [Perfil](#profile-dataset), [Pesquisa](#lookup-dataset), [Resumo](#summary-dataset), [Ad hoc](#ad-hoc-dataset) ou [Relacional](#relational-dataset). |
   | **[!UICONTROL Número de registros]** | O total de registros no mês anterior do conjunto de dados na Experience Platform. |
   | **[!UICONTROL Esquema]** | O esquema do conjunto de dados. Selecione o nome para acessar o esquema na Experience Platform. |
   | **[!UICONTROL Último lote]** | O estado do último lote assimilado na Experience Platform. Consulte [Estados dos lotes](https://experienceleague.adobe.com/pt-br/docs/experience-platform/ingestion/batch/troubleshooting#batch-states) para mais informações. |
   | **[!UICONTROL ID do conjunto de dados]** | A ID do conjunto de dados. |
   | **[!UICONTROL Última atualização]** | O último carimbo de data e hora atualizado do conjunto de dados. |

   * Para alterar as colunas exibidas para a lista de conjuntos de dados, selecione ![Configurações de coluna](/help/assets/icons/ColumnSetting.svg) e selecione as colunas a serem exibidas na caixa de diálogo [!UICONTROL Personalizar tabela].
   * Para pesquisar um conjunto de dados específico, use o campo ![Pesquisar](/help/assets/icons/Search.svg).
   * Para alternar entre mostrar ou ocultar os conjuntos de dados selecionados, clique em ![Selecionar](/help/assets/icons/SelectBoxAll.svg) **[!UICONTROL Ocultar selecionados]** ou **[!UICONTROL Mostrar selecionados]**.
   * Para remover um conjunto de dados da lista de conjuntos de dados selecionados, use ![Fechar](/help/assets/icons/Close.svg). Para remover todos os conjuntos de dados selecionados, clique em **[!UICONTROL Limpar tudo]**.
   * Para exibir os detalhes de um conjunto de dados, selecione ![InfoOutline](/help/assets/icons/InfoOutline.svg).


1. Selecione um ou mais conjuntos de dados e clique em **[!UICONTROL Próximo]**. Pelo menos um conjunto de dados de evento ou resumo precisa fazer parte da conexão.

1. Configure as [configurações de cada um dos conjuntos de dados selecionados](#dataset-settings), um por um, na etapa ➋ **[!UICONTROL Configurações do conjunto de dados]** da caixa de diálogo **[!UICONTROL Adicionar conjuntos de dados]**.

   ![Adicionar conjuntos de dados](assets/add-dataset-b2b.png)

1. Selecione **[!UICONTROL Adicionar conjuntos de dados]** para adicionar os conjuntos de dados configurados à conexão. Aparece uma notificação quando você não fornece todas as configurações necessárias para cada um dos conjuntos de dados que deseja adicionar.

   Alternativamente, você pode selecionar **[!UICONTROL Cancelar]** para cancelar a adição de conjuntos de dados à conexão. Ou selecione **[!UICONTROL Voltar]** para voltar à etapa ➊ **[!UICONTROL Selecionar conjuntos de dados]**.


### Editar um conjunto de dados

Para editar um conjunto de dados que já foi configurado para uma conexão, na interface **[!UICONTROL Conexões]** > **[!UICONTROL _Nome da conexão_]**:


#### Para conexões com base em pessoas

1. Select ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conexão]**.
1. ![Mais](/help/assets/icons/More.svg) do Select para o conjunto de dados listado na tabela de conjunto de dados que você deseja editar.
1. Selecione ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conjunto de dados]**.

1. Em ❶ **[!UICONTROL Configurações do conjunto de dados]**, defina as [configurações do conjunto de dados](#dataset-settings) na caixa de diálogo **[!UICONTROL Editar conjunto de dados: _Nome do conjunto de dados_]**.

   ![Editar conjunto de dados](assets/edit-dataset-b2c.png)

   Se você fizer alterações, certifique-se de especificar todas as configurações necessárias para o conjunto de dados antes de continuar. Se a entrada necessária estiver ausente, você não poderá continuar. Um ![AlertRed](/help/assets/icons/AlertRed.svg) e uma explicação em vermelho identificam campos obrigatórios que não têm entrada ou um valor selecionado.

   >[!NOTE]
   >
   >Você não pode editar o **[!UICONTROL Tipo de conjunto de dados]**, **[!UICONTROL ID de pessoa]**, **[!UICONTROL Namespace de identidade]** e **[!UICONTROL Carimbo de data e hora]** de um conjunto de dados [ad hoc](#ad-hoc-dataset) ou [relacional](#relational-dataset) que faça parte de uma conexão salva. Para alterar qualquer uma dessas configurações:
   >
   >1. Exclua o conjunto de dados ad hoc ou relacional existente da conexão.
   >1. Adicione o mesmo conjunto de dados com configurações atualizadas à conexão.
   >

   Para remover o conjunto de dados da conexão, selecione ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.

   Depois de definir todas as configurações necessárias para o conjunto de dados, selecione **[!UICONTROL Avançar]**.

1. Em ❷ **[!UICONTROL Visualização dos conjuntos de dados]**, você verá uma visualização para cada conjunto de dados com base em um conjunto simples de dados assimilados recentemente.

   ![Visualização de um conjunto de dados ao adicionar conjuntos de dados como parte de uma conexão](/help/connections/assets/add-dataset-preview.png)

   * Para mostrar namespaces para cada uma das colunas na tabela, habilite **[!UICONTROL Mostrar namespace da coluna]**.
   * Para pesquisar nos dados de exemplo, use ![Pesquisar](/help/assets/icons/Search.svg).
   * Para configurar quais colunas serão exibidas, selecione ![ColumnSetting](/help/assets/icons/ColumnSetting.svg). <br/>Na caixa de diálogo **[!UICONTROL Personalizar tabela]**:
     1. Select as colunas que deseja mostrar na tabela.
     1. Select **[!UICONTROL Aplicar]** para aplicar a seleção ou **[!UICONTROL Cancelar]** para cancelar a seleção.
   * Para exibir os dados de colunas que contêm dados de matriz ou objeto, selecione **[!UICONTROL Valores]**.

   O painel **[!UICONTROL Informações do conjunto de dados]** mostra detalhes sobre o conjunto de dados. Select o valor **[!UICONTROL Schema]** ou **[!UICONTROL Dataset]** para abrir a interface no Experience Platform em uma nova guia.

   * Para remover um conjunto de dados da conexão, selecione ![RemoveCircle](/help/assets/icons/RemoveCircle.svg) **[!UICONTROL Remove]**.
   * Para voltar atrás, selecione **[!UICONTROL Voltar]**.
   * Para cancelar a adição de conjuntos de dados a uma conexão, selecione **[!UICONTROL Cancelar]**.

1. Selecione **[!UICONTROL Aplicar]** para aplicar as configurações do conjunto de dados. Selecione **[!UICONTROL Cancelar]** para cancelar.


#### Para conexões baseadas em conta

1. Select ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conexão]**.
1. ![Mais](/help/assets/icons/More.svg) do Select para o conjunto de dados listado na tabela de conjunto de dados que você deseja editar.
1. Selecione ![Editar](/help/assets/icons/Edit.svg) **[!UICONTROL Editar conjunto de dados]**.

1. Defina as [configurações do conjunto de dados](#dataset-settings) na caixa de diálogo **[!UICONTROL Editar conjunto de dados: _Nome do conjunto de dados_]**.

   ![Editar conjunto de dados](assets/edit-dataset-b2b.png)

   >[!NOTE]
   >
   >Você não pode editar o **[!UICONTROL Tipo de conjunto de dados]**, **[!UICONTROL ID de pessoa]**, **[!UICONTROL Namespace de identidade]** e **[!UICONTROL Carimbo de data e hora]** de um conjunto de dados [ad hoc](#ad-hoc-dataset) ou [relacional](#relational-dataset) que faça parte de uma conexão salva. Para alterar qualquer uma dessas configurações:
   >
   >1. Exclua o conjunto de dados ad hoc ou relacional existente da conexão.
   >1. Adicione o mesmo conjunto de dados com configurações atualizadas à conexão.
   >

1. Selecione **[!UICONTROL Aplicar]** para aplicar as configurações do conjunto de dados. Selecione **[!UICONTROL Cancelar]** para cancelar.

### Configurações do conjunto de dados

Quando você adiciona conjuntos de dados ou edita um conjunto de dados existente, é necessário ajustar as configurações de cada conjunto de dados. As configurações disponíveis dependem do [tipo de conjunto de dados](#dataset-types) e do tipo de conexão (com base em pessoa ou na conta do [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}).

Todos os conjuntos de dados e tipos de conjunto de dados possuem [configurações e detalhes gerais](#general-dataset-settings-and-details), como importar ou não novos dados e solicitar preenchimentos retroativos.



#### Conjunto de dados de evento {#event-dataset-settings}


As configurações específicas de um conjunto de dados de evento dependem do tipo de conexão.

##### Conexão baseada em pessoas

![Configurações de B2C de conjuntos de dados de evento](assets/event-dataset-settings-b2c.png)

No caso de um conjunto de dados de evento em uma conexão baseada em pessoas, você pode especificar:

| Configuração | Descrição |
| --- | --- |
| **[!UICONTROL ID de pessoa]** | Selecione uma ID de pessoa no menu suspenso de identidades disponíveis. Essas identidades foram definidas no esquema do conjunto de dados na Experience Platform. Consulte [Usar o mapa de identidade como uma ID de pessoa](#use-identity-map-as-a-person-id) para obter informações sobre como usar o mapa de identidade como uma ID de pessoa.<p>Se não houver nenhuma ID de pessoa para escolher, isso significa que nenhuma ID de pessoa foi definida no esquema. Consulte [Definir campos de identidade na interface](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/ui/fields/identity) para obter mais informações. <p>O valor da ID de pessoa selecionada diferencia maiúsculas de minúsculas. Por exemplo, `abc123` e `ABC123` são dois valores diferentes.<p>Se um registro não contiver um valor referente à identidade selecionada como a ID de pessoa do conjunto de dados de evento, o registro será ignorado. |
| **[!UICONTROL Habilitar identificação de identidade]** | Select para [habilitar a identificação de identidade](/help/stitching/overview.md) para este conjunto de dados de evento. |
| **[!UICONTROL Carimbo de data e hora]** | Esta configuração é automaticamente definida como o campo de carimbo de data e hora padrão a partir de esquemas baseados em eventos na Experience Platform. |
| **[!UICONTROL Habilitar filtragem de linha]** | Select para [habilitar a filtragem de linha](#enable-row-filtering). |
| **[!UICONTROL Tipo de fonte de dados]** | Selecione um tipo de fonte de dados. Os tipos de fonte de dados incluem: <ul><li>[!UICONTROL Dados da Web]</li><li>[!UICONTROL Dados do aplicativo móvel]</li><li>[!UICONTROL Dados de POS]</li><li>[!UICONTROL Dados de CRM]</li><li>[!UICONTROL Dados de pesquisa]</li><li>[!UICONTROL Dados da central de atendimento]</li><li>[!UICONTROL Dados de produto]</li><li> [!UICONTROL Dados de contas]</li><li> [!UICONTROL Dados de transação]</li><li>[!UICONTROL Dados de feedback de clientes]</li><li> [!UICONTROL Outro]</li></ul>Este campo é usado para consultar os tipos de fontes de dados que estão sendo usados. |
| **[!UICONTROL Descrição da fonte de dados]** | Uma descrição da fonte de dados quando você seleciona “Outro” como o tipo de fonte de dados. |


##### Conexão baseada em contas

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

No caso de um conjunto de dados de evento em uma conexão baseada em contas, você pode especificar:

![Configurações de B2C de conjuntos de dados de evento](assets/event-dataset-settings-b2b.png)

| Configuração | Descrição |
| --- | --- |
| **[!UICONTROL ID de conta global]** | Aplica-se caso você tenha adicionado “Conta global” como um container à sua conexão.<br/>Select uma ID de conta global (o identificador exclusivo de uma conta) a partir dos campos de identidade que não sejam de identidade ou que não sejam de pessoa disponíveis definidos no esquema do conjunto de dados na Experience Platform. Os valores contidos são usados como identificadores exclusivos de conta no nível da linha sempre que as informações da ID de conta relacionada não estiverem disponíveis no conjunto de dados de Pessoa para Conta.  <p>Se um registro não contiver um valor referente à identidade selecionada como a ID de conta do conjunto de dados de evento, o registro será ignorado. |
| **[!UICONTROL ID de conta]** | Selecione uma ID de conta (o identificador exclusivo de uma conta) entre as identidades disponíveis definidas no esquema do conjunto de dados da Experience Platform. Aplica-se caso você não tenha adicionado “Conta global” como um container à sua conexão. |
| **[!UICONTROL ID da oportunidade]** | Selecione uma ID da oportunidade (o identificador exclusivo de uma oportunidade) entre as identidades disponíveis definidas no esquema do conjunto de dados na Experience Platform. |
| **[!UICONTROL ID do grupo de compra]** | Selecione uma ID do grupo de compra (o identificador exclusivo de um grupo de compra) entre as identidades disponíveis definidas no esquema do conjunto de dados na Experience Platform. |
| **[!UICONTROL ID de pessoa]** | Selecione uma ID de pessoa no menu suspenso de identidades disponíveis. Essas identidades foram definidas no esquema do conjunto de dados na Experience Platform. Consulte [Usar mapa de identidade como uma ID de pessoa](#id-map) para obter informações sobre como usar o mapa de identidade como uma ID de pessoa.<p>Se não houver IDs de pessoa para escolher, significa que uma ou mais IDs de pessoa não foram definidas no esquema. Consulte [Definir campos de identidade na interface](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/ui/fields/identity) para obter mais informações. <p>O valor da ID de pessoa selecionada diferencia maiúsculas de minúsculas. Por exemplo, `abc123` e `ABC123` são dois valores diferentes. |
| **[!UICONTROL Carimbo de data e hora]** | Esta configuração é automaticamente definida como o campo de carimbo de data e hora padrão a partir de esquemas baseados em eventos na Experience Platform. |
| **[!UICONTROL Tipo de fonte de dados]** | Selecione um tipo de fonte de dados. Os tipos de fonte de dados incluem: <ul><li>[!UICONTROL Dados da Web]</li><li>[!UICONTROL Dados do aplicativo móvel]</li><li>[!UICONTROL Dados de POS]</li><li>[!UICONTROL Dados de CRM]</li><li>[!UICONTROL Dados de pesquisa]</li><li>[!UICONTROL Dados da central de atendimento]</li><li>[!UICONTROL Dados de produto]</li><li> [!UICONTROL Dados de contas]</li><li> [!UICONTROL Dados de transação]</li><li>[!UICONTROL Dados de feedback de clientes]</li><li> [!UICONTROL Outro]</li></ul>Este campo é usado para consultar os tipos de fontes de dados que estão sendo usados. |
| **[!UICONTROL Descrição da fonte de dados]** | Uma descrição da fonte de dados quando você seleciona “Outro” como o tipo de fonte de dados. |
| **[!UICONTROL Habilitar filtragem de linha]** | Select para [habilitar a filtragem de linha](#enable-row-filtering). |


##### Habilitar filtragem de linhas

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter"
>title="Habilitar filtragem de linhas"
>abstract="Os filtros de linhas determinam quais eventos são ingeridos no Customer Journey Analytics. Somente os eventos correspondentes são assimilados; todos os outros são permanentemente excluídos e indisponíveis para relatórios, segmentação ou análise.<ul><li>Você pode criar até 10 filtros.</li><li> As alterações nas condições se aplicam somente aos novos dados e não afetam retroativamente os dados assimilados anteriormente nem acionam um preenchimento retroativo histórico.</li></ul>"

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_field"
>title="Campo"
>abstract="Select um campo do conjunto de dados a ser usado para a condição. Você pode usar qualquer campo de qualquer tipo."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_operator"
>title="Condição"
>abstract="Selecione um operador. O operador é usado para validar o campo selecionado em relação aos valores."

>[!CONTEXTUALHELP]
>id="connection_eventdataset_rowfilter_values"
>title="Valores"
>abstract="Insira um ou mais valores. O valor exato da string é usado. Use uma vírgula para separar valores. Cada valor separado por vírgula é considerado distinto e é incluído na condição."

A filtragem de linhas limita a quantidade de dados assimilados de um conjunto de dados de evento, o que restringe os dados disponíveis no container de eventos do Customer Journey Analytics para relatórios e análise. Considere a filtragem de linhas quando não quiser que dados específicos de um conjunto de dados de evento estejam disponíveis no Customer Journey Analytics.

{{release-limited-testing-section}}

Para determinar quais eventos são assimilados no Customer Journey Analytics, ative a filtragem de linhas. Somente os eventos que correspondem às suas condições são assimilados. Todos os outros eventos são excluídos permanentemente e não estão disponíveis para relatórios, segmentação ou análise no Customer Journey Analytics.

* Você pode criar até 10 condições.
* As alterações nas condições na filtragem de linha se aplicam aos novos dados assimilados após a alteração e não afetam os dados anteriores nem acionam um preenchimento retroativo histórico.

>[!CAUTION]
>
>Use a filtragem de linhas com cuidado. As linhas excluídas durante a assimilação não podem ser recuperadas com a remoção do filtro. A recuperação de dados históricos excluídos requer um preenchimento retroativo completo.
>

Para habilitar a filtragem de linhas, selecione **[!UICONTROL Habilitar filtragem de linhas]**. Em seguida, você pode adicionar, modificar, combinar e excluir condições.

![Habilitar filtragem de linha](./assets/enable-row-filtering.png)

* Para adicionar uma condição:

  1. Selecione ![AddCircle](/help/assets/icons/AddCircle.svg) **[!UICONTROL Adicionar condição]**.
  1. Forneça detalhes sobre a condição.
     1. Para selecionar um campo dos dados do evento, use o menu suspenso **[!UICONTROL Campo]**. Todos os campos definidos no esquema associado ao conjunto de dados do evento estão disponíveis para seleção.
     1. Para selecionar um operador, use o menu suspenso **[!UICONTROL Operador]**. Você pode selecionar entre:
        * **[!UICONTROL Igual]**. Incluir linhas nas quais o campo selecionado é igual ao valor especificado.
        * **[!UICONTROL Igual a qualquer um de]**. Incluir linhas nas quais o campo selecionado é igual a qualquer um dos valores especificados.
        * **[!UICONTROL Não é igual]**. Incluir linhas nas quais o campo selecionado não é igual ao valor especificado.
        * **[!UICONTROL Não é igual a nenhum de]**. Incluir linhas nas quais o campo selecionado não é igual a nenhum dos valores especificados.
     1. Insira um ou mais valores. Os valores exatos da string são usados. Use vírgula (`,`) para separar valores. Cada valor separado por vírgula é considerado distinto e é incluído na condição. Uma ![Marca de seleção](/help/assets/icons/Checkmark.svg) verde indica uma entrada válida.

* Para excluir uma condição:

  * Select ![CrossSize300](/help/assets/icons/CrossSize300.svg) dentro da condição.

* Para combinar condições:

  * Cada condição adicional é unida à condição anterior com um operador: **[!UICONTROL AND]** ou **[!UICONTROL OR]**. Select o operador para alternar entre os valores.

Depois de salvar a conexão, a filtragem de linhas que está ativada para qualquer conjunto de dados de evento é aplicada às novas linhas que são assimiladas a partir desse momento. As linhas assimiladas atuais já no Customer Journey Analytics não são atualizadas.

Os dados históricos assimilados existentes não são reprocessados automaticamente. Se as condições de filtragem de linha precisarem ser aplicadas aos dados históricos, um preenchimento retroativo do conjunto de dados será necessário. Por enquanto, os preenchimentos retroativos históricos exigem a assistência da Engenharia do e os clientes não podem iniciar preenchimentos retroativos históricos diretamente.

#### Conjunto de dados Perfil

As configurações específicas de um conjunto de dados de perfil dependem do tipo de conexão.


##### Conexão baseada em pessoas

![Configurações de conjuntos de dados de perfil de B2C](assets/profile-dataset-settings-b2c.png)

No caso de um conjunto de dados de perfil em uma conexão baseada em pessoas, você especifica:

| Configuração | Descrição |
| --- | --- |
| **[!UICONTROL ID de pessoa]** | Selecione uma ID de pessoa no menu suspenso de identidades disponíveis. Essas identidades foram definidas no esquema do conjunto de dados na Experience Platform. Consulte [Usar mapa de identidade como uma ID de pessoa](#id-map) para obter informações sobre como usar o mapa de identidade como uma ID de pessoa.<p>Se não houver nenhuma ID de pessoa para escolher, nenhuma ID de pessoa será definida no esquema. Consulte [Definir campos de identidade na interface](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/ui/fields/identity) para obter mais informações. <p>O valor da ID de pessoa selecionada diferencia maiúsculas de minúsculas. Por exemplo, `abc123` e `ABC123` são dois valores diferentes. <p>Se um registro não contiver um valor da identidade selecionada como a ID de pessoa do conjunto de dados de perfil, o registro será ignorado. |
| **[!UICONTROL Tipo de fonte de dados]** | Selecione um tipo de fonte de dados. Os tipos de fonte de dados incluem: <ul><li>[!UICONTROL Dados da Web]</li><li>[!UICONTROL Dados do aplicativo móvel]</li><li>[!UICONTROL Dados de POS]</li><li>[!UICONTROL Dados de CRM]</li><li>[!UICONTROL Dados de pesquisa]</li><li>[!UICONTROL Dados da central de atendimento]</li><li>[!UICONTROL Dados de produto]</li><li> [!UICONTROL Dados de contas]</li><li> [!UICONTROL Dados de transação]</li><li>[!UICONTROL Dados de feedback de clientes]</li><li> [!UICONTROL Outro]</li></ul>Este campo é usado para consultar os tipos de fontes de dados que estão sendo usados. |
| **[!UICONTROL Descrição da fonte de dados]** | Uma descrição da fonte de dados quando você seleciona “Outro” como o tipo de fonte de dados. |

#### Conexão baseada em contas

![Configurações de conjuntos de dados de perfil de B2B](assets/profile-dataset-settings-b2b.png)

No caso de um conjunto de dados de perfil em uma conexão baseada em contas, você especifica:

| Configuração | Descrição |
| --- | --- |
| **[!UICONTROL ID de pessoa]** | Selecione uma ID de pessoa no menu suspenso de identidades disponíveis. Essas identidades foram definidas no esquema do conjunto de dados na Experience Platform. Consulte [Usar mapa de identidade como uma ID de pessoa](#id-map) para obter informações sobre como usar o mapa de identidade como uma ID de pessoa.<p>Se não houver nenhuma ID de pessoa para escolher, nenhuma ID de pessoa será definida no esquema. Consulte [Definir campos de identidade na interface](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/ui/fields/identity) para obter mais informações. <p>O valor da ID de pessoa selecionada diferencia maiúsculas de minúsculas. Por exemplo, `abc123` e `ABC123` são dois valores diferentes. <p>Se um registro não contiver um valor da identidade selecionada como a ID de pessoa do conjunto de dados de perfil, o registro será ignorado. |
| **[!UICONTROL Campo de conta global]** | Selecione um campo de conta global para permitir a geração de relatórios baseados em contas referentes ao conjunto de dados no menu suspenso de identidades disponíveis. Aplica-se caso você tenha adicionado “Conta global” como um container à sua conexão. |
| **[!UICONTROL Campo de conta]** | Selecione um campo de conta para permitir a geração de relatórios baseados em contas referentes ao conjunto de dados no menu suspenso de identidades disponíveis. Aplica-se caso você não tenha adicionado “Conta global” como um container à sua conexão. |
| **[!UICONTROL Tipo de fonte de dados]** | Selecione um tipo de fonte de dados. Os tipos de fonte de dados incluem: <ul><li>[!UICONTROL Dados da Web]</li><li>[!UICONTROL Dados do aplicativo móvel]</li><li>[!UICONTROL Dados de POS]</li><li>[!UICONTROL Dados de CRM]</li><li>[!UICONTROL Dados de pesquisa]</li><li>[!UICONTROL Dados da central de atendimento]</li><li>[!UICONTROL Dados de produto]</li><li> [!UICONTROL Dados de contas]</li><li> [!UICONTROL Dados de transação]</li><li>[!UICONTROL Dados de feedback de clientes]</li><li> [!UICONTROL Outro]</li></ul>Este campo é usado para consultar os tipos de fontes de dados que estão sendo usados. |
| **[!UICONTROL Descrição da fonte de dados]** | Uma descrição da fonte de dados quando você seleciona “Outro” como o tipo de fonte de dados. |

#### Conjunto de dados de pesquisa

As configurações específicas de um conjunto de dados de pesquisa dependem do tipo de conexão.

##### Conexão baseada em pessoas

![Configurações de conjuntos de dados de evento de pesquisa baseados em pessoas](assets/lookup-dataset-settings-b2c.png)

No caso de um conjunto de dados de pesquisa em uma conexão baseada em pessoas, você especifica:

| Configurações | Descrição |
|---|---|
| **[!UICONTROL Chave]** | A chave a ser usada para um conjunto de dados de pesquisa. <p>Se um registro não contiver um valor da chave selecionada do conjunto de dados de pesquisa, ele será ignorado. |
| **[!UICONTROL Chave correspondente]** | A chave correspondente para entrar em um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento. |
| **[!UICONTROL Tipo de fonte de dados]** | Selecione um tipo de fonte de dados. Os tipos de fonte de dados incluem: <ul><li>[!UICONTROL Dados da Web]</li><li>[!UICONTROL Dados do aplicativo móvel]</li><li>[!UICONTROL Dados de POS]</li><li>[!UICONTROL Dados de CRM]</li><li>[!UICONTROL Dados de pesquisa]</li><li>[!UICONTROL Dados da central de atendimento]</li><li>[!UICONTROL Dados de produto]</li><li> [!UICONTROL Dados de contas]</li><li> [!UICONTROL Dados de transação]</li><li>[!UICONTROL Dados de feedback de clientes]</li><li> [!UICONTROL Outro]</li></ul>Este campo é usado para consultar os tipos de fontes de dados que estão sendo usados. |
| **[!UICONTROL Descrição da fonte de dados]** | Uma descrição da fonte de dados quando você seleciona “Outro” como o tipo de fonte de dados. |
| **[!UICONTROL Transformar conjunto de dados]** | Para conjuntos de dados de pesquisa B2B específicos, é possível habilitar a transformação de um conjunto de dados para cenários de relatório adequados baseados em pessoas B2B. Consulte [Transformar conjuntos de dados para pesquisas B2B](transform-datasets-b2b-lookups.md) para obter mais informações. |



##### Conexão baseada em contas

[!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}

![Configurações de conjuntos de dados de evento de pesquisa baseados em contas](assets/lookup-dataset-settings-b2b.png)

No caso de um conjunto de dados de pesquisa em uma conexão baseada em conta, você pode especificar:

| Configurações | Descrição |
|---|---|
| **[!UICONTROL Chave]** | A chave a ser usada para um conjunto de dados de pesquisa. <p>Se um registro não contiver um valor da chave selecionada do conjunto de dados de pesquisa, ele será ignorado. |
| **[!UICONTROL Tipo de chave correspondente]** | Selecione como unir os conjuntos de dados: com base nas opções **[!UICONTROL Corresponder por campo]** ou **[!UICONTROL Corresponder por container]**. Consulte [Corresponder por container de campo](/help/getting-started/cja-b2b-concepts-features.md#match-by-container-or-field) para obter mais informações. |
| **[!UICONTROL Chave correspondente]** | A chave correspondente para entrar em um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento. <br/><br/>Com base no **[!UICONTROL Tipo de chave correspondente]**, escolha o valor apropriado:<ul><li>**[!UICONTROL Corresponder por campo]**: ![Corresponder por campo](assets/match-by-field.png)<br/>Selecione um campo no menu suspenso **[!UICONTROL Chave correspondente]** para entrar com um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento.</li><li>**[!UICONTROL Corresponder por container]**: ![Corresponder por container](assets/match-by-container.png)<br/>Selecione um container do menu suspenso **[!UICONTROL Chave correspondente]** para entrar com um dos conjuntos de dados de evento. Os containers inclusos como parte da configuração da conexão determinam os containers disponíveis para seleção.</li></ul> |
| **[!UICONTROL Campo de conta global]** | A ID de conta global a ser usada para a geração de relatórios baseados em contas. |



#### Conjunto de dados de resumo

As configurações específicas de um conjunto de dados de resumo são:

| Configuração | Descrição |
|---|---|
| **[!UICONTROL Carimbo de data e hora]** | Esta configuração é automaticamente definida como o campo de carimbo de data e hora padrão a partir de esquemas baseados em eventos na Experience Platform. |
| **[!UICONTROL Fuso horário]** | Selecione o fuso horário apropriado para os dados de resumo da série temporal. |
| **[!UICONTROL Granularidade]** | Representa o intervalo usado para agregar dados de resumo, atualmente por hora ou por dia. Derivado dos dados contidos no conjunto de dados. |


#### Conjunto de dados ad hoc

>[!NOTE]
>
>Embora seja possível configurar e selecionar, por motivos de desempenho, evite usar um conjunto de dados ad hoc para dados de série temporal (evento, resumo). Conjuntos de dados relacionais ou genéricos baseados em XDM são muito mais adequados para dados de séries temporal que conjuntos de dados ad hoc.

As configurações específicas de um conjunto de dados ad hoc são:

| Configuração | Tipo de conjunto de dados selecionado | Descrição |
|---|---|---|
| **[!UICONTROL Tipo de conjunto de dados]** | N/A | O tipo de dados no conjunto de dados ad hoc. Os valores possíveis são: **[!UICONTROL Evento]**, **[!UICONTROL Perfil]** (não disponível para [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}), **[!UICONTROL Pesquisa]** e **[!UICONTROL Resumo]**. Se você quiser usar dados de perfil ad hoc para uma conexão baseada em conta, selecione **[!UICONTROL Pesquisa]** como o **[!UICONTROL Tipo de conjunto de dados]** e use a **[!UICONTROL Chave]** e a **[!UICONTROL Chave de Correspondência]** para trazer os dados da conta. |
| **[!UICONTROL ID de pessoa]** | Evento, perfil | Selecione um campo do esquema ad hoc ou relacional que representa a ID de pessoa. Esse campo pode ser qualquer campo do conjunto de dados. Selecione entre **[!UICONTROL Campos de namespace de identidade]** ou **[!UICONTROL Campos que não são de identidade]**. <br/>Você só pode selecionar um identificador de **[!UICONTROL Namespace de identidade]** se um ou mais campos do esquema ad hoc estiverem rotulados como uma identidade e tiverem um namespace de identidade. |
| **[!UICONTROL Namespace de identidade]** | Evento | Selecione um namespace de identidade caso tenha selecionado uma ID de pessoa de **[!UICONTROL campos que não são de identidade]**. |
| **[!UICONTROL Carimbo de data e hora]** | Evento, resumo | Selecione um campo do esquema ad hoc que representa o campo de carimbo de data e hora. Esse campo pode ser qualquer um dos campos disponíveis do tipo `DateTime`. |
| **[!UICONTROL Chave]** | Pesquisa | A chave a ser usada para um conjunto de dados de pesquisa.<br/>Se um registro não contiver um valor da chave selecionada do conjunto de dados de pesquisa, o registro será ignorado. |
| **[!UICONTROL Chave correspondente]** | Pesquisa | A chave correspondente para entrar em um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento ou pesquisa. |


#### Conjunto de dados relacional

>[!NOTE]
>
>Os conjuntos de dados relacionais são usados predominantemente para permitir o uso do futuro recurso de espelhamento de dados da Experience Platform no Customer Journey Analytics.
>

{{relational-dataset-important}}

As configurações específicas de um conjunto de dados relacional são:

| Configuração | Tipo de conjunto de dados selecionado | Descrição |
|---|---|---|
| **[!UICONTROL Tipo de conjunto de dados]** | N/A | O tipo de dados no conjunto de dados relacional.<br/>Se o conjunto de dados contiver dados de série temporal, os valores possíveis são: **[!UICONTROL Evento]** e **[!UICONTROL Resumo]**. <br/>Se o conjunto de dados contiver dados de registro, os valores possíveis serão: **[!UICONTROL Perfil]** (não disponível para [!BADGE B2B edition]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"}) e **[!UICONTROL Pesquisa]**. Se você quiser usar dados de perfil relacional para uma conexão baseada em conta, selecione **[!UICONTROL Pesquisa]** como o **[!UICONTROL Tipo de conjunto de dados]** e use a **[!UICONTROL Chave]** e a **[!UICONTROL Chave correspondente]** para trazer os dados da conta. |
| **[!UICONTROL ID de pessoa]** | Evento, perfil | Selecione um campo do esquema relacional que representa a ID de pessoa. A seleção limita-se à lista de campos do esquema relacional que estão marcados como “Identidade” e têm um namespace de identidade. |
| **[!UICONTROL Carimbo de data e hora]** | Evento, resumo | O campo definido como descritor do carimbo de data e hora no esquema. Esse campo é preenchido automaticamente. |
| **[!UICONTROL Chave]** | Pesquisa | A chave a ser usada para um conjunto de dados de pesquisa.<br/>Se um registro não contiver um valor da chave selecionada do conjunto de dados de pesquisa, o registro será ignorado. |
| **[!UICONTROL Chave correspondente]** | Pesquisa | A chave correspondente para entrar em um dos conjuntos de dados de evento. Se esta lista estiver vazia, você provavelmente não adicionou nem configurou um conjunto de dados de evento ou pesquisa. |


#### Configurações e detalhes gerais do conjunto de dados

Cada (tipo de) conjunto de dados tem as seguintes configurações comuns:

{{common-dataset-settings}}


### Assimilar dados novamente

Às vezes, é necessário assimilar novamente os dados de um ou mais conjuntos de dados em uma conexão. No caso de um conjunto de dados ad hoc ou relacional, você precisa [excluir e adicionar o conjunto de dados novamente](#edit-a-dataset). No caso de outros conjuntos de dados, você pode atualizar as configurações. Para fazer isso:

1. No conjunto de dados para o qual você deseja assimilar os dados novamente:

   1. Altere uma destas opções:

      * Um identificador (ID de pessoa, ID de conta ou outra ID) de um conjunto de dados de evento já assimilado.
      * Uma chave, chave correspondente ou tipo de chave correspondente (campo ou container) de um conjunto de dados de perfil ou pesquisa já assimilado.

      Alternativamente, você pode alternar o **[!UICONTROL Preenchimento retroativo de todos os dados existentes]** no conjunto de dados.

   1. Selecione **[!UICONTROL Aplicar]** para aplicar as alterações no conjunto de dados.



1. Selecione **[!UICONTROL Salvar]** para salvar a conexão. Os dados são assimilados novamente para os conjuntos de dados específicos.


### Excluir um conjunto de dados

Quando você exclui um conjunto de dados, aparece uma notificação sobre as implicações da exclusão. A exclusão de um conjunto de dados pode afetar todas as conexões, visualizações de dados e projetos associados. Além disso, no caso da exclusão do único conjunto de dados de evento ou de resumo da conexão, você precisa adicionar outro conjunto de dados de evento ou de resumo. Você só pode salvar uma conexão que contenha pelo menos um conjunto de dados de evento ou de resumo.


### Preenchimentos retroativos anteriores

Ao selecionar ![Histórico](/help/assets/icons/History.svg) **[!UICONTROL Preenchimentos retroativos anteriores]** na interface, uma caixa de diálogo **[!UICONTROL Preenchimentos retroativos anteriores: _Nome do conjunto de dados_]**&#x200B;mostra os preenchimentos retroativos mais recentes do conjunto de dados.


## Visualização da conexão {#preview}

Para visualizar a conexão que você criou, selecione ![PageSearch](/help/assets/icons/PageSearch.svg) **[!UICONTROL Visualização de conexão]** na caixa de diálogo Configurações de conexão.

![Visualização da conexão](assets/create-conn4.png)

Esta visualização contém algumas colunas que listam a configuração da conexão. Os tipos de colunas mostrados dependem dos conjuntos de dados individuais.


## Mapa de conexão

Para ver um mapa dos relacionamentos entre os conjuntos de dados que fazem parte da sua conexão, selecione ![GraphPathing](/help/assets/icons/GraphPathing.svg) **[!UICONTROL Mapa de conexão]** na caixa de diálogo Configurações da conexão.

![Mapa de conexão](assets/connectionmap.png)

Este mapa ajuda você a entender como definiu sua conexão. E como você configurou a relação entre seu evento, perfil, pesquisa e conjuntos de dados de resumo, usando contêineres e identificadores.


## Usar campos numéricos como chaves de pesquisa e valores de pesquisa {#numeric}

Essa funcionalidade de pesquisa é útil se você quiser adicionar um campo numérico, como um custo ou margem, a um campo de chave baseado em string. Ela permite que valores numéricos façam parte de pesquisas, como chaves ou como valores. No esquema de pesquisa, você pode ter valores numéricos vinculados aos nomes de produtos, COGS, custos de marketing ou margens. Este é um exemplo de esquema de pesquisa na Adobe Experience Platform:

![Esquema de pesquisa](assets/schema.png)

Agora, é possível trazer esses valores como métricas ou dimensões para os relatórios do Customer Journey Analytics. Ao configurar sua conexão e extrair conjuntos de dados de pesquisa, você pode editar os conjuntos de dados para selecionar a variável [!UICONTROL Chave] e [!UICONTROL Chave de correspondência]:

![Conjunto de dados de edição](assets/lookup-dataset.png)

Ao configurar uma visualização de dados com base nessa conexão, você adiciona os valores numéricos como componentes à visualização de dados. Qualquer projeto baseado nessa visualização de dados pode, então, gerar relatórios sobre esses valores numéricos.

## Usar o Mapa de identidade como uma ID de pessoa {#id-map}

O Customer Journey Analytics permite usar o Mapa de identidade para sua ID de pessoa. O mapa de identidade é uma estrutura de dados de mapa que permite que alguém carregue pares de valores de chaves. As chaves são namespaces de identidade e o valor é uma estrutura que contém o valor de identidade. O Mapa de identidade existe em cada linha/evento carregado e é preenchido de acordo com cada linha.

O Mapa de identidade está disponível para qualquer conjunto de dados que use um esquema com base na classe [ExperienceEvent XDM](https://experienceleague.adobe.com/pt-br/docs/experience-platform/xdm/home). Ao selecionar um conjunto de dados como esse para ser incluído em uma conexão do Customer Journey Analytics, você tem a opção de selecionar um campo como a ID primária ou o Mapa de identidade:

![](assets/idmap1.png)

Ao selecionar o Mapa de identidade, você terá duas opções adicionais de configuração:

| Opção | Descrição |
|---|---|
| **[!UICONTROL Usar namespace de identidade primário]** | Esta opção instrui o Customer Journey Analytics a encontrar a identidade no Mapa de Identidade que está marcada com um atributo `primary=true` e usar essa identidade como a ID de pessoa para essa linha. Essa identidade é a chave primária usada na Experience Platform para particionamento. Além disso, essa identidade também é a principal candidata a ser usada como ID de pessoa do Customer Journey Analytics (dependendo de como o conjunto de dados está configurado na conexão do Customer Journey Analytics). |
| **[!UICONTROL Namespace]** | (Essa opção só estará disponível se você não usar o Namespace de ID primária.) Os namespaces de identidade são um componente do [Serviço de identidade da Experience Platform](https://experienceleague.adobe.com/pt-br/docs/experience-platform/identity/features/namespaces). Os namespaces servem como indicadores do contexto ao qual uma identidade está relacionada. Se você especificar um namespace, o Customer Journey Analytics pesquisará cada linha do mapa de identidade para encontrar a chave desse namespace e usará a identidade desse namespace como a ID de pessoa dessa linha. Como o Customer Journey Analytics não pode fazer uma verificação completa de todas as linhas do conjunto de dados para determinar quais namespaces estão presentes, todos os namespaces possíveis são exibidos no menu suspenso. Você deve saber quais namespaces estão especificados nos dados, pois eles não são detectados automaticamente. |

{style="table-layout:auto"}

### Casos de borda do Mapa de identidade {#id-map-edge}

Essa tabela mostra as duas opções de configuração quando houver casos de borda e como eles são tratados:

| Opção | Nenhuma ID presente no mapa de identidade | Várias IDs, nenhuma marcada como primária | Várias IDs são marcadas como primárias | ID única, marcada como primária ou não | Namespace inválido com uma ID marcada como primária |
|---|---|---|---|---|---|
| **[!UICONTROL Usar namespace de identidade principal] verificado**<br/>![&#x200B; Usar namespace de identidade principal](assets/use-primary-identity-namespace.png) | O Customer Journey Analytics descarta a linha. | O Customer Journey Analytics descarta a linha, pois nenhuma ID primária foi especificada. | Todas as IDs marcadas como primárias, em todos os namespaces, são extraídas para uma lista. Elas são então classificadas alfabeticamente; com essa nova classificação, o primeiro namespace com sua primeira ID é usado como a ID de pessoa. | Essa ID única é usada como a ID de pessoa. | Embora o namespace possa ser inválido (não está presente na Adobe Experience Platform), o Customer Journey Analytics usa a ID primária sob esse namespace como a ID de pessoa. |
| **[!UICONTROL Namespace de Mapa de Identidade Específico] selecionado**<br/>![&#x200B; Não usar namespace de identidade primário](assets/not-use-primary-identity-namespace.png) | O Customer Journey Analytics descarta a linha. | Todas as IDs no namespace selecionado são extraídas em uma lista e a primeira é usada como a ID de pessoa. | Todas as IDs no namespace selecionado são extraídas em uma lista e a primeira é usada como a ID de pessoa. | Todas as IDs no namespace selecionado são extraídas em uma lista e a primeira é usada como a ID de pessoa. | Todas as IDs no namespace selecionado são extraídas em uma lista e a primeira é usada como a ID de pessoa. (Somente um namespace válido pode ser selecionado no momento da criação da conexão, portanto, não é possível que um namespace/ID inválido seja usada como ID de pessoa). |

{style="table-layout:auto"}

## Calcular o número médio de eventos diários {#average-number}

Esse cálculo é feito para cada conjunto de dados na conexão.

1. Acesse os [Serviço de consultas da Adobe Experience Platform](https://experienceleague.adobe.com/pt-br/docs/experience-platform/query/home) e crie uma consulta.

   A consulta tem esta aparência:

   ```
   Select AVG(A.total_events) from (Select DISTINCT COUNT (*) as total_events, date(TIMESTAMP) from analytics_demo_data GROUP BY 2 Having total_events>0) A;
   ```

   Neste exemplo, “analytics_demo_data” é o nome do conjunto de dados.

2. Para mostrar todos os conjuntos de dados existentes na Adobe Experience Platform, execute a consulta `Show Tables`.


>[!MORELIKETHIS]
>
>* [Visão geral da assimilação de dados](/help/data-ingestion/data-ingestion.md)
>* Blog: [como aproveitar os conjuntos de dados de evento, pesquisa e perfil no Adobe Customer Journey Analytics](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/how-to-leverage-event-lookup-and-profile-datasets-in-adobe-customer-journey-analytics-12699?lang=pt)

