# Testando projeto localmente com o pagekite

**O [pagekite](http://pagekite.net/) é uma solução open source que gera um URL seguro e instantâneo para o servidor localhost rodando na sua máquina.**  
**Para utilizá-lo você precisa ter o [Python 2.7](https://www.python.org/download/releases/2.7/) instalado.**

Acesse http://pagekite.net/ clique em `Download` e siga os passos de instalação para o seu sistema operacional

![](resources/img/homePagekite.png)

Clique em `Sign up` e informe os dados solicitados para se cadastrar.

![](resources/img/signUpPagekite.png)

Você vai receber um e-mail de ativação. Clique no link de ativação recebido no seu e-mail para poder utilizar a sua conta.

Com a aplicação JaCaMo rodando (`gradle run`), abra um novo terminal e  navegue até a pasta onde o pagekit foi instalado e rode o comando.

```
python2.7 pagekite.py --signup
```
Siga as instruções no terminal e informe os dados solicitados pelo `pagekite`.

![](resources/img/runPagekite.png)

Caso ele esteja apontando para a porta 80, você pode parar o serviço e alterar o arquivo de configuração `.pagekite.rc` que ele cria na pasta `home` trocando o número da porta para `8080`. E logo após, rodar o comando acima novamente.

![](resources/img/pagekiteRc.png)

O link da sua aplicação será `https://<o nome do kite informado no momento da inicialização>.pagekite.me`. Você pode vêlo também acessando a sua conta em http://pagekite.net/ . Cole esse link https copiado na aba fullfilment do seu agente do Dialogflow em Webhook/URL e clique em Save.
Para ver como criar intenções do dialogflow clique [aqui](#criando-intenção-e-configurando-fulfillment-no-dialogflow).

![](resources/img/pagekiteFulfillment.png)

Agora, você já pode fazer chamadas diretamente do seu chatbot no Dialogflow para o seu agente Jason rodando na sua máquina. 

#### Links Úteis
- http://pagekite.net/
- http://pagekite.net/downloads
- http://pagekite.net/support/quickstart/#firstrun
- http://pagekite.net/support/intro/

