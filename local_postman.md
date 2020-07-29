# Testando projeto localmente com o Postman

Abra o projeto no terminal

![](resources/img/menuTerminal.png)

Caso prefira, pode abrir outro terminal e navegar até a pasta do projeto.

Rode o comando `gradle build` e logo após, `gradle run`. Isso pode levar algum tempo.

![](resources/img/comandos.png)

O `MAS Console` será aberto. Copie o endereço em que o `JaCaMo Rest API` está rodando (caso esteja aparecendo 0.0.0.0:8080 utilize o endereço http://localhost:8080/).

![](resources/img/masConsole.png)

Abra o `Postman` em `create a request` selecione o tipo `POST` e cole o endereço do `JaCaMo Rest API` na barra de endereço. 
Na aba `Body` selecione o tipo `raw` e arquivo do tipo `JSON`, e cole o seguinte código no corpo da requisição:

```
{
  "responseId": "d181b9c7-22ae-4bab-bab3-9dfa70310452-5fd6c646",
  "queryResult": {
    "queryText": "Diga oi ao agente Jason",
    "parameters": {
      
    },
    "allRequiredParamsPresent": true,
    "fulfillmentText": "Here will be called the Jason agent!",
    "fulfillmentMessages": [
      {
        "text": {
          "text": [
            "Here will be called the Jason agent!"
          ]
        }
      }
    ],
    "intent": {
      "name": "projects/integration-example-nymoic/agent/intents/ea529dec-e89f-48aa-bf43-527264379f06",
      "displayName": "Call Jason Agent"
    },
    "intentDetectionConfidence": 1,
    "diagnosticInfo": {
      "webhook_latency_ms": 405
    },
    "languageCode": "en"
  },
  "webhookStatus": {
    "message": "Webhook execution successful"
  }
}
```

Esse código é um exemplo de requisição feita pelo Dialogflow. Vamos verificar se nossa aplicação consegue responde-la.

![](resources/img/requisicaoPostman.png)

Verifique a resposta recebida do agente.

![](resources/img/responsePostman.png)