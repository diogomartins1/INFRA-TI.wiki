### ## ***** O CARACTER ";" SEPARA OS TIPOS DE COMANDOS SIMILARES

Lista todas as informações de hardware  
**dmidecode**  

Lista as partições de disco.  
**fdisk -l; sfdisk -l; parted -l; df -h**

Informa a memória RAM em uso.  
**free -l** ; **cat /proc/meminfo**  

Desabilita o firewall.  
**systemctl disable firewalld**  

Encerra o serviço firewall.  
**systemctl stop firewalld**  

Serviço NTP (Network Time Protocol)  
Instalação: **yum install ntp**  
 **vi /etc/ntp.conf**  
 Editar as linhas de servidores  
 server 192.168.10.241  
 server a.st1.ntp.br  
 server b.st1.ntp.br  
 server c.st1.ntp.br  
 server d.st1.ntp.br  
  
Verificar o status de sincronização dos pares NTP e a hora do seu sistema  
**ntpq -p; date -R**
  
Forçar sincronização com os endereços:  
ntpdate -q 192.168.10.241 a.st1.ntp.br b.st1.ntp.br c.st1.ntp.br 
 d.st1.ntp.br
 service ntpd stop
 service ntpd start