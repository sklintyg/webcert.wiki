# Komma igång med ansible på egen virtuell maskin

### Grundförutsättningar

+ Ansible installerat
+ Linuxburk (Debian/RedHat) tillgänglig. Använd med fördel t.ex. Virtualbox + Vagrant för enkel hantering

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

Ansible kan även jobba med lösenord vad det verkar men nycklar är att föredra.