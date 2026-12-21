---
title: Criar um feed de dados
description: Saiba como criar um feed de dados e sobre as informações de arquivos a serem fornecidas à Adobe.
hide: true
feature: Components
autotag-review: '2026-05-19T08:45:44.870Z'
TQID: 'https://experienceleague.adobe.com/QgBD7vCkw4YA568XOLlwTnw8eZVZybXr3DFbM1ZKYDw'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '4403'
ht-degree: 14%
---
# Criar um feed de dados

{{release-limited-testing}}

Ao criar um feed de dados, você fornece à Adobe:

* As informações sobre o destino para onde os arquivos de dados brutos serão enviados

* Os dados para inclusão em cada arquivo

* A frequência com que os dados são enviados (incluindo o atraso de processamento para capturar eventos de chegada tardia)

Antes de criar um feed de dados, é importante ter uma compreensão básica dos feeds de dados e garantir o atendimento de todos os pré-requisitos. Para obter mais informações, consulte: [Visão geral dos feeds de dados](data-feed-overview.md).

>[!VIDEO](https://video.tv.adobe.com/v/3510456/?captions=por_br&quality=12&learn=on)

## Criar e configurar um feed de dados {#create-and-configure-data-feed}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_export_file"
>title="Manifesto"
>abstract="Escolha se deseja incluir um arquivo de manifesto em cada entrega do feed de dados. Os arquivos de manifesto contêm informações para cada arquivo incluído no feed de dados. Ao enviar dados do feed de dados em um único pacote, também é possível optar por incluir um arquivo de finalização, mas arquivos de manifesto são recomendados. "

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_notify"
>title="Notifique-me de problemas, quando concluído e quando expirar"
>abstract="Especifique um ou mais endereços de email para os quais uma notificação deve ser enviada quando o feed de dados terminar, estiver expirando ou encontrar problemas. Separe vários endereços de email com vírgulas."

<!-- markdownlint-enable MD034 -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_frequency_granularity"
>title="Frequência"
>abstract="**Frequência de entrega** (feeds em tempo real): a frequência com que o feed de dados é entregue. As entregas horárias contêm o valor de uma hora de dados; as entregas diárias contêm o valor de um dia de dados.<p>Cada entrega também verifica uma janela de processamento contínua de 30 dias para qualificar segmentos, calcular sessões e manter valores de dimensão. Tanto a janela quanto o atraso do processamento podem afetar os eventos incluídos."

<!-- markdownlint-enable MD034 -->

1. Faça logon em [experiencecloud.adobe.com](https://experiencecloud.adobe.com) usando as credenciais da Adobe ID.

1. Selecione [!UICONTROL **Customer Journey Analytics**] no alternador de aplicativos ![App](/help/assets/icons/Apps.svg) na parte superior direita da interface.

1. Na barra de navegação superior, vá para [!UICONTROL **Componentes**] > [!UICONTROL **Exportações**].

1. Select na guia [!UICONTROL **Feeds de dados**].

1. Select [!UICONTROL **Create**] no canto superior direito da tela.

   Ou, se nenhum feed de dados tiver sido criado anteriormente, selecione [!UICONTROL **Criar feed de dados**] dentro da tabela vazia.

   Uma página é exibida com as seguintes guias: [!UICONTROL **Detalhes**], [!UICONTROL **Estrutura de dados**] e [!UICONTROL **Entrega**].

   ![Nova página de feed de dados](assets/data-feed-new.png)

1. Na guia [!UICONTROL **Detalhes**], preencha os seguintes campos:

   | Campo | Função |
   |---------|----------|
   | [!UICONTROL **Nome**] | O nome do feed de dados. Os nomes devem ser exclusivos na visualização de dados selecionada e podem ter até 255 caracteres. <!--[Learn more](/help/export/analytics-data-feed/df-faq.md#must-feed-names-be-unique)--> |
   | [!UICONTROL **Tags**] | Aplique tags ao feed de dados para facilitar a categorização. Você também pode adicionar tags posteriormente, conforme descrito em [Marcar um feed de dados](/help/components/exports/cja-data-feeds/df-manage-feeds.md#tag-a-data-feed). |
   | [!UICONTROL **Descrição**] | Especifique uma descrição para o feed de dados (até 500 caracteres). A descrição adicionada fica visível quando você [exibe os detalhes do feed de dados](/help/components/exports/cja-data-feeds/df-manage-feeds.md#view-data-feed-details) ou [edita o feed de dados](/help/components/exports/cja-data-feeds/df-manage-feeds.md#edit-a-data-feed). |
   | [!UICONTROL **Visualização de dados**] | Select a visualização de dados que contém os dados que você deseja exportar.<p>Considere o seguinte ao selecionar uma visualização de dados:</p> <ul><li>Se vários feeds de dados forem criados para a mesma visualização, cada feed de dados deverá ter definições de coluna diferentes.</li><li>A lista de colunas disponíveis depende da empresa de logon à qual a visualização de dados selecionada pertence. Se você alterar a visualização de dados, a lista de colunas disponíveis poderá ser alterada. </li></ul> |

1. Selecione [!UICONTROL **Próximo**].

1. Na guia [!UICONTROL **Estrutura de dados**], verifique se a exibição de dados correta está selecionada no campo **[!UICONTROL Exibição de dados]**.

   <!--add screenshot-->

1. No menu suspenso [!UICONTROL **Segmentos**], procure e selecione segmentos para filtrar os dados incluídos no feed.

   Quando você aplica vários segmentos, eles são agrupados com um operador AND. Para unir segmentos com um operador OU, primeiro você deve criar um novo segmento no construtor de segmentos e, em seguida, aplicar o novo segmento ao feed de dados.

   Os segmentos aplicados aqui complementam quaisquer segmentos que já possam ter sido aplicados na visualização de dados.

1. (Opcional) No painel à esquerda, use o campo **pesquisa** para localizar componentes específicos. Ou selecione o ícone **Classificar** ![Ícone Classificar componentes](/help/assets/icons/SortOrderDown.svg) para aplicar qualquer uma das seguintes opções de classificação:

   | Opção | Função |
   | --------- | ---------- |
   | [!UICONTROL **Recomendado**] | Classifica componentes com aqueles recomendados no topo da lista. Os componentes usados com mais frequência e mais recentemente por você ou outras pessoas em sua organização são mostrados em uma posição superior na lista. |
   | [!UICONTROL **Ordem alfabética**] | Classifica os componentes em ordem alfabética. |
   | [!UICONTROL **Categórico**] | Classifica componentes semelhantes a [!UICONTROL **Recomendado**], exceto que os componentes são agrupados separadamente em vez de serem misturados. |

1. Adicione componentes à configuração do feed de dados. O painel esquerdo mostra apenas componentes válidos para feeds de dados.

   * **Arrastar e soltar**: arraste os componentes do painel esquerdo para a tela. Mantenha o **[!UICONTROL Shift]** pressionado, ou mantenha pressionado o **[!UICONTROL Command]** (macOS) ou o **[!UICONTROL Ctrl]** (Windows) para selecionar e arrastar vários componentes de uma só vez.
   * **Botão de adição**: Select o ícone de adição ![Adicionar](/help/assets/icons/Add.svg) ao lado de qualquer componente no painel esquerdo para adicioná-lo à tela.
   * **[!UICONTROL Mostrar tudo]**: Select **[!UICONTROL Mostrar tudo]** na parte inferior da lista de componentes para abrir uma caixa de diálogo mostrando todos os componentes disponíveis. Marque a caixa de seleção ao lado de cada componente que você deseja adicionar e selecione **[!UICONTROL Adicionar selecionado]**. Quando um termo de pesquisa ou uma marca de filtro está ativa no painel à esquerda, o botão **[!UICONTROL Adicionar tudo]** também é exibido, permitindo adicionar todos os resultados filtrados de uma só vez.

   Considere o seguinte ao adicionar campos:

   * Alguns componentes são obrigatórios, não são compatíveis ou têm restrições nos feeds de dados. Para obter detalhes, consulte [Disponibilidade de componentes em feeds de dados](/help/components/exports/cja-data-feeds/df-components.md).

   * Quando você adiciona um componente que pertence a um campo de matriz XDM (por exemplo, um campo de proposta do Adobe Journey Optimizer) ou a um campo de mapa, uma caixa de diálogo solicita que você adicione outros componentes do mesmo subevento. Na saída do feed de dados, todos esses componentes aparecem em uma única coluna. Para obter mais informações, consulte [Componentes de subeventos em feeds de dados](/help/components/exports/cja-data-feeds/df-sub-event.md)

1. (Opcional) Reordene os componentes na tela arrastando-os. A ordem definida é preservada como a ordem das colunas no arquivo de feed de dados exportado.

1. (Opcional) Redimensione as colunas na tela de desenho arrastando a borda da coluna.

   As larguras de coluna são salvas em um cookie e persistem na próxima vez que você retornar a esse feed de dados no mesmo navegador.

1. (Opcional) Altere a ID de saída de um componente. A ID de saída é o nome da coluna na saída do feed de dados.

   Por padrão, a ID de saída é a ID do componente no snake_case. A alteração da ID de saída afeta somente esse feed de dados. Isso não altera a ID do componente na visualização de dados. Na visualização do esquema, o valor `id` é a ID de saída.

   As IDs de saída devem:

   * Ser exclusivos no feed de dados.
   * Contêm apenas letras, números e sublinhados (`_`). Espaços, pontos (`.`), hifens (`-`), barras (`/`) e outros caracteres especiais não são permitidos.
   * Comece com uma letra ou um sublinhado.
   * Ter 255 caracteres ou menos.

   IDs de saída não podem começar com `_cja`, que é reservado para uso do Adobe.

   Você pode alterar as IDs de saída uma por vez ou em massa:

   +++ Para alterar a ID de saída de um único componente

   1. Passe o mouse sobre um componente na tela e selecione o ícone de informações ![Informações](/help/assets/icons/InfoOutline.svg).

   1. Select o ícone de edição ![Editar](/help/assets/icons/Edit.svg) ao lado da ID e especifique uma nova ID de saída.

      <!--add screenshot-->

   +++

   +++ Para alterar várias IDs de saída de uma só vez

   1. Abaixo do painel **[!UICONTROL Visualização do esquema]**, selecione **[!UICONTROL IDs de saída para edição em massa]**.

   1. Select **[!UICONTROL Copie]** e cole o JSON em um editor de texto ou outra ferramenta.

   1. Atualize os valores `id`, que são as IDs de saída. Você não pode alterar nomes (`name`) ou tipos (`type` e `dataType`) de componentes.

   1. Cole o JSON editado de volta na caixa de diálogo, substituindo o JSON existente, e selecione **[!UICONTROL Validar]**.

   1. Revise o número de IDs alteradas, IDs inalteradas e erros. Se houver erros, selecione **[!UICONTROL Voltar]** para corrigi-los.

   1. Select **[!UICONTROL Aplicar alterações]**.

   <!--SME CHECK: How are JSON entries matched to components (order or name)? What happens if entries are reordered, removed, or added? Where are error details shown?-->

   +++

1. (Opcional) Use os painéis **[!UICONTROL Resumo do feed]** e **[!UICONTROL Visualização do esquema]** no lado direito da página para examinar sua estrutura de dados antes de continuar:

   * O **[!UICONTROL Resumo do feed]** mostra uma contagem ativa do total de componentes, colunas, dimensões e métricas que você adicionou.
   * A **[!UICONTROL visualização de esquema]** mostra uma representação JSON do esquema de feed de dados que é atualizado à medida que você adiciona ou reordena componentes.
   * O botão **[!UICONTROL Linhas de exemplo]** abre uma caixa de diálogo que mostra linhas de saída de exemplo para que você possa verificar se a estrutura parece correta. Essa caixa de diálogo mostra apenas dados de exemplo e não reflete seus dados reais.

   <!--add screenshot-->

1. Na guia [!UICONTROL **Entrega**], na seção [!UICONTROL **Agendamento**], escolha o tipo de feed que deseja criar (ativo ou preenchimento retroativo) e especifique a frequência, o atraso de processamento e outras opções de configuração:

   <!--add screenshot-->

   | Campo | Função |
   |---------|----------|
   | [!UICONTROL **Tipo de feed**] | O Select exibe o tipo de feed que você deseja criar:<ul><li>[!UICONTROL **Feed ao vivo**]: exporta dados atuais e futuros a cada hora para o feed por hora ou por dia para os feeds diários, dependendo da janela de frequência.</li><li>[!UICONTROL **Feed de preenchimento retroativo**]: exporta dados históricos. Ao usar um feed de preenchimento retroativo, os dados históricos são divididos em partes, com cada parte contendo dados de um dia inteiro, da meia-noite à meia-noite no fuso horário da visualização de dados. Os dados são agrupados por dia, não são entregues uma vez por dia. Os dados de preenchimento retroativo são entregues o mais rápido possível.</p></li></ul> |
   | [!UICONTROL **Data de início**] | A data em que o feed de dados começa. Para feeds ao vivo, isso deve ser hoje ou uma data futura. Para feeds de preenchimento retroativo, essa deve ser uma data passada na janela de retenção de dados da visualização de dados. A data de início é baseada no fuso horário da visualização de dados. |
   | [!UICONTROL **Data de expiração**] <br/>Disponível somente para feeds em tempo real | A data em que o feed de dados expira e não é mais executado. A data é baseada no fuso horário da visualização de dados. |
   | [!UICONTROL **Data final**]<br/> Disponível somente para feeds de preenchimento retroativo | A data em que o feed de dados termina. A data final não pode ser no futuro. A data é baseada no fuso horário da visualização de dados. |
   | [!UICONTROL **Frequência**]<br/> Disponível somente para feeds em tempo real | Select com que frequência o feed de dados deve ser enviado. Eventos com carimbos de data e hora que caem na janela de frequência são incluídos na entrega do feed de dados. <p>Select para incluir dados de uma hora ou de um dia.</p><ul><li>**Diariamente**: os feeds contêm dados de um dia inteiro, da meia-noite a meia-noite no fuso horário da visualização de dados.</li><li>**Por hora**: os feeds contêm dados de uma hora.</li></ul> <p>Cada delivery também usa uma janela de processamento contínua de 30 dias, que leva e inclui a janela de frequência, para qualificar segmentos, calcular sessões e persistir valores de dimensão. A janela de processamento e a configuração [!UICONTROL **Atraso de processamento**] podem afetar os eventos incluídos. Para obter mais informações, consulte [Entender a janela de processamento](#data-feed-processing-window) e [Entender o atraso de processamento](#data-feed-processing-delay).</p> |
   | [!UICONTROL **Atraso no processamento**] | O tempo que o Customer Journey Analytics aguarda antes de processar um arquivo de feed de dados. Todos os eventos recebidos com atraso durante o período de atraso do processamento são incluídos no feed de dados. <p>Escolha um atraso suficientemente longo para que os dados mais lentos da conexão terminem o processamento. Se o atraso for muito curto, os dados que ainda estão sendo processados não serão incluídos no arquivo de feed de dados.</p><p>O atraso mínimo de processamento é de 2 horas. O padrão depende de a conexão incluir conjuntos de dados do conector de origem do Analytics e se a compilação está habilitada. Alguns tipos de dados exigem um atraso mais longo. O atraso escolhido depende dos tipos de dados em sua conexão, como transmissão, lote, compilado, pesquisa ou dados de perfil.</p><p>Antes de configurar esta opção, veja os detalhes e os exemplos descritos na seção abaixo, [Entenda o atraso de processamento](#data-feed-processing-delay).</p> |
   | [!UICONTROL **Formato de compactação**] | Select o formato de compactação para os arquivos de saída do Parquet entregues ao destino da nuvem. Escolha entre os seguintes formatos:<ul><li>[!UICONTROL **Snappy**]: compactação e descompactação rápidas com tamanhos de arquivo moderados. Amplamente compatível com plataformas de dados modernas, como BigQuery, Snowflake e Apache Spark.</li><li>[!UICONTROL **GZip**]: amplamente compatível, inclusive com ferramentas que não oferecem suporte nativo ao Snappy. Recomendado se o pipeline downstream exigir um padrão de compactação amplamente reconhecido.</li><li>[!UICONTROL **Z Padrão (Zstd)**]: alta eficiência de compactação com descompactação rápida. Adequado se minimizar o tamanho do arquivo é uma prioridade e suas ferramentas suportam Zstd.</li></ul><p>Todos os formatos compactam os dados dentro de cada arquivo do Parquet, uma coluna de cada vez, de modo que o data warehouse ainda pode ler somente as colunas de que um query precisa.</p><p>Para obter informações sobre as vantagens do Parquet e como consultar ou carregar os arquivos após serem entregues, consulte [Trabalhar com arquivos Parquet em feeds de dados](/help/components/exports/cja-data-feeds/df-parquet.md).</p> |

1. Na guia [!UICONTROL **Entrega**], na seção [!UICONTROL **Destino**], configure o destino para onde deseja que os dados sejam enviados.

   >[!NOTE]
   >
   >Considere o seguinte ao configurar um destino de relatórios:
   >
   ><!--* Adobe recommends using a cloud account for your report destination. [Legacy FTP and SFTP accounts](/help/components/locations/configure-import-accounts.md) are available, but are not recommended.-->
   >* Todas as contas em nuvem configuradas anteriormente estão disponíveis para uso nos feeds de dados. Você pode configurar contas em nuvem no Gerenciador de locais, em [Componentes > Exportações > Contas de local](/help/components/exports/cloud-export-accounts.md).
   >
   >* As contas em nuvem estão associadas à sua conta de usuário do Customer Journey Analytics. Outros usuários não podem usar ou exibir contas na nuvem configuradas por você, a menos que você as disponibilize para todos os usuários da organização.
   >
   >* Você pode editar qualquer local que criar no Gerenciador de locais em [Componentes > Exportações > Locais](/help/components/exports/cloud-export-locations.md).

   Preencha os campos a seguir:

   | Campo | Função |
   |---------|----------|
   | [!UICONTROL **Exibir destinos para todos os usuários**] | Se você for um administrador do sistema, poderá habilitar essa opção para exibir destinos criados por todos os usuários em sua organização. Quando esta opção está desativada, somente os destinos que você criou são exibidos. |
   | [!UICONTROL **Conta**] | Realize uma das seguintes ações:<ul><li>**Usar uma conta existente:** Select no menu suspenso ao lado do campo **[!UICONTROL Conta]**. Ou comece digitando o nome da conta e selecione-o no menu suspenso. <p>As contas estão disponíveis somente se você as configurar ou se forem compartilhadas com uma organização da qual você faz parte.</p></li><li>**Crie uma nova conta:** Select **[!UICONTROL Adicionar conta]** no menu suspenso **[!UICONTROL Conta]**. Para obter informações sobre como configurar a conta, consulte [Configurar contas de exportação na nuvem](/help/components/exports/cloud-export-accounts.md).</li></ul> |
   | [!UICONTROL **Localização**] | Realize uma das seguintes ações:<ul><li>**Usar um local existente:** Select no menu suspenso ao lado do campo **[!UICONTROL Local]**. Ou comece digitando o nome do local e selecione-o no menu suspenso.</li><li>**Crie um novo local:** Select **[!UICONTROL Adicionar local]** no menu suspenso **[!UICONTROL Local]**. Para obter informações sobre como configurar o local, consulte [Configurar locais de exportação na nuvem](/help/components/exports/cloud-export-locations.md).</li></ul> |
   | [!UICONTROL **Substituir caminho ou nome de arquivo padrão**] | Habilite esta opção para substituir o caminho ou nome de arquivo padrão definido para o local selecionado. A substituição se aplica somente a esse feed de dados e determina para onde os arquivos do feed de dados são enviados.<p>Quando esta opção está habilitada, o campo [!UICONTROL **Caminho ou nome de arquivo**] é exibido.</p> |
   | [!UICONTROL **Caminho ou nome de arquivo**]<br/> Disponível somente quando [!UICONTROL **Substituir caminho ou nome de arquivo padrão**] está habilitado | Especifique um caminho ou nome de arquivo (ou ambos) para determinar para onde os arquivos são enviados no local selecionado. Para salvar arquivos na pasta de nível superior do local, especifique `/`.<p>Para feeds em tempo real, você pode usar qualquer uma das variáveis a seguir para tornar o caminho ou o nome do arquivo dinâmico:</p><ul><li>**{yyyy}**: ano civil de 4 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{yy}**: ano civil de 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{MM}**: mês de 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{dd}**: dia de 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{HH}**: hora com 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{mm}**: minutos de 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{ss}**: segundos de 2 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{fff}**: nanossegundos de 3 dígitos (diferencia maiúsculas de minúsculas)</li><li>**{instance_id}**: UUID da solicitação (instância)</li><li>**{export_id}**: Exportar (agendar) UUID</li><li>**{idx}**: Índice começa em 0 (incrementado para cada arquivo)</li><li>**{total}**: Número total de arquivos para todo o trabalho de transferência</li><li>**{completion_millis}**: Tempo de transferência em milissegundos</li></ul><p>Por exemplo, se você especificar `${yyyy}/${MM}/${dd}/my-feed-${instance_id}-${idx}`, um feed ao vivo entregue em 15 de janeiro de 2027 terá o seguinte caminho de arquivo e nome: `[prefix_folder_name]/2027/01/15/my-feed-[UUID]-1.parquet`</p> |
   | [!UICONTROL **Notificação de problemas, quando concluída e expirando**] | Especifique um ou mais endereços de email para os quais uma notificação deve ser enviada quando o feed de dados terminar, estiver expirando ou encontrar problemas. Separe vários endereços de email com vírgulas. |
   | [!UICONTROL **Habilitar manifesto**] | Escolha se deseja incluir um arquivo de manifesto em cada entrega do feed de dados. O arquivo de manifesto contém informações para cada arquivo incluído no feed de dados. |

1. Selecione **[!UICONTROL Salvar]**.

   O feed de dados é adicionado à guia [!UICONTROL Feeds de dados] da página [!UICONTROL Exportações]. Para obter informações sobre como editar, parar, pausar, ativar, marcar e arquivar feeds de dados, bem como exibir o histórico de trabalho, consulte [Gerenciar feeds de dados](/help/components/exports/cja-data-feeds/df-manage-feeds.md).

## Entender a janela de processamento {#data-feed-processing-window}

A **janela de processamento** é um período contínuo de 30 dias que antecede e inclui a janela de frequência (hora ou dia) selecionada. O Customer Journey Analytics usa os dados na janela de processamento para processar cada entrega de feed de dados. A janela de processamento é sempre de 30 dias e não pode ser alterada.

A janela de frequência determina quais eventos são incluídos no delivery. A janela de processamento fornece o contexto histórico necessário para classificar esses eventos corretamente, como quais segmentos eles se qualificam, a qual sessão pertencem e quais valores de dimensão persistem para eles.

A janela de processamento, junto com a janela de frequência, funciona de forma semelhante à janela de relatórios do Analysis Workspace. Entretanto, há [diferenças importantes](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window). Essas diferenças podem resultar em discrepâncias de dados entre os relatórios do Workspace e os deliveries do feed de dados.

Qualificação de segmento, cálculo de sessão, persistência de dimensão e transformações de campo derivadas são consideradas ao processar dados na janela de processamento:

### Qualificação de segmento

Quando um segmento é aplicado à definição do feed de dados, os dados na janela de processamento determinam quais eventos, sessões ou pessoas se qualificam para o segmento. A configuração de contêiner do segmento determina o escopo. (Os contêineres possíveis são: Pessoa, Sessão ou Evento. B2B inclui os seguintes contêineres adicionais: Conta global, Conta, Oportunidade, Grupo de compras.)

>[!BEGINSHADEBOX]

**Exemplo:**

Suponha que você queira criar um feed de dados para entender o comportamento dos usuários que fazem parte de uma campanha de marketing específica, Campanha B.

Para fazer isso, aplique um segmento ao feed de dados chamado _Usuários na Campanha B_, indicando que somente os eventos vinculados aos usuários neste segmento devem ser incluídos no feed de dados.

Nesse caso, os usuários são incluídos no feed de dados somente se atenderem **às duas** condições a seguir:

* O usuário tinha um evento com um carimbo de data e hora que está na janela de frequência do feed de dados (a hora ou o dia especificado do feed de dados).
* O usuário qualificado para o _segmento B_ da campanha **em algum momento na janela de processamento**.

  Por exemplo, um usuário que se qualificou para o segmento há 9 dias **está incluído** no feed de dados. Um usuário que se qualificou pela última vez há 45 dias **não foi incluído**, pois esse evento está fora da janela de processamento de 30 dias.

>[!ENDSHADEBOX]

### Cálculo de sessão

Os limites da sessão são calculados usando todos os eventos na janela de processamento, não apenas os eventos na janela de frequência. Uma sessão iniciada antes da janela de frequência ainda é reconhecida como a mesma sessão.

A ID da sessão é baseada na pessoa, na hora de início da sessão e nas configurações da sessão na visualização de dados. Uma sessão mantém a mesma ID de sessão em todos os deliveries, para que você possa ingressar em eventos de uma sessão que abrange vários deliveries por hora ou por dia.

Leve em consideração o seguinte ao trabalhar com sessões em feeds de dados:

* Se uma sessão foi iniciada antes da janela de processamento, seus eventos anteriores não estarão disponíveis, portanto, os valores da sessão podem ser diferentes do Analysis Workspace. Para obter mais informações, consulte [Entender as discrepâncias de dados entre os feeds de dados e o Analysis Workspace](/help/components/exports/cja-data-feeds/df-comparison-workspace.md).
* A alteração das configurações de sessão na visualização de dados altera as IDs de sessão. As IDs de sessão em deliveries posteriores não corresponderão às IDs de sessão em deliveries anteriores.

### Persistência do Dimension

Ao definir a persistência em uma dimensão, você também define uma expiração que determina por quanto tempo o item de dimensão persiste além do evento em que está definido.

A janela de processamento limita a persistência para cada configuração de expiração. Os valores definidos antes da janela de processamento não são considerados, exceto com a expiração de [!UICONTROL **Tempo personalizado**]:

* [!UICONTROL **Sessão**]: os valores persistem até o final da sessão. Se uma sessão tiver sido iniciada antes da janela de processamento, os valores definidos antes da janela de processamento não serão considerados.
* [!UICONTROL **Janela de relatório da pessoa**]: a janela de processamento de 30 dias é usada como expiração. Somente os valores definidos na janela de processamento persistem.
* [!UICONTROL **Tempo personalizado**]: os valores persistem para o tempo personalizado definido na dimensão. Se o tempo personalizado for maior que a janela de processamento de 30 dias, o feed de dados retroage antes do início da janela de processamento (até 90 dias ou até 13 meses no B2B edition) para que os valores de dimensão definidos antes da janela de processamento possam persistir para eventos no delivery.

  <!--FOLLOW-UP: Remove this note when the persistence back-end change (AN-495620) ships. Also remove the matching sentence in df-comparison-workspace.md (Dimension persistence bullet).-->

  >[!NOTE]
  >
  >Atualmente, as expirações de Tempo personalizado estão limitadas à janela de processamento de 30 dias. Se o tempo personalizado for superior a 30 dias, a janela de processamento será usada como a expiração, e os valores definidos antes da janela de processamento não serão considerados. Em breve, haverá suporte para horários personalizados que se estenderão além da janela de processamento.

* [!UICONTROL **Métrica**]: os valores persistem até que a métrica selecionada ocorra. Os valores definidos antes da janela de processamento não são considerados.

Para obter mais informações sobre como configurar a persistência em dimensões na visualização de dados, consulte [Configurações do componente de Persistência](/help/data-views/component-settings/persistence.md). Para obter informações sobre como a persistência nos feeds de dados difere do Analysis Workspace, consulte [Entender as discrepâncias de dados entre os feeds de dados e o Analysis Workspace](/help/components/exports/cja-data-feeds/df-comparison-workspace.md#processing-window).

>[!BEGINSHADEBOX]

**Exemplo:**

Suponha que, em seu feed de dados, você queira saber qual usuário de campanha de marketing viu originalmente antes de acessar seu site.

Para fazer isso, você define a persistência na dimensão Campanhas com Original como o modelo de alocação e [!UICONTROL **Janela de relatório de pessoas**] como a expiração.

Nesse caso, a campanha original é exibida na saída do feed de dados somente se os usuários atenderem **ambos** das seguintes condições:

* O usuário tinha um evento com um carimbo de data e hora que está na janela de frequência do feed de dados (a hora ou o dia especificado do feed de dados).

* O usuário se qualificou para a campanha original **em algum momento na janela de processamento**.

  Se o usuário se qualificou para a campanha original há 9 dias, a campanha original **é incluída** no feed de dados. Se o usuário se qualificou há 45 dias, a campanha original **não foi incluída**, pois está fora da janela de processamento de 30 dias.

>[!ENDSHADEBOX]

### Transformações de campo derivadas

Quaisquer funções de campo derivadas que referenciam contêineres usam a janela de processamento nas exportações do feed de dados. Quais recursos de data existem em campos derivados? <!--Not sure how this applies.-->

## Entender o atraso de processamento {#data-feed-processing-delay}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_datafeed_processing_delay"
>title="Atraso no processamento"
>abstract="A quantidade de tempo que o sistema aguarda antes de processar um arquivo de feed de dados. Quaisquer eventos atrasados que cheguem durante o período de atraso são incluídos no feed.<p>O atraso mínimo de processamento é de 2 horas, mas alguns tipos de dados exigem mais tempo. Escolha um atraso suficientemente longo para os dados mais lentos em sua conexão. Se o atraso de processamento for muito curto, alguns dados podem não ser incluídos no feed.</p>"

<!-- markdownlint-enable MD034 -->

### Como funciona o atraso de processamento

O atraso de processamento é o tempo que o Customer Journey Analytics aguarda antes de processar um arquivo de feed de dados. Todos os eventos recebidos com atraso durante o período de atraso do processamento são incluídos no feed de dados.

Atrasos de processamento são necessários por vários motivos, como para levar em conta a latência do pipeline, para dar às implementações móveis uma oportunidade para que os dispositivos offline fiquem online e enviem dados ou para acomodar os processos do lado do servidor de sua organização no gerenciamento de arquivos processados anteriormente.

O atraso mínimo de processamento é de 2 horas, mas alguns tipos de dados exigem um atraso maior.

>[!BEGINSHADEBOX]

**Exemplo:**

Suponha que um feed de dados por hora inclua dados de 13h às 14h e o atraso de processamento seja de 2 horas. O processamento desse arquivo de feed de dados começa às 16h e inclui todos os dados que chegaram antes do início do processamento.

>[!ENDSHADEBOX]

### Escolha um atraso de processamento com base em seus dados

Tipos diferentes de dados levam períodos variáveis para serem disponibilizados no Customer Journey Analytics. Os dados passam por duas fases de processamento, e o tempo de cada fase soma-se ao total.

Escolha um atraso de processamento que seja longo o suficiente para que os dados mais lentos em sua conexão concluam ambas as fases. Se o atraso for muito curto, os dados que ainda estão sendo processados não serão incluídos no arquivo de feed de dados.

Ao criar um feed de dados, o atraso de processamento assume como padrão um valor recomendado com base nos conjuntos de dados em sua conexão. O atraso básico é de 2 horas. A inclusão de um conjunto de dados do conector de origem do Analytics adiciona 2 horas, e ativar a compilação para qualquer conjunto de dados adiciona 4 horas:

| Conjuntos de dados em sua conexão | Atraso de processamento padrão |
|---|---|
| Pelo menos um conjunto de dados do conector de origem do Analytics e um conjunto de dados compilado | 8 horas |
| Pelo menos um conjunto de dados compilado e nenhum conjunto de dados do conector de origem do Analytics | 6 horas |
| Pelo menos um conjunto de dados do conector de origem do Analytics e nenhum conjunto de dados compilado | 4 horas |
| Nenhum conjunto de dados compilado e nenhum conjunto de dados do conector de origem do Analytics | 2 horas |

Você pode escolher um atraso mais curto, até o mínimo de 2 horas, mas um aviso será exibido porque alguns dados podem não ser incluídos no feed de dados.

#### Fase 1: os dados chegam ao data lake da Experience Platform

Os tempos de chegada variam de acordo com o tipo de dados que você está coletando. Escolha um atraso que acomode o tipo de dados que você está coletando.

* **Conjuntos de dados de evento da Edge Network ou assimilação de streaming**: os dados normalmente chegam ao data lake em 60 minutos (consulte [Latências](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de dados do conector de origem do Analytics**: os dados normalmente chegam ao data lake em 2,25 horas (consulte [Latências](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de dados de outros conectores de origem**: a latência varia de acordo com o conector de origem e quando os lotes são enviados. O processamento de upstream no Experience Platform, como o Preparo de dados, pode adicionar mais tempo.

* **Conjuntos de dados de pesquisa**: o tempo para que os dados cheguem ao data lake depende da frequência com que os dados são carregados. Os dados de pesquisa normalmente são carregados como uma cópia completa de um banco de dados, no qual apenas uma pequena porcentagem de registros foi alterada. Faça upload de dados de pesquisa em lotes menores para reduzir o tempo de processamento.

  Em geral, pequenos uploads são processados dentro do atraso mínimo.

  Uploads grandes (por exemplo, um upload semanal de milhões de registros) são processados com prioridade mais baixa e podem levar de 3 a 4 horas a mais. No caso de uploads grandes, os dados do evento não são atrasados, mas os valores de pesquisa podem não refletir as atualizações mais recentes.

* **Conjuntos de dados de perfil**: o tempo para que os dados cheguem ao data lake depende da frequência com que os dados são carregados. Normalmente, os dados do perfil são assimilados em lotes grandes, como um instantâneo diário da tabela de perfil completa. Faça upload dos dados do perfil em lotes menores para reduzir o tempo de processamento.

  Em geral, pequenos uploads são processados dentro do atraso mínimo.

  Uploads grandes (por exemplo, um upload semanal de milhões de registros) são processados com prioridade mais baixa e podem levar de 3 a 4 horas a mais. No caso de uploads grandes, os dados do evento não são atrasados, mas os valores de perfil podem não refletir as atualizações mais recentes.

#### Fase 2: os dados são assimilados do data lake na Customer Journey Analytics

Os tempos de assimilação de dados variam dependendo se a compilação do conjunto de dados está ativada.

* **Conjuntos de dados não compilados**: isso pode levar até 90 minutos (consulte [Latências](/help/technotes/guardrails.md#latencies)).

* **Conjuntos de dados compilados**: a compilação pode adicionar até 4 horas além dos 90 minutos que leva para conjuntos de dados não compilados (consulte [Latências](/help/technotes/guardrails.md#latencies)). Os dados atualizados por uma repetição de compilação geralmente não são incluídos em arquivos de feed de dados que já foram processados.

>[!BEGINSHADEBOX]

**Exemplo:**

Se sua conexão incluir vários tipos de dados, escolha um atraso que acomode os dados mais lentos. No exemplo abaixo, são aproximadamente 8 horas.

A costura pode adicionar até 4 horas para assimilação no Customer Journey Analytics. Para considerar isso, adicione 4 horas ao atraso para quaisquer dados unificados.

| Fonte de dados | Fase 1: Chegada no data lake | Fase 2: Assimilação na Customer Journey Analytics | Total |
| --- | --- | --- | --- |
| Edge Network ou assimilação por transmissão | 60 minutos | 90 minutos <p>Sem compilação</p> | 2,5 horas |
| Conector de origem do Analytics | 2,25 horas | 90 minutos + 4 horas para compilação <p>Com a compilação</p> | 7,75 horas |

>[!ENDSHADEBOX]


