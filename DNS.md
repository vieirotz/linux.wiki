Instalação do Servidor DNS Ubuntu Server 16.04.02 LTS
2TRCA – 2017
Para fins didáticos este How-to foi desenvolvido pela equipe
2TRCA para prover um guia passo a passo para elaboração e
implementação de um projeto de instalação e configuração de um
servidor de nomes de domínio no ambiente Linux utilizando a
distribuição Ubuntu server 16.04.02 para o laboratório.
Cenário:
Servidor DNS Master Servidor DNS Slave
Versão do Sistema: 16.04.02 Server
LTS
Interface: Enp0s3
Modo: Rede Interna
IP: 192.168.0.2
Mascara: 255.255.255.0
Hostname: ns1.server.edu
Gateway: 192.168.0.1
Versão do Sistema: 16.04.02 Server
LTS
Interface: Enp0s3
Modo: Rede Interna
IP: 192.168.0.3
Mascara: 255.255.255.0
Hostname: ns2.server.edu
Gateway: 192.168.0.1
Para darmos início a nossa configuração, primeiramente devemos
configurar os nomes e IP’s dos nossos servidores, seguindo os
passos: 
SERVIDOR MASTER:
Passo 1: Mudar o nome do Servidor.
Para mudarmos o nome da nossa máquina podemos usar o seguinte
comando como usuário root:
# echo ns1.server.edu > /etc/hostname
Passo 2: Mudar o IP do Servidor:
Para efetuarmos a troca do IP do servidor podemos proceder
de duas formas, conforme abaixo:
- Opção 1:
Atribuindo o IP da máquina em linha de comando:
# ifconfig Enp0s3 192.168.0.2 netmask 255.255.255.0 up
- Opção 2:
Editar o arquivo /etc/network/interfaces, inserindo as seguintes
linhas no final do arquivo: # vim /etc/network/interfaces auto
Enp0s3 iface Enp0s3 inet static address 192.168.0.2 netmask
255.255.255.0
gateway 192.168.0.1
dns-nameservers 192.168.0.2 192.168.0.3 
Obs: A diferença entre os dois métodos é que, quando inserimos o IP pelo
intermédio do comando “ifconfig”, após o shutdown do sistema as
configurações inseridas na interface serão perdidas, já pelo arquivo
/etc/network/interfaces, mesmo após o shutdown do sistema as
configurações realizadas são mantidas.
O mesmo procedimento apresentado deve ser repetido no servidor
Slave, devendo somente alterar o nome da máquina e o respectivo
IP.
Passo 3: Configurando o servidor DNS:
Antes de efetuarmos a instalação do Serviço de DNS é preciso
configurarmos alguns arquivos, o primeiro deles é o /etc/hosts,
vamos editar as seguintes linhas no arquivo:
127.0.0.1 ns1.server.edu 192.168.0.2 ns1.server.edu
ns1.server
Passo 4: Instalando o serviço DNS (bind9):
Para instalarmos o serviço de DNS é necessário baixar o pacote
Bind9 que é o encarregado deste serviço no ambiente Linux: # aptget
install bind9
Obs: Caso de algum erro na hora da instalação devemos desligar a
máquina virtual e deligar do gns3, feito isso , devemos mudar a
nossa placa de rede de “drive genérico” para “NAT” feito isso a o
processo de instalação irá funcionar.
Passo 5: Fazer backup dos arquivos de configuração do Bind.
Como uma boa prática antes de realizarmos qualquer alteração
nos arquivos do Bind realizaremos um backup de seus principais
arquivos de configuração dentro do /etc/bind Cópia do arquivo
named.conf.options: 
cp
Cópia do arquivo named.conf.local:
Resultado:
Passo 6: Desativar regras de firewall (iptables).
Verifique se existe alguma regra de firewall, se existir é necessário
parar o serviço do iptables no sistema para evitar que alguma regra
conflite ou interfira na execução do serviço do iptables. Posteriormente
é necessário configurar uma regra no firewall especifica para este
serviço.
Lista regras do Firewall:
# iptables –L
Parando o Firewall:
# iptables –F
Passo 7: Configuração do arquivo named.conf.options
Feito as devidas alterações explicadas nos passos
anteriores, começaremos agora a configurar os arquivos do
diretório /etc/bind/, que é a matriz do serviço de DNS do Linux.
O primeiro arquivo a ser alterado é o arquivo
/etc/bind/named.conf.options, o arquivo deve ser configurado da
seguinte forma, seguindo a diretriz do cenário proposto:
Passo 8: Configuração do arquivo named.conf.local
Depois de alterado o arquivo /etc/bind/named.conf.options é
necessário alterar o arquivo /etc/bind/named.conf.local confome
abaixo: 

