# Criando imagem Docker

Para instalar o docker rode os comandos a seguir.

**(Os comandos de instalação a seguir são adequados para o Ubuntu a partir da versão 19)**

```
sudo apt-get update
```

```
apt-cache policy docker-ce
```

```
sudo apt-get install -y docker-ce
```

```
sudo systemctl status docker
```

Rode o comando a seguir para configurar as permissões do Docker para o seu usuário.

```
sudo usermod -a -G docker <YourUser>
```

Navegue até o diretório do projeto e rode o comando a seguir para criar a imagem Docker (caso queira colocar outro nome na imagem altere o `chatbot-integration` no comando).

```
docker build . -t chatbot-integration
```
Para testar a imagem você pode rodar o comando a seguir. 

```
docker run -ti chatbot-integration
```

![](resources/img/testeDockerRun.png)

**O erro que aparece no terminal está relacionado á interface gráfica que o JaCaMo procura para iniciar mas não encontra. Apesar do erro, a aplicação permanece rodando e processando as requisições.**

Voce pode utilizar o endereço http://localhost:8080/ para fazer o teste com o Postman da mesma forma que foi feito anteriormente.

#### Links Úteis
- https://medium.com/@Grigorkh/how-to-install-docker-on-ubuntu-19-04-7ccfeda5935
- https://docs.docker.com/