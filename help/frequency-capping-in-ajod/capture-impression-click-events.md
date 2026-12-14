---
title: Capturar eventos de impressões e interações
description: Capture eventos de impressões e interações e prepare os dados para gerar relatórios no Journey Optimizer.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# Capturar eventos de impressões e interações

Para habilitar relatórios sobre impressões e cliques de ofertas da tomada de decisão do AJO, os seguintes componentes devem ser configurados:
>[!NOTE]
>
> Estes pré-requisitos já foram concluídos na seção Criar esquema e conjunto de dados do [tutorial anterior](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)

## &#x200B;1. Conjunto de dados na Adobe Experience Platform (AEP)

- Um conjunto de dados baseado em um esquema **XDM ExperienceEvent**.

O esquema deve incluir o grupo de campos `Web Details` que captura o URL da página, o referenciador etc.

## &#x200B;2. Configuração da sequência de dados

- Uma **sequência de dados** deve ser criada na Adobe Experience Platform.
- Esta sequência de dados deve ser vinculada ao conjunto de dados configurado acima para garantir que todos os eventos do SDK da web sejam devidamente ingeridos no destino correto.

## &#x200B;3. Propriedade de tags da Adobe Experience Platform

- Extensão do SDK da web da AEP configurada para usar a sequência de dados criada na etapa anterior.
- Experience Cloud ID Service configurado
- Um elemento de dados chamado ECID é adicionado à propriedade
- Implementado no site onde as ofertas são renderizadas.


Para habilitar relatórios sobre o desempenho da oferta, a primeira etapa é capturar quando as ofertas são exibidas (impressões) e quando são clicadas (interações). Esses eventos fornecem a base para medir o engajamento, calcular índices de click-through e analisar a eficácia da oferta na Adobe Experience Platform.

A função alloy(&quot;sendEvent&quot;) é usada para registrar interações do usuário com ofertas retornadas pelo Adobe Journey Optimizer (AJO).

O conteúdo do sendEvent captura as interações da oferta incluindo o tipo de evento (decisioning.propositionDisplay para impressões ou decisioning.propositionInteract para cliques), um ID de evento único, carimbo de data e hora e a identidade do usuário (identityMap). Também inclui a lista de ofertas (proposições) mostradas ou clicadas, juntamente com tokens de rastreamento para garantir uma atribuição precisa. Essa estrutura permite a geração de relatórios e a otimização do desempenho de ofertas personalizadas no Adobe Journey Optimizer.

Dois tipos de eventos de interação são capturados:

## Evento de impressão

Uma impressão ocorre quando uma oferta é renderizada na página e se torna visível para a pessoa usuária. O evento é rastreado usando o tipo de evento decisioning.propositionDisplay.


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## Interação da oferta

Uma interação é registrada quando uma pessoa usuária clica em uma chamada para ação (CTA) dentro da oferta renderizada. O evento é rastreado usando o tipo de evento decisioning.propositionInteract.

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

Incluir proposições em eventos de clique e impressão é essencial para relatórios precisos de ofertas no Adobe Journey Optimizer. Essas proposições representam as ofertas exatas que foram apresentadas ao usuário, permitindo que a Adobe atribua as interações do usuário (por exemplo, impressões ou cliques) às decisões específicas tomadas pelo sistema.

Cada oferta em uma proposição inclui um token de rastreamento, que é um identificador exclusivo gerado pela Adobe. Este token deve ser transmitido exatamente como recebido — sem alteração — no evento de clique ou impressão correspondente. Tokens de rastreamento correspondentes garantem que a Adobe possa associar com precisão a ação da pessoa usuária à decisão de oferta correta, permitindo relatórios downstream e otimização baseada em IA.