Passo 9:
Alterando arquivos de zonas de encaminhamento (db.edu)
Editado os respectivos arquivos é necessário criar o arquivo de
zona de encaminhamento (Forward). Para realizar está tarefa é
necessário utilizar o comando touch:
# touch /etc/bind/db.edu
Para facilitar a edição do conteúdo do arquivo 0.168.192.inaddr.arpa,
vamos copiar o conteúdo do arquivo db.edu para ele e
realizaremos as seguintes alterações:
# cp /etc/bind/db.255 /etc/bind/db.edu
Logo em seguida use um editor de texto (vim, nano, gedit) para
editar o arquivo db.edu e insira o seguinte conteúdo:
Alterando arquivos de zona reversa (0.168.192.inaddr.arpa)

Passo 10:
Na criação da zona reversa o procedimento é semelhante da criação
da zona db.edu, vamos utilizar o comando touch para criar o arquivo
da zona reversa da seguinte forma:
# touch /etc/bind/0.168.192.in-addr.arpa
Para facilitar a edição do conteúdo do arquivo 0.168.192.inaddr.arpa,
vamos copiar o conteúdo do arquivo db.edu para ele e
realizaremos as seguintes alterações:
# cp /etc/bind/db.edu /etc/bind/0.168.192.in-addr.arpa
Agora basta editar o arquivo 0.168.192.in-addr.arpa, conforme
abaixo:
Iniciar o serviço do Bind9
Ao termino da configuração dos arquivos basta iniciar o
serviço do Bind9, com o seguinte comando: 
Passo 11:
# service bind9 start
Passo 12: Verificar erros dos arquivos
Antes de verificar o status do serviço é importante verificar se
os arquivos editados estão funcionando corretamente e se há algum
erro. Para isso utilizamos o utilitário named-checkconf conforme
abaixo:
# named-checkconf /etc/bind/named.conf.options # named-checkconf
/etc/bind/named.conf.local
E verificamos também o as zonas db.edu e 0.168.192.in-addr.arpa
com outro comando, o named-checkzone:
# named-checkzone edu db.edu # named-checkzone 0.168.192.inaddr.arpa
0.168.192.inaddr.arpa
Dica : se por acaso você criar um arquivo errado com o mesmo
nome, do arquivo que ira editar, favor excluir o mesmo , pois no
momento da verificação das zonas reversas ele ira da um erro.
Conforme o check das zonas verificamos que os mesmos estão
funcionando corretamente sem erros. 
Agora vamos verificar o funcionamento do serviço para confirmar
que o mesmo está funcional. Para esta tarefa utilizaremos os
utilitários dig e nslookup conforme abaixo:
# dig edu
# nslookup ns1.server.edu
# nslookup 192.168.0.2
dig edu
Obs: Caso aconteça o AUTHORITY estiver em 0 ; para resolver esse problema...
devemos utilizar o seguinte comando:
service bind9 restart
Para inicializar o serviço e corrigir todas as funções ...
Utilizando o comando nslookup:
SERVIDOR SLAVE:
As configurações do servidor master estão finalizadas, agora
iremos configurar o servidor slave. 
As configurações são bem simples, basta seguirmos as seguintes
diretrizes:
Passo 1: Mudando o nome o do servidor slave para ns2.server.edu:
# echo ns2.server.edu > /etc/hostname
Passo 2: Configuração do Ip do servidor slave
Para essa tarefa precisamos editar o arquivo
/etc/network/interfaces, usarei o editor de textos vim, porém essa
configuração poderá ser realizada com qualquer outro editor (nano,
emacs, vi, gedit etc.)
# vim /etc/network/interfaces
Passo 3: Alterar o arquivo Hosts
Assim como o arquivo hostname é necessário também editar o arquivo
/etc/hosts conforme abaixo: 
Para as configurações serem válidas, é necessário realizar o
reboot do sistema. Podendo ser realizado com qualquer um dos
seguintes comandos:
# shutdown -r now
# reboot
# init 6
Passo 4: Instalando o serviço DNS (bind9):
Assim como no servidor Master, no servidor Slave, também é
necessário a instalação do serviço de DNS. Para instalarmos o
serviço é necessário baixar o pacote Bind9 que é o encarregado
deste serviço no ambiente Linux:
# apt-get install bind9
Passo 5: Fazer backup dos arquivos de configuração do Bind.
Assim como no servidor master, os arquivos de configuração do
diretório /etc/bind/ são muito importantes, então criaremos um
diretório para armazenar os backups dos principais arquivos
contidos neste diretório como os:
/etc/bind/named.conf.options
/etc/bind/named.conf.local
Para realizar este procedimento vamos criar um diretório de
backup com o comando mkdir conforme abaixo:
Antes entre em:
#cd /etc/bind
# cp /etc/bind/named.conf.options
/etc/bind/named.conf.options_backup
# cp /etc/bind/named.conf.local /etc/bind/named.conf.local_backup
Obs: O procedimento de desabilitar o firewall , é uma dica mais para
quem for fazer alguma manutenção em produção pois o mesmo pode ser
bloqueado por alguma regra de firewall , fazendo você quebrar a cabeça
tentando identificar um erro onde não existe.
Passo 6: Desativar regras de firewall (iptables).
Nesse servidor, também verifique se existe alguma regra de firewall,
se existir é necessário parar o serviço do iptables no sistema para
evitar que alguma regra conflite ou interfira na execução do serviço
do iptables. Posteriormente é necessário configurar uma regra no
firewall especifica para este serviço.
Lista as regras do Firewall:
# iptables –L
Parando o Firewall:
# iptables –F
Passo 7: Configuração do arquivo named.conf.options
Feito isso já podemos começar a configuração do nosso servidor
slave. Para realizarmos, vamos primeiro editar o arquivo
/etc/bind/named.conf.options conforme abaixo: 
Passo 8: Configuração do arquivo named.conf.local
Agora vamos editar o arquivo /etc/bind/named.conf/local, conforme
abaixo:
Passo 9: Verificar erros dos arquivos
Vamos verificar se há alguma inconsistência nos arquivos
alterados com o comando named-checkconfig: # named-checkconf
/etc/bind/named.conf.options 
# named-checkconf /etc/bind/named.conf.local
Passo 10: Iniciar o serviço do Bind9
Vamos iniciar o serviço de DNS com o seguinte comando:
# /etc/init.d/bind9 start
#service bind9 start
Passo 11: Testando o servidor slave
Como no servidor slave o serviço de DNS foi iniciado, no servidor
Master deve ser parado o serviço para testar se o serviço de DNS
do servidor slave está funcional. Segue abaixo:
Ou

Agora no servidor master vamos testar o serviço de DNS com o
comando dig, se o mesmo resolver, a zona o serviço está em
funcionamento: 
Verificando a zona ns1.server.edu e ns2.server.edu com o
utilitário nslookup:
Conforme testes verificamos que a zona slave está funcionando
perfeitamente, assim como todo o serviço de DNS.
VALIDADO: 2TRCA