### No to zaczynamy!
W pliku **/etc/apt/sources.list** dopisujemy repozytorium backportów:

**deb http://backports.debian.org/debian-backports squeeze-backports main contrib non-free**

I instalujemy jądro i niezbędne oprogramowanie:

**aptitude update**

**aptitude -t squeeze-backports install linux-image-3.2.0-0.bpo.4-486 firmware-atheros**

Oczywiście jeśli Twoja karta nie bazuje na chipsecie Atherosa, zamiast firmware-atheros wpisz właściwą nazwę producenta.
Więcej nie będziemy korzystać z backportów, więc możemy skasować wcześniejszy dopisek i kolejny razodświeżamy repozytoria:
aptitude update
Hostapd jest programem kontrolującym pracę karty WI-FI w trybie punktu dostępu.
aptitude install hostapd
Tworzymy jego plik konfiguracyjny
nano /etc/hostapd/hostapd.conf
i wklejamy zawartość tego pliku.
W pliku /etc/default/hostapd dopisujemy:
DAEMON_CONF="/etc/hostapd/hostapd.conf"
Ponieważ obsługa karty pojawiła się już w systemie, czas na jej konfigurację. W pliku /etc/network/interfaces dopisujemy sekcję:
auto wlan0
iface wlan0 inet static
address 192.168.20.1
netmask 255.255.255.0
network 192.168.20.0
broadcast 192.168.20.255
Adresy ip musisz wpisać właściwe Twojej sieci.

Żeby nie bawić się w ręczne wpisywanie adresów ip w komputerach w sieci lokalnej, warto zainstalować serwer DHCP:
aptitude install isc-dhcp-server
Edytujemy jago plik konfiguracyjny /etc/dhcp/dhcpd.conf i wklejamy zawartość pliku.
Jeszcze tylko dopisujemy do pliku /etc/default/isc-dhcp-server:
INTERFACES="wlan0"
i konfiguracja DHCP zakończona.
Żeby nasz router mógł przekazywać pakiety do sieci, należy w jądrze włączyć tę opcję. Najprościej w pliku /etc/sysctl.conf odszukać linijkę:
#net.ipv4.ip_forward=1
i skasować #.
Tak radzi większość internetowych tutoriali, jednak poprawny (zgodny z dokumentacją) sposób modyfikacji ustawień jądra polega na utworzeniu pliku z rozszerzeniem .conf w folderze /etc/sysctl.d/
nano /etc/sysctl.d/local.conf
net.ipv4.ip_forward=1
Takie podejście znacznie ułatwia cofnięcie się do ustawień "fabrycznych" jeśli za bardzo namieszamy.
Teraz już tylko reboot i włączenie funkcji NAT przez wpisanie w konsoli po restarcie:
iptables -t nat -A POSTROUTING -s 192.168.0.0/16 -o eth0 -j MASQUERADE
