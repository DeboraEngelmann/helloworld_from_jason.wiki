# Testando projeto localmente com o ngrok

**O [ngrok](https://ngrok.com/) é outra alternativa que também gera um URL seguro e instantâneo para o servidor localhost rodando na sua máquina.**  

Acesse https://ngrok.com/ e clique em `Get started for free`.

![](resources/img/homeNgrok.png)

Você pode se cadastrar preenchendo o formulário, ou usar a sua conta do Google ou do Github para acessar o serviço.  
Siga as instruções de instalação de acordo com seu sistema operacional.

![](resources/img/installNgrok.png)

Com a aplicação JaCaMo rodando (`gradle run`), abra um novo terminal e navegue até a pasta onde o `ngrok` está salvo. Rode o comando a seguir:
```
./ngrok http 8080
```
Copie o link https gerado pelo `ngrok`.

![](resources/img/runNgrok.png)

Cole esse link https copiado na aba `fullfilment` do seu agente do Dialogflow em `Webhook/URL` e clique em `Save`.  
Para ver como criar intenções do dialogflow clique [aqui](#criando-intenção-e-configurando-fulfillment-no-dialogflow).

![](resources/img/linkDialogflow.png)

Agora, você já pode fazer chamadas diretamente do seu chatbot no Dialogflow para o seu agente Jason rodando na sua máquina.  

Obs. 
 - A limitação de uso na conta free do `ngrok` é de 40 conexões/minuto.
 - Cada vez que rodar o `ngrok` ele gera uma nova URL, então é necessário trocar a URL no Dialogflow todas as vezes. Porém, você pode parar e reiniciar a sua aplicação JaCaMo várias vezes sem a necessidade de reiniciar a execução do `ngrok`.

#### Links Úteis
- https://ngrok.com/
- https://ngrok.com/docs