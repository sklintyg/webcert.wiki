# Komma igång med ansible på egna virtuella maskiner

**OBS! Denna guide behöver fixas till lite då ansible-baseserad provisionering och deployment av samtliga applikationer mot en fysisk server inte är görbart. Guiden skall anpassas för att beskriva provisionering av en enskild applikation mot en viss server.**

### Grundförutsättningar

_Se nedan för lite installationshjälp_

+ Ansible installerat
+ Tilläggsmoduler för Ansible som behövs
    +     geerlingguy.mysql
    +     geerlingguy.apache
+ Linuxburk (Debian/RedHat) tillgänglig. Använd med fördel t.ex. Virtualbox + Vagrant för enkel hantering

Installera Ansible på MacOS X (kräver homebrew)

    brew install ansible

För att installera tilläggsmodulerna ovan för Ansible, skriv följande i din kommandotolk:

    ansible-galaxy install geerlingguy.mysql
    ansible-galaxy install geerlingguy.apache

Installation av t.ex. Virtualbox och Vagrant får man läsa på om någon annanstans.

## Virtuella maskiner
Installera Virtualbox och Vagrant. Jag använder sedan följande extremt enkla Vagrant-fil för att boota målmiljöerna:

    Vagrant.configure("2") do |config|
      config.vm.provision "shell", inline: "echo Ready"
      config.vm.box = "ubuntu/trusty64"  
      config.vm.network "public_network"
     
      config.vm.define "webcert" do |webcert|
     
      end
       
      config.vm.define "intygstjanst" do |intygstjanst|
             
      end
        
      config.vm.define "minaintyg" do |minaintyg|
             
      end
     end
     
Starta alla virtuella maskiner genom att skriva

    vagrant up

i kommandoraden. Någon gång under första bootningen för respektive instans frågar den efter vilket nätverksinterface man vill binda till. Jag har valt den vanliga trådlösa nätverksadaptern. För att ansible-skripten ska fungera senare behöver målmaskinen ha internet-access så den kan hämta grejer via apt/yum etc.

Det man behöver göra innan man kan komma igång med att köra Ansible-kommandon är att lägga in din publika ssh-nyckel i målserverns ~/.ssh/authorized_keys fil. I mitt fall kopierade jag innehållet i ~/.ssh/mykey.pub och klistrade in i ~/.ssh/authorized_keys på respektive instans.

För att komma in på servern så man kan editera authorized_keys, kör man enklast

    vagrant ssh [instansnamn]

vilket gör att man kommer in direkt. Annars är användarnamn och lösenord 'vagrant'.

Man behöver också ta reda på IP-adressen för respektive instans, mer specifikt dess LAN-ip. Enklast är att bara lista nätverksinterfacen och hitta den IP-adress som börjar på 192.168.

    ifconfig
    
    eth1  Link encap:Ethernet  HWaddr 02:30:57:fe:ad:ff  
          inet addr:192.168.0.136  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          .... osv ....

Nu borde vi vara redo att testa vårt först Ansible-kommando.

### Testa ansible
Innan vi kör igång med playbooks är det sunt att testa så Ansible kommer åt målmiljöerna. Ansible använder sig av s.k. "Inventory"-filer där man deklarerar grupper och enskilda målmiljöer tillhörande en grupp. I normalfallet letar Ansible efter denna s.k. "hosts"-fil i /etc/ansible eller på Mac /usr/local/etc/ansible/hosts. Vi ska dock använda oss av egna hosts-filer beroende på målmiljö.

Filen hosts_dev bör finnas incheckad under /tools/ansible

        [apache]
        intygstjanst-dev ansible_ssh_host=192.168.0.137 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        minaintyg-dev ansible_ssh_host=192.168.0.139 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host=192.168.0.131 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [tomcat]
        intygstjanst-dev ansible_ssh_host=192.168.0.137 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        minaintyg-dev ansible_ssh_host=192.168.0.139 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host=192.168.0.131 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [activemq]
        intygstjanst-dev ansible_ssh_host=192.168.0.137 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host=192.168.0.131 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        
        [mysql]
        intygstjanst-dev ansible_ssh_host=192.168.0.137 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa
        webcert-dev ansible_ssh_host=192.168.0.131 ansible_ssh_user=vagrant ansible_ssh_port=22 ansible_ssh_private_key_file=~/.ssh/id_rsa


