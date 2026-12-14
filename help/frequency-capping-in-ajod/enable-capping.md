---
title: Habilitar o limite de frequência para uma campanha do AJO
description: O limite de frequência no Adobe Journey Optimizer é aplicado no nível de oferta individual e depende da captura de eventos de impressão e de clique da oferta. Isso requer o rastreamento dos eventos decisioning.propositionDisplay e decisioning.propositionInteract usando o SDK da web da Adobe e o mapeamento deles para um esquema atualizado de Evento de experiência XDM na Adobe Experience Platform.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '230'
ht-degree: 100%
---
# Habilitar o limite de frequência para uma campanha do AJO

Para aplicar o limite de frequência às ofertas, conclua as seguintes etapas:

## Atualize o esquema do evento

* Atualize o esquema de evento existente adicionando o grupo de campos como mostrado
* ![event-schema](assets/schema.png)

## Atualize o limite de frequência da oferta


* ![oferta](assets/offer-capping.png)

## Adicione o token de rastreamento à oferta

Edite a política de decisão usada na campanha adicionando uma oferta substituta
![substituição](assets/fallback.png)

O trackingToken e o ItemID podem ser adicionados clicando no ícone da política de decisão na navegação à esquerda e fazendo uma busca detalhada na árvore de decisão para selecionar o itemID e o trackingToken.

Adicione o ID do item e o token de rastreamento à div que contém a oferta, conforme mostrado abaixo
![id-and-tracking-token](assets/id-and-tracking-token.png)

Isso garante que cada oferta renderizada inclua um data-tracking-token, o que é essencial para o rastreamento preciso de eventos de impressão e clique.


Ative a campanha modificada.


## Enviar eventos de impressão e rastreamento

Modifique o código JavaScript existente para capturar e enviar eventos de impressão e interação da oferta para a Adobe Experience Platform usando o SDK da web da Adobe. Consulte o [código de exemplo fornecido aqui.](capture-impression-click-events.md)
