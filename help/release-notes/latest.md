---
title: Notas de versão atuais do Customer Journey Analytics
description: Veja as notas de versão mais recentes do Customer Journey Analytics, incluindo novos recursos, problemas corrigidos e versões adiadas do período atual.
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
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
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# Notas de versão atuais do Customer Journey Analytics (outubro a dezembro de 2026)

**Última atualização**: 11 de dezembro de 2026

Essas notas de versão abrangem o período de outubro a dezembro de 2026. As versões do Adobe Customer Journey Analytics operam em um [modelo de entrega contínua](releases.md) que permite uma abordagem escalável e em fases para a implantação de recursos. Sendo assim, essas notas de versão são atualizadas várias vezes por mês. Verifique-as regularmente.

## Recursos novos ou atualizados

| Recurso e descrição | [Início da implantação](releases.md) | [Disponibilidade geral](releases.md) |
| -----------|-----------|-----------|
| **Permissão somente leitura para o servidor MCP do Customer Journey Analytics**<br/> Os administradores agora podem conceder aos usuários acesso somente leitura ao servidor MCP do Customer Journey Analytics. O novo item de permissão [!UICONTROL Acesso Somente Leitura do MCP] dá aos usuários acesso a todas as ferramentas somente leitura, sem permitir que eles criem projetos, segmentos ou métricas calculadas.<p>O item de permissão existente [!UICONTROL Acesso ao MCP] foi renomeado para [!UICONTROL Acesso Completo ao MCP]. Os usuários com essa permissão mantêm acesso a todas as ferramentas, incluindo ferramentas que criam, alteram ou excluem componentes.</p><p>Para obter mais informações, consulte [Configurar permissões](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) na documentação do servidor MCP do Customer Journey Analytics.</p> | | 6 de outubro de 2026 |
| **Analisar as experiências de clientes do LLM no Analysis Workspace com Insights de Conversa**<br/> A Customer Journey Analytics agora traz dados de chat não estruturados para o Analysis Workspace, permitindo que você relate as experiências de compra e navegação viabilizadas pelo LLM que ocorrem em suas propriedades.<p>Com esse recurso, você pode:</p><ul><li>Colete prompts, respostas e metadados de agentes de agentes de conversação (agentes personalizados da sua organização ou Adobe Brand Concierge) por meio do Web SDK.</li><li>Analise a intenção, o tom e o sentimento para que você possa entender o que os clientes estão perguntando, como seu agente responde e como seus clientes se sentem sobre as interações deles.</li><li>Analise em escala usando seu esquema, conjuntos de dados e visualizações de dados existentes e, em seguida, visualize os insights no Analysis Workspace.</li><li>Conecte conversas aos resultados vinculando as interações do agente às jornadas mais amplas do cliente para que você possa medir o impacto real na conversão, no engajamento e muito mais.</li></ul><p>Anteriormente, as experiências acionadas por LLM eram difíceis de medir e quase impossíveis de se conectar às jornadas existentes do cliente.</p><p>Para obter mais informações, consulte [Insights de conversa](/help/conversation-insights/overview.md).</p> | 29 de outubro de 2026<p>(Planejado originalmente para 22 de setembro de 2026)</p> | A ser determinado |
| **Integração com o Adobe Brand Visibility**<br/> Conecte o Adobe Brand Visibility aos dados do Customer Journey Analytics de sua organização para que você possa medir como a descoberta orientada por IA se traduz em envolvimento real com o site e em resultados comerciais.<p>Para obter mais informações, consulte [integração com o Adobe Brand Visibility](/help/integrations/bv/bv.md).</p> | | 8 de outubro de 2026 |
| **Tela de Jornada: Comparar porcentagens**<br/> Ao comparar uma jornada com um período anterior, você pode habilitar a nova opção [!UICONTROL Comparar porcentagens] para mostrar a alteração nos pontos percentuais para cada nó, seta e fallout. Isso é útil ao comparar taxas, como retenção entre nós ou fallout, pois a comparação permanece precisa mesmo quando o número de pessoas na jornada é diferente entre os intervalos de datas.<p>Para obter mais informações, consulte &quot;Comparar porcentagens&quot; em [Configurar uma visualização da tela de Jornada](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | 19 de outubro de 2026 |
| **Rótulos de legenda concisos em visualizações**<br/> Agora é possível encurtar os rótulos de legenda de visualização, permitindo que você os diferencie rapidamente. A configuração [!UICONTROL Rótulos concisos] se concentra, de forma inteligente, nas informações que diferenciam um rótulo de outro, removendo métricas, segmentos, itens de dimensão ou nomes de intervalo de datas compartilhados por cada rótulo.<p>Sem rótulos concisos, cada rótulo de legenda repete os nomes compartilhados, o que pode resultar em rótulos longos cujas diferenças são visíveis apenas ao passar o mouse.</p><p>Por padrão, os rótulos concisos estão desativados e estão disponíveis para visualizações de área, barra, combinação, rosca, histograma, barra horizontal, linha e Venn, incluindo versões empilhadas.</p><p>Para obter mais informações, consulte [Rótulos concisos](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | 29 de outubro de 2026 |
| **Gerar automaticamente descrições de componentes e projetos** <br/>Agora você pode gerar automaticamente descrições de dimensões, métricas, métricas calculadas, segmentos e intervalos de datas. Isso permite que os usuários do Workspace entendam quais componentes usar, especialmente em organizações com grandes bibliotecas de componentes. <p>Você pode gerar uma descrição para um único componente ou gerar descrições para muitos componentes ao mesmo tempo. Para obter mais informações, consulte [Gerar descrições automaticamente](/help/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Você também pode gerar descrições para projetos Workspace quando [salvar um projeto](/help/analysis-workspace/build-workspace-project/save-projects.md) ou a partir de [Informações e configurações do projeto](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | 29 de outubro de 2026 | 18 de novembro de 2026 |
| **CX Enterprise Coworker: faça perguntas sobre seu conteúdo** <br/>Agora você pode usar o Chat do Colaborador para obter respostas precisas sobre seu conteúdo do Content Analytics. Faça uma pergunta específica, como &quot;Quais imagens geraram mais receita no último trimestre?&quot;, ou geral, como &quot;Qual tipo de conteúdo devo priorizar?&quot;. O colaborador entende como os dados do Content Analytics são estruturados e aplica as regras de relatório que um analista experiente aplicaria, para que profissionais de marketing e outros usuários empresariais obtenham resultados confiáveis sem um profundo conhecimento sobre o Content Analytics.<p>Para obter mais informações, consulte [Fazer perguntas sobre seu conteúdo com o Chat do Colaborador](https://experienceleague.adobe.com/pt-br/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions).</p> | 14 de outubro de 2026 | 3 de novembro de 2026 |
| **Experiência no produto para o Colaborador**<br/> O Colaborador agora está disponível em um painel de chat no Analysis Workspace. O Colaborador usa o projeto aberto como contexto, para que você possa fazer perguntas sobre a análise sem explicar o que o projeto contém.<p>Usando a experiência no produto para o Colaborador, você pode:</p><ul><li>Resuma o projeto aberto, encontre insights e execute a análise de causa raiz.</li><li>Crie e edite o projeto com prompts em linguagem natural. Por exemplo, você pode adicionar painéis e tabelas, analisar dados, alterar tipos de visualização e intervalos de datas e criar segmentos.</li></ul><p>Para obter mais informações, consulte [Usar a experiência no produto para o Colaborador](/help/analysis-workspace/coworker.md).</p> | 29 de outubro de 2026 | 7 de dezembro de 2026 |
| **API do Customer Journey Analytics: relatórios de tendências de data avançados**<br/> Um novo guia descreve recursos avançados de relatórios de tendências de data, incluindo comparações de intervalo de datas e adição de segmentos.<p>Para obter mais informações, consulte [Relatórios de tendências de data avançados](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced) na documentação da API do Customer Journey Analytics.</p> | | 1 de novembro de 2026 |



### Correções no Customer Journey Analytics

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057
**Componentes**:
**Conexões**: AN-511812, AN-510612
**Content Analytics**: AN-497715
**Análise guiada**: AN-504083, AN-504730
**Exportações**: AN-508165, AN-505906, AN-501209, AN-509041, AN-502746, AN-495079, AN-493500, AN-498685, AN-513644, AN-497063
**Visualizações de dados**: AN-511664, AN-506759, AN-505157, AN-501126, AN-503546, AN-504076, AN-504527, AN-497685, AN-497088, AN-496558, AN-460972, AN-442279, AN-517985
**Assimilação de dados**: AN-506709, AN-504179, AN-503622, AN-504626, AN-504563, AN-502231, AN-500536, AN-498557, AN-496372, AN-499561, AN-499778, AN-490474, AN-494240, AN-492237, AN-494263, AN-498784, AN-512235, AN-512119, AN-499061, AN-491239, AN-513388, AN-509825
**Implementação**:
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Relatórios**: AN-507802, AN-506816, AN-508473, AN-508011, AN-502941, AN-501642, AN-501548, AN-505577, AN-501963, AN-501894, AN-501767, AN-497724, AN-499212, AN-495639, AN-499369, AN-496254, AN-501809, AN-494375, AN-512476, AN-498854, AN-496975, AN-462471, AN-463210, AN-511755
**Segmentação**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078, AN-465305
**Relatórios agendados**: AN-512029, AN-509009, AN-498635, AN-494373, AN-493900
**Métricas e dimensões compartilhadas**: AN-503177, AN-496649, AN-512578
**Análise de público-alvo**: AN-503070, AN-502214, AN-498642, AN-430065
**Outros**: AN-458463

## Recursos adiados

| Recurso e descrição | [Início da implantação](releases.md) | [Disponibilidade geral](releases.md) |
| -----------|-----------|-----------|
| **Relatórios de população total**<br/> Agora é possível analisar e relatar entidades definidas em conjuntos de dados de perfil e pesquisa existentes em uma conexão do Customer Journey Analytics. Essa análise e esses relatórios vão além das séries de eventos com base no tempo de conjuntos de dados de eventos. <p>Essa capacidade permite novas classes de consultas, métricas e definições de público-alvo que refletem o escopo completo de uma base de clientes empresariais.</p><p>(Link para a documentação a seguir).</p> | | A ser determinado<p>(Planejado originalmente para 22 de setembro de 2026)</p> |
| **Serviços de streaming de mídia: suporte a dados de programação** <br/>Agora você pode fazer upload de dados de programação de conteúdos ao vivo anteriores em streaming para rastrear o público-alvo de forma mais fácil e precisa.<p>Veja a seguir exemplos de conteúdo ao vivo compatível com o upload de dados agendado:</p><ul><li>Plataformas FAST (Free Ad-Supported TV)</li><li>Transmissões locais</li><li>Esportes ao vivo</li></ul><p>O upload de dados de programação permite acompanhar os dados de de número de visualizadores de programas individuais que foram executados durante o período designado no arquivo de upload. É possível até coletar dados do número de visualizadores para tópicos ou segmentos de programa específicos.</p><p>Esses recursos estão disponíveis independentemente de como você implementou a coleta de mídias de transmissão.</p><p>Anteriormente, era difícil vincular com precisão uma determinada sessão a programas específicos ao analisar o conteúdo ao vivo e não era possível vincular uma determinada sessão a tópicos ou segmentos de programa individuais.</p><p>Para obter mais informações, consulte [Carregar dados de agendamento para rastrear o conteúdo ao vivo](https://experienceleague.adobe.com/pt-br/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | 29 de outubro de 2025 | A ser determinado<p>(Planejado originalmente para 29 de outubro de 2025)</p> |

>[!MORELIKETHIS]
>
>* [Notas de versão anteriores do Customer Journey Analytics para 2026](/help/release-notes/2026.md)
>* [Notas de versão do Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=pt-BR)
>* [Notas de versão da Coleção de mídia de streaming](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=pt-BR)
>* [notas de versão do CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=pt-BR)
>* [Atualizações na documentação do Customer Journey Analytics](/help/release-notes/doc-changes.md)
