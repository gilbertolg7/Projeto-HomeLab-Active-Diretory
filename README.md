# HomeLab Active Directory
## Criação de um Laboratório de Active Directory e Testes de acesso
__Nesse projeto iremos Criar um Servidor para utilizar o Active Directory, configurado passo a passo e testá-lo__ </br>
O objetivo do projeto é conhecer e aprender a configurar e utilizar um Active Directory, de maneira prática e intuitiva, buscando familiarizar com a tecnologia</br></br>

## Artefatos de Configuração
__Rede Externa: Já configurada com o gateway padrão da Rede publica do Dipositivo de rede__</br>
__Rede Interna: IP: 172.25.0.1 Mascara: 255.255.255.0 Gatewat<> DNS: 127.0.0.1__</br>
__Dominio: dominioteste.com__</br>
__RAS/NAT: Instalação Feita no Servidor para Prover acesso a Internet de uma Sub-rede (utilizando IP privado para acessar Rede Publica)__</br>
__DHCP: RANGE de IPs: 172.25.0.100-72.25.0.200 Mascara: 255.255.255.0 Gatewat<172.25.0.1> DNS: 172.25.0.1__</br></br>

## Preparando o Ambiente.
__Faremos a utilização do VirtualBox Versão 7.1.12 r169651__ </br> 
__Utilizaremos Windows Server 2019 para o Servidor__ </br>
__Para testes usaremos uma VM com Windows 10 22H2__</br></br>

##1- Configurando a VM Servidor do Active Directory.
__Vou deixar a imagem da configuração utilizada no Servidor__ </br>
__Lembrando a necessidade de adicionar uma Rede interna em redes para realizar a comunicação interna das VMs (Máquina teste e Servidor)__</br>
![](/images/config%20VM%20server.png)</br></br>

##2- Configuração de Rede Interna Servidor.
__Primeiro identificaremos qual Rede é a Interna (não recebe servidor DHCP e DNS, segue a imagem abaixo) que precisa ser configurada__ </br>
![](/images/Rede%20Interna.png)</br>
__Renomearemos o PC para facilitar a identificação__</br>
![](/images/Rename.png)</br>
__Configuraremos o IPv4 da Rede interna para funcionar__</br>
![](/images/config%20IP%20Internal.png)</br>

##3- Active Directory Serviços instalação e configuração de domínio de Adms
__Para a utilização do Active Directory precisamos instalar os serviços dele. Instalaremos o AD DS desse modo__ </br>
![](/images/AD%20DS.png)</br>
__Após a instalação, criaremos uma "Organizational Unit" Admins para criarmos domínios Administradores__ </br>
![](/images/Adm%20dominio.png)</br>
__Desse modo podemos logar como o usuário administrador do domínio, Devemos lembrar de adicionar o domínio de admin no Member of__ </br>
![](/images/Adm%20dominio%202.png)</br>

##4- Instalação Ras e NAT
__Para que a nossa VM cliente utilize a internet mesmo conectada à Rede local é necessário esse passo__ </br>
![](/images/RAS.png)</br>
__Instalaremos o RAS e configuraremos o NAT para dar acesso à rede internet Pública__
![](/images/Configuração%20RAS.png)</br>

##5- Instalação do servidor DHCP
__Para realizarmos a Atribuição de IPs automática em usuários da rede interna__ </br>
![](/images/Dhcp.png)</br>
__Após a instalação criaremos um novo escopo, Definiremos o nome, o IP de início que em meu caso foi 172.25.0.100 até 172.25.0.200 e colocaremos o IP de rede interna que foi 172.25.0.1__ </br>
__Após a configuração basta Autorizar no nome do domínio e o DHCP server já estará funcionando__ </br>
![](/images/DHCP%20ON.png)</br></br>

##6- Instalação de script para Povoar o Active Directory
__Para simular um ambiente real de trabalho com Active Directory executaremos um script para preencher usuários do nosso Active Directory__ </br>
__Precisaremos Desativar o Internet Explorer Security para abrir links externos__ </br>
![](/images/IE%20script.png)</br></br>
__Para executar o Script usaremos o PowerShell ISE (rode como ADM). Abriremos a pasta que contém o Script__ </br>
__Assim que abrir o Script utilize Set-ExecutionPolicy Unrestricted e execute em linha de comando para conseguir rodar o script (como estamos em um ambiente controlado e privado podemos usar o comando que permite rodar scripts, porém não é uma boa prática fora desses ambientes)__ </br>
![](/images/script%20roda.png)</br>
__Execute o script no botão verde e ele criará os usuários com base em uma lista de nomes predefinidas e todas as senhas com base na senha do arquivo__ </br>

##7- Criação de VM Cliente.
__Com o Active Directory já criado e configurado, podemos criar nossa máquina cliente para acessar o servidor__</br> 
__A configuração pode ser conforme adaptada conforme sua máquina física, Apenas não se esqueça de selecionar na parte de Rede a Rede Interna para simular um ambiente real corporativo__</br>
![](/images/VM%20cliente.png)</br>
__Utilizaremos a ISO do Windows 10 22H2, Lembrar de instalar o Windows Pro e não o Home, pois o Home há problemas com o Active Directory__</br></br>

##8- Configuração de Máquina Cliente.
__Como configuramos corretamente a configuração de DHCP está atribuindo IP corretamente para nossa máquina conectada à Sub-rede interna e utilizando nosso IP público para acessar a Internet diretamente da rede Interna__</br> 
![](/images/Dhcp%20cliente.png)</br>
__Entre no domínio da empresa e nomeie a máquina do cliente__</br> 
![](/images/entrando%20dominio.png)</br>
__Utilize o login e senha de administrador ou de algum usuário para adicionar o domínio__</br> 
 
##9- Acessando Máquina do Cliente1.
__Com o domínio adicionado podemos efetuar o login com qualquer conta criada no Active Directory nessa máquina cliente1__</br>
![](/images/Login.png)</br>

## Conclusão: Controle Total sobre o Acesso à Rede
__Agora, com o Active Directory configurado, temos o poder de criar e gerenciar contas de usuário de forma centralizada. Isso nos permite controlar com precisão quem pode acessar arquivos, diretórios e pastas específicas em toda a nossa rede, garantindo segurança e organização.__</br></br>