#### Pinga miljön
Nu är det äntligen dags att testa. Gå till katalogen där du skapade din hosts_dev fil (%INTYG_HOME%/tools/ansible) och skriv följande:

    ansible tomcat -m ping -i hosts_dev

Ansible kommer nu försöka ansluta till alla målmiljöer tillhörande gruppen 'tomcat' och exekvera modulen (-m) 'ping' utifrån Inventory-listan i hosts-filen 'hosts_dev'. Om allt går bra så kommer ett svar:

    webcert-test | success >> {
        "changed": false, 
        "ping": "pong"
    }

Om det inte finns någon lämplig ansible-modul för det ändamål man vill uppnå kan man förstås också exekvera kommandon direkt på kommandoraden (-a "kommando") i målmiljön genom ansible. Testa att lista innehållet på filsystemet i hemkatalogen på målmiljön.

    ansible tomcat -a "ls -la" -i hosts_dev 
        
    webcert-test | success | rc=0 >>
    total 40
    drwxr-xr-x 5 vagrant vagrant 4096 Apr 15 14:53 .
    drwxr-xr-x 4 root    root    4096 Apr 15 12:48 ..
    drwxrwxr-x 3 vagrant vagrant 4096 Apr 15 14:53 .ansible
    -rw------- 1 vagrant vagrant  207 Apr 16 06:58 .bash_history
    -rw-r--r-- 1 vagrant vagrant  220 Apr  9  2014 .bash_logout
    ... (osv)


## Användning av 'dev' ansible environment konfiguration
(_'dev' i denna kontext skall ej förväxlas med Spring profiles som vi exempelvis sätter mha -Dspring.profiles-active_)

#### Search & replace placeholders
Miljöprofilen 'dev' för våra ansible-filer använder sig av placeholders för att enkelt kunna ange IP, användarnamn etc genom global search&replace.

- %%%DEV-IP%%%
     - IP-nummer till målmiljö. 192.168.x.x
- %%%DEV-USERNAME%%%
     - Användarnamn till målmiljön. Ex 'vagrant'
- %%%DEV-PRIV-KEY%%%
     - Namn på privat ssh-nyckel i din .ssh-mapp.


!!!! Exekvering av playbooks
Man delar upp arbetet med att skapa en målmiljö i tre logiska delar:
1. Installera mjukvara
2. Provisionering av respektive applikation
3. Deployment av respektive applikation

Del 1 & 2 går bra att köra med "dev"-ansatsen medan del 3 f.n. inte riktigt funkar eftersom existerande ansible-jobb är uppsatta för att köras på tre olika fysiska servrar (men på samma portar), medan vår vanliga dev-miljö i regel kör tre separata webservrar på olika portar.

För att starta arbetet, gå till /tools/ansible och kör följande:

    ansible-playbook provision.yml -i hosts_dev

Detta tar en stund då en del mjukvara kan behöva laddas hem och installeras.

Sedan kan vi provisionera vidare respektive delprojekt - intygstjansten, webcert och mina sidor.

    ## Change directory to /intygstjanst/ansible
    ansible-playbook provision.yml -i hosts_dev

    ## Change directory to /webcert/ansible
    ansible-playbook provision.yml -i hosts_dev

    ## Change directory to /minaintyg/ansible
    ansible-playbook provision.yml -i hosts_dev

Slutligen kan vi (försöka) deploya respektive applikation

    ## Change directory to /intygstjanst/ansible
    ansible-playbook deploy.yml -i hosts_dev

    ## Change directory to /webcert/ansible
    ansible-playbook deploy.yml -i hosts_dev

    ## Change directory to /minaintyg/ansible
    ansible-playbook deploy.yml -i hosts_dev