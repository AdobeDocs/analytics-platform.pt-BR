---
title: Gerenciar feeds de dados no Customer Journey Analytics
description: Saiba como filtrar, editar, duplicar, parar, pausar, ativar, marcar e arquivar feeds de dados no Customer Journey Analytics e visualizar seu histórico de tarefas.
hide: true
feature: Components
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 2%
---
# Gerenciar feeds de dados

{{release-limited-testing}}

Depois de [criar um feed de dados](create-feed.md), você poderá localizar, editar, duplicar, parar, pausar, ativar, marcar e arquivar os dados e exibir seu histórico de trabalhos.

Os administradores podem ver os feeds de dados que todos os usuários na organização criam. <!-- SME CHECK: Do non-admins see only the data feeds they create? Unlike the Full-table exports and Logs tabs, the Data feeds tab has no "View ... for all users" option. Is the Created by filter available to non-admins? -->

<!-- FOLLOW-UP: Add a screenshot of the Data feeds tab. -->

## Filtrar e pesquisar feeds de dados

Para encontrar as informações necessárias, você pode filtrar a lista de feeds de dados ou pesquisar por um feed de dados.

### Filtrar a lista de feeds de dados

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Select na guia [!UICONTROL **Feeds de dados**].

1. Select o ícone **Filtro** ![Ícone Filtro](/help/assets/icons/Filter.svg).

   Você pode filtrar pelos seguintes critérios:

   | Filtro | Descrição |
   | --- | --- |
   | [!UICONTROL **Status**] | O status do feed de dados. Os seguintes status estão disponíveis: <ul><li>[!UICONTROL **Ativo**]: o feed de dados está em execução e os trabalhos estão agendados.</li><li>[!UICONTROL **Parado**]: um feed ao vivo que foi parado. Quando você [ativa](#activate-a-data-feed) um feed de dados interrompido, ele não envia dados referentes ao tempo em que foi interrompido. Para obter esses dados, crie um feed de preenchimento retroativo para as datas ausentes.</li><li>[!UICONTROL **Pausado**]: feed de preenchimento retroativo pausado. Quando você [ativa](#activate-a-data-feed) um feed de dados pausado, ele continua de onde parou.</li><li>[!UICONTROL **Erro**]: os últimos 5 trabalhos do feed de dados falharam em uma linha. Não há mais trabalhos agendados até que você [ative](#activate-a-data-feed) o feed de dados. Um email é enviado para notificá-lo de que o feed de dados foi desativado.</li><li>[!UICONTROL **Concluído**]: a programação do feed de dados foi encerrada. Um feed de preenchimento retroativo enviou dados para todas as datas ou um feed ativo atingiu sua data de expiração.</li><li>[!UICONTROL **Arquivado**]: o feed de dados foi [arquivado](#archive-a-data-feed). Os feeds de dados arquivados não podem ser alterados ou restaurados.</li></ul> <!-- SME CHECK (Error): Who receives the "feed deactivated" email: the users in the Notify field, the creator, or both? FOLLOW-UP: Planned statuses not yet in the UI: Error complete (shows as an error but behaves like Completed), Draft (save as draft), and Pending. Add them when they ship. --> |
   | [!UICONTROL **Tipo de conta**] | O tipo de conta de nuvem para a qual o feed de dados envia dados. Os seguintes tipos de conta estão disponíveis: <ul><li>[!UICONTROL **AEP Data Landing Zone**]</li><li>[!UICONTROL **Amazon S3 Role ARN**]</li><li>[!UICONTROL **Armazenamento na nuvem do Google**]</li><li>[!UICONTROL **Azure RBAC**]</li><li>[!UICONTROL **Azure SAS**]</li><li>[!UICONTROL **Snowflake**]</li></ul><p>Para obter informações sobre como configurar contas e os locais dentro delas, consulte [Configurar contas de exportação em nuvem](/help/components/exports/cloud-export-accounts.md) e [Configurar locais de exportação em nuvem](/help/components/exports/cloud-export-locations.md).</p> |
   | [!UICONTROL **Tipo**] | O tipo de feed de dados. Os seguintes tipos estão disponíveis: <ul><li>[!UICONTROL **Preenchimento retroativo**]: um feed de preenchimento retroativo, que envia dados históricos.</li><li>[!UICONTROL **Diariamente**]: um feed ao vivo que envia dados diariamente.</li><li>[!UICONTROL **Por hora**]: um feed ao vivo que envia dados por hora.</li></ul><p>Para obter mais informações, consulte os campos [!UICONTROL **Tipo de feed**] e [!UICONTROL **Frequência**] em [Criar e configurar um feed de dados](create-feed.md#create-and-configure-data-feed).</p> |
   | [!UICONTROL **Criado por**] | O usuário que criou o feed de dados. |

   {style="table-layout:auto"}

### Pesquisar feeds de dados

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Select na guia [!UICONTROL **Feeds de dados**].

1. No campo de pesquisa no canto superior direito, comece digitando o nome do feed de dados que você está pesquisando. A pesquisa corresponde apenas aos nomes dos feeds de dados.

## Exibir detalhes do feed de dados

Você pode exibir detalhes sobre um feed de dados sem abri-lo.

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Select na guia [!UICONTROL **Feeds de dados**].

1. Select o ícone **Informações** ![Informações](/help/assets/icons/InfoOutline.svg) ao lado do nome do feed de dados.

   Os seguintes detalhes são exibidos:

   * [!UICONTROL **Descrição**]: a descrição do feed de dados.
   * [!UICONTROL **ID**]: a ID atribuída ao feed de dados quando ele é criado.
   * [!UICONTROL **Criado por**]: o usuário que criou o feed de dados.
   * [!UICONTROL **Conta**]: a conta de nuvem para a qual o feed de dados envia dados.
   * [!UICONTROL **Último envio**]: a data e a hora em que o feed de dados enviou os dados pela última vez.

## Editar um feed de dados

Você pode editar os detalhes, a estrutura de dados e as configurações de entrega de um feed de dados. Você não pode alterar a visualização de dados, o tipo de feed ou a data de início após criar um feed de dados. Para usar um modo de exibição de dados, tipo de feed ou data de início diferente, [crie um novo feed de dados](create-feed.md).

Esta opção está disponível para todos os [status](#filter-the-list-of-data-feeds) exceto [!UICONTROL **Arquivados**].

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados que deseja editar.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Selecione [!UICONTROL **Editar**].

   A página de edição é exibida, com as seguintes guias: [!UICONTROL **Detalhes**], [!UICONTROL **Estrutura de dados**] e [!UICONTROL **Entrega**].

1. Atualize qualquer uma das opções disponíveis. Para obter informações sobre cada opção, consulte [Criar e configurar um feed de dados](create-feed.md#create-and-configure-data-feed) em [Criar um feed de dados](create-feed.md).

1. Select [!UICONTROL **Avançar**] para ir até a próxima guia e selecione [!UICONTROL **Salvar**] na guia [!UICONTROL **Entrega**].

<!--
SME CHECK:
- Is the final button on the Delivery tab Save, as when you create a data feed?
- Do changes apply starting with the next job? What happens to jobs that are in progress?
- For a Completed backfill feed, does changing the End date restart the data feed?
- Can you change the start date of a live feed that hasn't started yet?
- Does selecting the data feed name in the Feed name column also open the edit page?
-->

## Duplicação de um feed de dados

Você pode duplicar um feed de dados existente. Essa opção está disponível para todos os status.

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados que você deseja duplicar.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Selecione [!UICONTROL **Duplicar**].

   Uma duplicata do feed de dados é criada. O nome do novo feed de dados corresponde ao nome do feed de dados original, com _[!UICONTROL Cópia de]_ adicionada ao início.

1. (Opcional) [Editar o novo feed de dados](#edit-a-data-feed), incluindo o nome e quaisquer outras configurações que você deseja alterar.

<!--
SME CHECK:
- What is the status of a new duplicate? The test data feed "Copy of test" shows Completed with a Last send date, so duplicates might start sending data right away.
- create-feed.md says that data feeds that use the same data view must have different column definitions. A duplicate has the same columns as the original. Does that rule still apply? If so, add a note here.
- The "Copy of" prefix appears translated in some test data feeds (for example, "Copie de" or "のコピー"). Is the prefix based on the language of the user who duplicates the data feed?
-->

## Parar ou pausar um feed de dados

Você pode interromper um feed ativo ou pausar um feed de preenchimento retroativo:

* **Parar um feed ao vivo:** O feed de dados para de enviar dados. Quando você [ativa](#activate-a-data-feed) o feed de dados novamente, ele não envia dados pelo tempo em que foi interrompido. Para obter esses dados, crie um feed de preenchimento retroativo para as datas ausentes.

* **Pausar um feed de preenchimento retroativo:** o feed de dados para de enviar dados. Quando você [ativar](#activate-a-data-feed) o feed de dados novamente, ele será retomado de onde parou.

Esta opção está disponível somente para feeds de dados com um [status](#filter-the-list-of-data-feeds) de [!UICONTROL **Ativo**] ou [!UICONTROL **Erro**].

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados que você deseja parar ou pausar.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Select [!UICONTROL **Stop**] (para feeds em tempo real) ou [!UICONTROL **Pause**] (para feeds de preenchimento retroativo).

   O status do feed de dados muda para [!UICONTROL **Parado**] ou [!UICONTROL **Pausado**].

<!--
SME CHECK:
- Is there a confirmation dialog?
- What happens to a job that's in progress when you stop or pause the data feed? (The PRD mentions jobs stuck in Pending after a feed was stopped.)
-->

## Ativar um feed de dados

Você pode ativar um feed de dados que foi interrompido, pausado ou desativado devido a erros. A ativação de um feed de dados altera seu status para [!UICONTROL **Ativo**] e os trabalhos são agendados novamente:

* **Feeds em tempo real interrompidos:** o feed de dados reinicia o envio de dados, mas não envia dados durante o tempo em que foi interrompido. Para obter esses dados, crie um feed de preenchimento retroativo para as datas ausentes.

* **Feeds de preenchimento retroativo pausados:** O feed de dados continua de onde parou.

* **Feeds de dados com erros** Antes de ativar o feed de dados, localize e corrija a causa dos trabalhos com falha. Para ver quais trabalhos falharam, [exiba o histórico de trabalhos](#view-job-history-for-a-data-feed).

  <!-- SME CHECK: When you activate a live feed that has a status of Error, does it send the data for the time that it was in Error, or does it skip that time, like a stopped feed? -->

Esta opção está disponível somente para feeds de dados com um [status](#filter-the-list-of-data-feeds) de [!UICONTROL **Parado**], [!UICONTROL **Pausado**] ou [!UICONTROL **Erro**].

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados que você deseja ativar.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Selecione [!UICONTROL **Ativar**].

## Exibir o histórico de tarefas de um feed de dados

Cada feed de dados cria trabalhos que enviam dados para o destino da nuvem. É possível visualizar os trabalhos de um feed de dados, incluindo o status.

Essa opção está disponível para todos os status.

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados cujo histórico de trabalho você deseja exibir.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Select [!UICONTROL **Histórico de trabalhos**].

   A guia [!UICONTROL **Logs**] exibe os trabalhos do feed de dados. Para obter mais informações sobre a guia [!UICONTROL **Logs**], consulte [Gerenciar logs de exportação](/help/components/exports/manage-export-logs.md).

<!-- SME CHECK: Does the Logs tab open filtered to the selected data feed (for example, with the Export ID filter filled in)? Is each log one job (one delivery)? -->

## Marcar um feed de dados

Ao aplicar tags a um feed de dados, você pode exibi-las na coluna [!UICONTROL **Tags**]. Você também pode adicionar tags ao [criar um feed de dados](create-feed.md).

Esta opção está disponível para todos os [status](#filter-the-list-of-data-feeds) exceto [!UICONTROL **Arquivados**].

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado de um ou mais feeds de dados que você deseja marcar.

1. Select [!UICONTROL **Editar marcas**].

1. Na caixa de diálogo [!UICONTROL **Feed de marca**], digite o nome de uma marca para criar uma nova marca ou escolha uma marca existente no menu suspenso.

1. Select [!UICONTROL **Aplicar marcas**].

<!-- SME CHECK: When you select multiple data feeds, does the dialog show the tags that the data feeds have in common (as it does for full table exports)? Do the new tags replace or add to existing tags? -->

## Arquivar um feed de dados

Quando você arquiva um feed de dados, ele interrompe o envio de dados e não pode ser alterado. Não é possível desfazer esta ação. Os feeds de dados arquivados permanecem na guia [!UICONTROL **Feeds de dados**] com o status [!UICONTROL **Arquivado**]. Você ainda pode [duplicar](#duplicate-a-data-feed) um feed de dados arquivado ou [exibir seu histórico de trabalho](#view-job-history-for-a-data-feed).

Esta opção está disponível somente para feeds de dados com um [status](#filter-the-list-of-data-feeds) de [!UICONTROL **Parado**], [!UICONTROL **Pausado**], [!UICONTROL **Erro**] ou [!UICONTROL **Concluído**]. Para arquivar um feed de dados ativo, primeiro [pare ou pause](#stop-or-pause-a-data-feed).

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], marque a caixa de seleção ao lado do feed de dados que deseja arquivar.

   Essa opção não está disponível ao selecionar vários feeds de dados.

1. Select [!UICONTROL **Arquivar**], em seguida, selecione [!UICONTROL **Arquivar**] quando vir a mensagem de confirmação.

<!--
SME CHECK:
- The PRD says that archived data feeds are hidden by default and shown through the filter, but the Data feeds tab currently shows archived data feeds by default. Which is correct?
- Does archiving affect files that were already delivered?
-->

## Configurar colunas na guia [!UICONTROL Feeds de dados]

Você pode adicionar ou remover colunas para configurar quais informações são exibidas.

Select um cabeçalho de coluna para classificar os feeds de dados por essa coluna. Por padrão, os feeds de dados são classificados pela data e hora da última modificação.

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], selecione o ícone **Personalizar tabela** ![Ícone Personalizar tabela](/help/assets/icons/ColumnSetting.svg) acima da tabela.

1. Na caixa de diálogo [!UICONTROL **Personalizar tabela**], selecione as colunas que deseja mostrar. A coluna [!UICONTROL **Nome do feed**] é sempre exibida.

   As seguintes colunas estão disponíveis:

   | Coluna | Descrição |
   | --- | --- |
   | [!UICONTROL **ID**] | A ID atribuída ao feed de dados quando ele é criado. |
   | [!UICONTROL **Status**] | O status do feed de dados. Para obter uma descrição de cada status, consulte o filtro [!UICONTROL **Status**] em [Filtrar a lista de feeds de dados](#filter-the-list-of-data-feeds). |
   | [!UICONTROL **Tags**] | Quaisquer tags aplicadas ao feed de dados. Para obter informações sobre como aplicar marcas a um feed de dados, consulte [Marcar um feed de dados](#tag-a-data-feed). |
   | [!UICONTROL **Tipo**] | O tipo de feed de dados: [!UICONTROL **Preenchimento retroativo**], [!UICONTROL **Diário**] ou [!UICONTROL **Por hora**]. |
   | [!UICONTROL **Tipo de conta**] | O tipo de conta de nuvem para a qual o feed de dados envia dados. |
   | [!UICONTROL **Conta**] | A conta da nuvem para a qual o feed de dados envia dados. |
   | [!UICONTROL **Localização**] | A localização na conta para a qual o feed de dados envia dados. |
   | [!UICONTROL **Criado por**] | O usuário que criou o feed de dados. |
   | [!UICONTROL **Data de criação**] | A data e a hora em que o feed de dados foi criado. |
   | [!UICONTROL **Última modificação**] | A data e a hora em que o feed de dados foi modificado pela última vez. Os feeds de dados são classificados por essa coluna por padrão. |
   | [!UICONTROL **Última data de envio**] | A data e a hora em que o feed de dados enviou os dados pela última vez. |
   | [!UICONTROL **Data de início**] | A data em que o feed de dados começa. |
   | [!UICONTROL **Data de término/expiração**] | A data de término de um feed de preenchimento retroativo ou a data de expiração de um feed ativo. |

   {style="table-layout:auto"}

   Por padrão, as seguintes colunas são exibidas: [!UICONTROL **Status**], [!UICONTROL **Tags**], [!UICONTROL **Tipo**], [!UICONTROL **Tipo de conta**], [!UICONTROL **Última modificação**] e [!UICONTROL **Última data de envio**].

1. Selecione [!UICONTROL **Aplicar**].

## Criar um feed de dados a partir da página Exportações

1. No Customer Journey Analytics, selecione [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Na guia [!UICONTROL **Feeds de dados**], selecione [!UICONTROL **Criar**].

1. Preencha os campos disponíveis para criar seu feed de dados. Para obter informações sobre cada campo, consulte [Criar um feed de dados](create-feed.md).
