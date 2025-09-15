# HomeLab Active diretory
## Criação de um Laboratorio de Active Diretory e Testes de acesso
__Nesse projeto iremos Criar um Servicor para utilizar o Active Diretory, configurado passo a passo e testa-lo__ </br>
O objetivo do projeto é conhecer e aprender a configurar e utilziar um Active Diretory, de maneira prática e intuitiva, buscando familiarizar com  a tecnologia</br>

## Preparando o Ambiente.
__Faremos a utilizacação do VirtulBox Versão 7.1.12 r169651__  
__Utilizaremos Windows Server 2019 para o Servidor__ 
__Para testes usaremos uma VM com Windows 11 24H2__

## Configurando Servidor para o Active Diretory.
__Vou deixar a imagem da configuração utilizado no Servidor__  
__Lembrando a necessidade de adicionar uma Rede interna em redes para realizar a comunicação interna das VMs (Maquina teste e Servidor)__
![](/images/config%20VM%20server.png)

__What is the client's user-agent information?__  Lynx/2.8.7rel.1 libwww-FM/2.14 SSL-MM/1.4.1 OpenSSL/0.9.8n</br>
![](/images/user-agent.png)
Foi utilizado um request do cliente para obter os dados do mesmo</br></br>


__What is the username used for Basic Authentication?__ webadmin </br>
__What is the user password used for Basic Authentication?__ W3b4Dm1n</br>
![](/images/200.png)
Foi utilizado um request do cliente com sucesso em seguida, isso indica que os dados foram autentifcados corretamente e o acesso foi concedido</br></br>

## Resultado da analise.
__Total de Requisições:__ 5 requisições HTTP GET.</br>
__Informações do Servidor:__ Sistema operacional FreeBSD Apache IP 1.1.1.5, Web Server Apache/2.2.15, OpenSSL/0.9.8n.</br>
__Informações do Cliente__: O cliente usou o User-Agent Lynx/2.8.7rel.1, indicando que se trata de um navegador de texto.</br>
__Credenciais de Autenticação:__ A autenticação Basic Auth revelou o usuário webadmin e a senha W3b4Dm1n.</br>

## Recomendações.
Utilização de Sites ou Servers HTTPS para gerar mais segurança a empresa</br>
Investigação profunda para buscar mais usuários em comum, alem do user-agent indicar um navagador de texto não comum para fazer a requisição.</br>
Basic Auth representa um risco nos dias autais, portanto deve-se tomar cuidado na utilização e se utilizado na empresa a mudança é crucial.</br>

 


