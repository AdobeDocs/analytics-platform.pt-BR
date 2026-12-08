---
title: Relatórios de dados do Marketo Engage
description: Saiba como criar relatórios sobre dados do Marketo Engage no Customer Journey Analytics
solution: Customer Journey Analytics
feature: Use Cases
exl-id: ef8a2d08-848b-4072-b400-7b24955a085b
role: Admin
TQID: 'https://experienceleague.adobe.com/UXeVx5LF0ww0guz-62swqmGapSfjiTduYjojcZqqIYQ'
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
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: f2ef16dc-055a-4bb7-baa5-7039653f3966
    internal-label: Report Builder
  - id: bf2b169f-d8b2-488a-97b9-f3bc9532e35c
    internal-label: Use cases
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9d4f64103cb8a270fd34e2ff4b55806b83fb3215
workflow-type: tm+mt
source-wordcount: '1497'
ht-degree: 7%
---
# Relatórios de dados do Marketo Engage

Para fornecer análises e soluções de relatórios valiosas para profissionais de marketing B2B, aproveite os conjuntos de dados disponíveis do Marketo Engage no Experience Platform. Em seguida, relate esses conjuntos de dados na Customer Journey Analytics.

Esteja ciente que:

* Os relatórios do Marketo Engage são melhores para medir e otimizar programas de marketing diretamente no Marketo e são rápidos, prescritivos e fáceis de usar pelo profissional de marketing.
* A Customer Journey Analytics fornece uma solução de análise personalizável muito mais ampla para jornadas de clientes que abrangem vários canais, produtos e unidades de negócios, incluindo, mas não se limitando a, dados da Marketo.

