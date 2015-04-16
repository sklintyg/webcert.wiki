# Komma igång med ansible på egen virtuell maskin

### Grundförutsättningar

+ Ansible installerat
+ Tilläggsmoduler för Ansible som behövs, se nedan för installation
    +     geerlingguy.mysql
    +     geerlingguy.apache
+ Linuxburk (Debian/RedHat) tillgänglig. Använd med fördel t.ex. Virtualbox + Vagrant för enkel hantering

Installera Ansible på MacOS X (kräver homebrew)

    brew install ansible

För att installera tilläggsmodulerna ovan för Ansible, skriv följande i din kommandotolk:

    ansible-galaxy install geerlingguy.mysql
    ansible-galaxy install geerlingguy.apache



## Virtuell maskin
Installera Virtualbox och Vagrant. Jag använder sedan följande extremt enkla Vagrant-fil för att boota målmiljön:

    Vagrant.configure("2") do |config|      
      config.vm.box = "ubuntu/trusty64"  
      config.vm.network "public_network"
       
      config.vm.provider :virtualbox do |vb|
         vb.name = "intygdevtest"
         vb.customize ["modifyvm", :id, "--ostype", "Ubuntu_64"]
       end
     end
     
Starta den virtuella maskinen genom att skriva

    vagrant up

i kommandoraden. Någon gång under första bootningen frågar den efter vilket nätverksinterface man vill binda till. Jag har valt den vanliga trådlösa nätverksadaptern. För att ansible-skripten ska fungera senare behöver målmaskinen ha internet-access så den kan hämta grejer via apt/yum etc.

Det man behöver göra innan man kan komma igång med att köra Ansible-kommandon är att lägga in din publika ssh-nyckel i målserverns ~/.ssh/authorized_keys fil. I mitt fall kopierade jag innehållet i ~/.ssh/mykey.pub och klistrade in i serverns ~/.ssh/authorized_keys

För att komma in på servern så man kan editera authorized_keys, kör man enklast

    vagrant ssh

vilket gör att man kommer in direkt. Annars är användarnamn och lösenord 'vagrant'.

Man behöver också ta reda på den virtuella burkens IP-adress. Det står någonstans när man bootar upp med Vagrant, men annars är det enklast att bara lista nätverksinterfacen och hitta den IP-adress som börjar på 192.168.

    ifconfig
    
    eth1  Link encap:Ethernet  HWaddr 02:30:57:fe:ad:ff  
          inet addr:192.168.0.198  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          .... osv ....

Nu borde vi vara redo att testa vårt först Ansible-kommando för att vara säkra på att vi kommer åt målmaskinen från vår utvecklingsmiljö.

### Testa ansible
Innan vi kör igång med playbooks är det sunt att testa så Ansible kommer åt målmiljön. Ansible använder sig av s.k. "Inventory"-filer där man deklarerar grupper och enskilda målmiljöer tillhörande en grupp. I normalfallet letar Ansible efter denna s.k. "hostsw