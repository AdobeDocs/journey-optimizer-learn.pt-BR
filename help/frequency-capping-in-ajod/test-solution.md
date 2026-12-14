---
title: Testar a solução
description: Crie uma página da web simples para capturar eventos de impressão e clique nas ofertas.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2025-07-18T00:00:00.000Z
recommendations: noDisplay, noCatalog
jira: KT-18526
exl-id: 6b6c66d3-218d-4f5b-adb0-a2eca05989ab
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
source-wordcount: '241'
ht-degree: 100%
---
# Testar a solução

## Implante os ativos de amostra

Se não tiver o Node.js instalado, baixe e [instale-o aqui](https://nodejs.org/)

Verifique a instalação executando:

`node -v`

`npm -v`

## Configure a pasta do projeto

Crie um novo diretório para o aplicativo de exemplo usando os seguintes comandos:

`mkdir frequency-capping `

`cd frequency-capping `

## Inicialize o projeto

`npm init -y`

## Instale as estruturas necessárias

`npm install express`

## Copiar arquivos de ativos

* Descompacte e coloque o conteúdo de [server.zip](assets/server.zip) na pasta `frequency-capping`.
* Extraia o conteúdo de [public.zip](assets/public.zip)para a pasta &#39;frequency-capping&#39;

## Atualize o URL da superfície no arquivo JavaScript

Abra o `frequency-capping.js` localizado em `public\scripts` e atualize a propriedade de superfícies para corresponder à configuração de canais usada na campanha

## Inicie o servidor node js

Navegue até a pasta `c:\frequency-capping`. Execute o comando `node server.js` para iniciar o servidor node js na porta 3000


## Atualizar a propriedade de tags da Adobe Experience Platform

Abra o arquivo `frequency-capping.html` localizado na pasta `public` em um editor de texto e substitua a tag de script pela tag de script da propriedade de tags da Adobe Experience Platform criada na etapa anterior deste tutorial. Certifique-se de salvar o arquivo

```
<script src="https://assets.adobedtm.com/AEM_TAGS/launch-ENabcd1234.min.js" async></script>
```

## Interaja com as ofertas

* Abra a [página da web](http://localhost:3000) no seu navegador preferido.
* Interaja com a oferta
* Atualizar a página
* Dependendo das regras de limite de frequência, uma nova oferta deve ser exibida

## Visualize o relatório

* Faça logon no Journey Optimizer
* Navegue até Gerenciamento de jornada ->Campanhas
* Clique na campanha e, em seguida, selecione o relatório apropriado no menu de relatórios.
