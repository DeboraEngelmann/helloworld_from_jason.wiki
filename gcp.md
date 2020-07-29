# Configurando projeto GCP e subindo aplicação

Para instalar o SDK, adicione a URI da distribuição do Cloud SDK como um package source.  
```
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
```
Importe a chave pública do Google Cloud Platform.  
```
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
```
Atualize o package list e instale o Cloud SDK.  
```
sudo apt-get update && sudo apt-get install google-cloud-sdk  
```
Para iniciar o SDK execute o seguinte comando.
```
gcloud init
```
![](resources/img/gcloudinit.png)

Siga as instruções para selecionar um projeto já criado ou criar um novo projeto.

Para configurar o Docker para usar o GCloud rode o comando a seguir.  
```
gcloud auth configure-docker
```
O comando abaixo serve para adicionar uma tag á imagem que acabamos de criar e definir a URL para onde vamos envia-la.  
```
docker tag chatbot-integration gcr.io/<YourProjectId>/chatbot-integration
```
Para subir a imagem para o GCP use o comando a seguir.  
```
docker push gcr.io/<YourProjectId>/chatbot-integration
```

Acesse https://console.cloud.google.com/ (confira se o projeto está selecionado corretamente). No menú lateral selecione a opção `Container Registry`.

![](resources/img/containerRegistry.png)

Será listado o container que acabamos de subir.  
![](resources/img/containersList.png)

Agora, será necessário inicializar a imagem que acabamos de criar em um novo container. Para isso, acesse o mení `Cloud Run`.  
![](resources/img/menuCloudRun.png)

Clique em `Criar Serviço`.

![](resources/img/criarServico.png)

Dê um nome para o serviço, marque a opção `Permitir invocações não autenticadas` e clique em `Próxima`.

![](resources/img/servicoTela1.png)

Clique em `Selecionar` e procure a imagem que subimos.

![](resources/img/servicoTela2.png)

Clique em `Mostrar configurações Avançadas` e altere a quantidade de `Memória alocada` para 512MB e clique em `Criar`.

![](resources/img/servicoTela3.png)

Na tela seguinte quando a flag que indica o status estiver verde, a URL também estará disponível para ser copiada.

![](resources/img/servicoTela4.png)

Voce pode utilizar o endereço da URL para fazer o teste com o Postman da mesma forma que foi feito anteriormente.

#### Links Úteis:
- https://cloud.google.com/sdk/docs/quickstart-debian-ubuntu
- https://cloud.google.com/run/docs/using-gcp-services?hl=pt-BR
- https://cloud.google.com/run/docs/testing/local?hl=pt-BR