Consulte [comparação de relatórios](#reporting-comparison) para obter mais detalhes.

>[!NOTE]
>
>Considere o [Customer Journey Analytics B2B edition](/help/getting-started/cja-b2b-edition.md) para obter muito mais valor dos dados do Marketo Engage. Você pode combinar conjuntos de dados do Marketo Engage com conjuntos de dados de conta e pesquisa. E relatar o nível da conta e da oportunidade no Customer Journey Analytics B2B edition.
>


Para criar relatórios sobre dados do Marketo Engage no Customer Journey Analytics, siga estas etapas:

+++Estratégia da Select ID

Se quiser assimilar dados de atividade do Marketo na Customer Journey Analytics, é necessário selecionar uma estratégia de ID apropriada para garantir que os dados do Marketo possam ser vinculados aos dados do Customer Journey Analytics.

Os dados do Marketo não contêm nativamente uma ECID, mas o campo ECID pode ser adicionado como um campo personalizado coletado com a biblioteca `munchkin.js`. Essa adição cria um identificador compartilhado entre o Marketo e os dados existentes da Web do Customer Journey Analytics.

Para vincular dados do Marketo e do Customer Journey Analytics, use a [compilação baseada em gráfico](/help/stitching/gbs.md) nos conjuntos de dados relevantes. Você pode usar várias IDs disponíveis, com base na sua implementação:

* ECID, fornecida pelo serviço de identidade da Experience Platform
* Email
* Munchkin ID, fornecida pela Marketo Engage
* ID do Revendedor
* Dunn &amp; Bradstreet Duns\#
* ID do Demandbase
* (potencialmente outros)

A compilação em gráfico ajuda das seguintes maneiras:

* Mantém uma ID persistente em eventos da Web.
* Usa o gráfico de identidade para resolver identidades conhecidas (como email) quando possível.
* Se não houver correspondência determinística, a compilação baseada em gráfico voltará para a ID persistente, em vez de descartar o evento.

A compilação em gráfico é uma solução viável para vincular dados do Marketo e do Customer Journey Analytics porque:

* Os dados do evento da Web têm uma ID persistente em cada linha (por exemplo, ECID).
* Os dados do Marketo têm IDs confiáveis nos dados com Munchkin ID, ECID e email.
* A compilação baseada em gráfico liga deterministicamente a ECID à Munchkin ID, ao email ou a qualquer outra ID disponível nos dados do Marketo.
* A compilação baseada em gráfico usa as regras de vinculação e os namespaces do Gráfico de identidade configurados explicitamente.

Para verificar essa estratégia de ID, execute um piloto controlado de compilação baseada em gráfico.

1. Adicione a ECID como um campo personalizado no Marketo e adicione o campo personalizado ao código do JavaScript do lado do cliente munchkin.js para coleta de dados do Marketo Engage.
1. Configure uma conexão temporária de Jornada ao cliente que inclua pelo menos um conjunto de dados do Marketo e um conjunto de dados de evento da Web.
1. Defina um intervalo estreito de dados para importar uma quantidade limitada, mas representável, de dados.
1. Verifique a compilação por meio da configuração de uma visualização de dados e relatórios no Workspace. Consulte as etapas abaixo para obter mais informações.

Para fornecer um comportamento mais estável de assimilação de dados e gerenciamento de identidade, consulte [Migrar mapeamento ECID do conjunto de dados Pessoa para o conjunto de dados Atividade](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sources/connectors/adobe-applications/marketo/migration){target="_blank"} na documentação do Experience Platform.

+++

+++Mapear campos de dados de origem do Marketo para seus destinos XDM

Mapeie os objetos [Pessoas](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) e [Atividades](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sources/connectors/adobe-applications/mapping/marketo) aos respectivos campos de público-alvo do esquema XDM.

+++

+++Assimilar dados do Marketo na Adobe Experience Platform

Use o [conector do Marketo Engage](https://experienceleague.adobe.com/pt-br/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo) para trazer dados do Marketo para o Experience Platform e manter esses dados atualizados usando os aplicativos do Experience Platform.

+++

+++ Configurar uma conexão com esse conjunto de dados no Customer Journey Analytics

Para criar relatórios sobre conjuntos de dados do Experience Platform, primeiro é necessário estabelecer uma conexão entre os conjuntos de dados na Experience Platform e no Customer Journey Analytics. Consulte [Criar ou editar uma conexão](https://experienceleague.adobe.com/pt-br/docs/analytics-platform/using/cja-connections/create-connection).

+++


+++Criar uma ou mais visualizações de dados

Uma [visualização de dados](/help/data-views/data-views.md) é um container específico do Customer Journey Analytics que permite determinar como interpretar dados de uma conexão. Especifica todas as dimensões e métricas disponíveis no Analysis Workspace, incluindo métricas e dimensões específicas do Marketo. Também especifica a partir de quais colunas essas dimensões e métricas obtêm os dados. As visualizações de dados são definidas para preparar relatórios no Analysis Workspace.

+++ 

+++Relatório no Analysis Workspace

Um caso de uso a ser explorado é: quantas visitas de páginas da Web por clientes potenciais você teve em abril-junho de 2020?

1. Abrir [Espaço de trabalho do Analytics](/help/analysis-workspace/home.md) e criar um novo projeto.
Clientes com CDP B2B/B2P podem realizar análise no estilo B2C no Customer Journey Analytics. Os objetos B2B ainda não estão disponíveis.

1. Crie um [segmento](/help/components/segments/seg-create.md) para exibições de página da Web da seguinte maneira - Tipo de evento = web.webpagedetails.pageViews :

   ![Janela Definição mostrando o Tipo de Evento e Evento](../assets/marketo-filter.png)

1. Puxe o segmento criado para a tabela de forma livre - Exibições de página da Web e obtenha o intervalo de datas Mês. Esta ação fornece as visitas à página da Web por clientes potenciais a cada mês:

   ![Tabela de forma livre mostrando eventos por mês.](../assets/marketo-freeform.png)

1. Ou obtém as seguintes dimensões: Chave de pessoa ou endereço de email de trabalho. Esta ação fornece as visitas à página da Web por cada lead:

   ![Tabela de forma livre mostrando Eventos e workEmail.Address e Exibições de Página da Web.](../assets/marketo-freeform2.png)

Os dados do Marketo Engage no Customer Journey Analytics podem diferir dos relatórios no Marketo Engage.

+++


## Comparação de relatórios

A comparação a seguir entre os relatórios no Customer Journey Analytics e no Marketo Engage detalha algumas diferenças importantes nos recursos de análise, flexibilidade, fontes verdadeiras e casos de uso.

### Customer Journey Analytics

O Customer Journey Analytics é uma ferramenta de análise avançada entre canais criada no Adobe Experience Platform. O Customer Journey Analytics foi projetado para equipes corporativas que precisam de relatórios avançados, flexíveis e personalizáveis em fontes de dados digitais e offline.

#### Principais recursos

* **Fontes de dados**: podem combinar vários conjuntos de dados (Web, CRM, email, call center, offline, Marketo etc.) para relatórios de 360° do jornada do cliente.
* **Análise de autoatendimento**: arraste e solte o espaço de trabalho com painéis e visualizações personalizáveis e altamente interativos.
* **Atribuição avançada**: oferece suporte a modelos de atribuição complexos, multitoque e personalizados em todos os dados conectados, não apenas em programas de marketing.
* **Análise de público-alvo e definição de caminho**: análise profunda de segmentação, coorte e definição de caminho em jornadas do comprador.
* **Insights acionáveis**: habilita a orquestração orientada por dados (por exemplo, envie insights de volta para mecanismos de marketing ou personalização).
* **Escala corporativa**: adequada para organizações que precisam de governança corporativa, várias marcas e grande volume de dados.

#### Casos de uso típicos do Customer Journey Analytics

* Mapeamento avançado de jornadas do cliente em vários canais e pontos de contato.
* Segmentação e combinação complexas de dados online e offline.
* Painéis de KPI personalizados para relatórios operacionais e de nível executivo.
* Modelagem de atribuição (além do digital ou de email).


### Marketo Engage

O Marketo Engage oferece relatórios no aplicativo com foco nos KPIs de automação de marketing, na medição de programas e campanhas e na análise de impacto de marketing. Todos esses relatórios estão diretamente vinculados à atividade no Marketo.

#### Principais recursos

* **Análise de marketing nativa**: relatórios padrão para email, páginas de aterrissagem, campanhas, clientes potenciais, oportunidades, pipeline e atribuição de receita (primeiro, último, multitoque).
* **Análise avançada de BI (complemento)**: arraste e solte, aponte e clique no criador de relatórios personalizado para analisar dados de programa/conta/cliente potencial (consulte Visão geral recente da Análise avançada de BI).
* **Painéis pré-criados**: para desempenho da campanha, eficácia do canal, contribuição de pipeline/receita.
* **Análise de programa e canal**: atribuição e ROI específicos para jornadas gerenciadas pela Marketo.
* **Centrado em marketing**: concentrado nos usuários que precisam de transparência no funnel de marketing: estatísticas de email, formulários, campanhas inteligentes e impacto na receita.


#### Casos de uso típicos do Marketo Engage

* Acompanhe e otimize o desempenho de e-mail, programa e campanha.
* Atribuir leads e pipeline às táticas de marketing.
* Monitorar tendências de engajamento e pontuar leads.
* Compartilhe insights com equipes de vendas/marketing sem recursos de engenharia de dados.
* Acesse relatórios prontos para uso e de fácil uso pelos profissionais de marketing.


Consulte abaixo uma tabela de comparação rápida sobre os recursos de relatórios entre o Marketo Engage e o Customer Journey Analytics:

| Recurso | Marketo Engage | Customer Journey Analytics |
|---|---|---|
| **Foco principal** | Relatórios centrados em campanhas e programas de marketing. | Jornada holística, omnicanal e análise e relatórios comportamentais. |
| **Fontes de dados** | Dados gerados no e por meio do Marketo Engage. | Combina dados de qualquer dado habilitado para Experience Platform, incluindo Marketo, site, aplicativo móvel, canais offline e muito mais. |
| **Atribuição** | Atribuição única e multitoque em dados do Marketo. | Atribuição personalizada entre canais em quaisquer dados disponíveis na solução. |
| **Flexibilidade e relatórios personalizados** | BI avançado (complemento) para aprofundamento de programas e contas. | Altamente flexível na forma como você cria espaços de trabalho, painéis ou relatórios personalizados usando todos os dados disponíveis. |
| **Análise de público-alvo** | Filtrar e segmentar listas de programas, engajamento e listas inteligentes. | Visualizações avançadas de persona e jornada, definição de caminho do público e análise de sobreposição de segmentos. |
| **Usuários pretendidos** | Profissionais de marketing, operadores de marketing, funcionários de geração de demanda, gerentes de receita. | Analistas, cientistas de dados, estrategistas de marketing, profissionais de experiência do cliente. |
| **Desduplicação de métrica** | Para relatórios de desempenho de email, as métricas são desduplicadas automaticamente pela id do lead, id da campanha e id de ativo de email. Se vários emails forem criados do mesmo ativo de email forem enviados para o mesmo lead do mesmo programa, esses emails serão contados apenas como um. | Sem filtros e métricas adicionais aplicados, os dados de relatório de email são relatados como uma contagem total do desempenho do email sem [desduplicação de métrica](/help/data-views/component-settings/metric-deduplication.md). |

{style="table-layout:fixed"}
