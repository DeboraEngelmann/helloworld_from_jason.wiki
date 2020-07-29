# Criando intenção e configurando fulfillment no Dialogflow

Crie uma nova intenção no seu chatbot Dialogflow, coloque o nome de `Call Jason Agent` crie algumas `Training phrases` como por exemplo:

- Diga oi ao agente Jason
- Chame o agente Jason
- Quero falar com o agente Jason

E no ítem `Fulfillment` habilite o webhook. Salve a intenção.

![](resources/img/callJasonAgenIntention.png)

Selecione a aba `Fulfillment` habilite a opção `Webhook`, cole a URL da aplicação do GCP e salve.

![](resources/img/fulfillment.png)

Agora podemos utilizar uma das frases de trinamento cadastradas na nossa intenção para verificar se estamos conseguindo contato com nosso agente Jason.

![](resources/img/chamandoAgenteJason.png)

#### Links Úteis:
- https://cloud.google.com/dialogflow/docs/quick/fulfillment
- https://cloud.google.com/dialogflow/docs/fulfillment-overview