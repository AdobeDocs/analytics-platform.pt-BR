---
title: Segmentação em feeds de dados
description: Saiba como aplicar segmentos aos feeds de dados do Customer Journey Analytics e como os intervalos de datas e a janela de processamento de 30 dias afetam a qualificação de segmentos.
keywords: sequência de cliques;feed de dados;feed de dados;segmentação;segmentos;intervalo de datas
feature: Components
hide: true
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
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# Segmentação em feeds de dados

{{release-limited-testing}}

Os feeds de dados no Customer Journey Analytics são compatíveis com a segmentação, permitindo filtrar quais linhas são incluídas em cada entrega de feed. Você pode aplicar segmentos no nível de visualização de dados, no nível de feed ou em ambos.

## Onde os segmentos são aplicados

Você pode aplicar segmentos a um feed de dados em dois lugares:

- **Visualização de dados**: um segmento configurado na visualização de dados que se aplica a todos os feeds que usam essa visualização de dados.
- **Feed de dados**: um segmento aplicado diretamente a um feed individual, além de qualquer segmento de visualização de dados.

Quando ambos são configurados, o Customer Journey Analytics os combina — somente as linhas que satisfazem ambos os segmentos são incluídas na saída do feed.

## Segmentos que incluem um intervalo de datas

Você pode usar segmentos que incluem intervalos de datas em um feed de dados. No entanto, cada delivery sempre contém os eventos na janela de frequência do feed (uma única hora ou dia). Se um segmento contiver um intervalo de datas, ele filtrará as linhas na janela de frequência sem alterar ou expandir a própria janela.

Isso é diferente do Analysis Workspace, onde a aplicação de um segmento que inclui um intervalo de datas altera a janela de relatório ativa para corresponder ao intervalo de datas do segmento.

## Qualificação do segmento e a janela de processamento

Para segmentos que usam um contêiner Pessoa ou Sessão, a qualificação é determinada pelos eventos na janela de processamento, não apenas pela janela de frequência. A janela de processamento é um período contínuo de 30 dias que inclui a janela de frequência. Isso não pode ser alterado. Eventos anteriores à janela de processamento não são considerados.

A configuração do contêiner determina o escopo:

- **Contêiner de eventos**: somente eventos que correspondem aos critérios de segmento na janela de frequência são incluídos.
- **Contêiner de sessão**: todos os eventos em sessões qualificadas na janela de frequência são incluídos, onde a qualificação de sessão é avaliada na janela de processamento.
- **Contêiner de pessoa**: todos os eventos na janela de frequência são incluídos para qualquer pessoa que se qualifique durante a janela de processamento.

Para obter mais informações sobre a janela de processamento e como ela afeta a qualificação de segmento, consulte [Entender a janela de processamento](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window).

