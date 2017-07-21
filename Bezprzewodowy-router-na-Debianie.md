### No to zaczynamy!
W pliku **/etc/apt/sources.list** dopisujemy repozytorium backportów:

**deb http://backports.debian.org/debian-backports squeeze-backports main contrib non-free**

I instalujemy jądro i niezbędne oprogramowanie:

**aptitude update**

**aptitude -t squeeze-backports install linux-image-3.2.0-0.bpo.4-486 firmware-atheros**

Oczywiście jeśli Twoja karta nie bazuje na chipsecie Atherosa, zamiast firmware-atheros wpisz właściwą nazwę producenta.
Więcej nie będziemy korzystać z backportów, więc możemy skasować wcześniejszy dopisek i kolejny raz odświeżamy repozytoria:

**aptitude update**

**Hostapd** jest programem kontrolującym pracę karty WI-FI w trybie punktu dostępu.

**aptitude install hostapd**

Tworzymy jego plik konfiguracyjny:

**nano /etc/hostapd/hostapd.conf**

i wklejamy zawartość:

**# tego i następnego zazwyczaj nie trzeba zmieniać**

**interface=wlan0**

**driver=nl80211**

**ssid=Nazwa-SSID**

**# jeśli podamy nazwę kraju, wówczas karta przystosuje swoją moc**

**# do dopuszczalnej w danym kraju**

**country_code=PL**

**# poniższe wpisujemy, jeśli wpisaliśmy powyższe ;-)**

**ieee80211d=1**

**# tryb 54g**

**hw_mode=g**

**# numer kanału**

**channel=11**

**# sposób autoryzacji**

**# 0 autryzacja otwarta**

**# 1 za pomocą współdzielonego klucza**

**auth_algs=1**

**# 1 ukryj SSID**

**# 2 pokaż SSID (kodowanie w ASCII)**

**# 0 nie ukrywaj SSID**

**ignore_broadcast_ssid=0**

**# szyfrowanie**

**# 1 WPA**

**# WPA2**

**wpa=2**

**wpa_passphrase=hasło-dostępu-do-sieci**

**# szczegóły szyfrowania, jeśli nie musisz to nie zmieniaj (chyba, że wiesz co robisz)**

**# szczegóły tutaj:**

**# http://hostap.epitest.fi/gitweb/gitweb.cgi?p=hostap.git;a=blob_plain;f=hostapd/hostapd.conf**

**# ale jak to z linuksową dokumentacją, odrobinę nieaktualna ;-)**

**wpa_key_mgmt=WPA-PSK**

**wpa_pairwise=TKIP CCMP**

**rsn_pairwise=TKIP CCMP**

**# zmniejszenie częstotliwości logowania. Istotne przy instalacji systemu na pamięci flash**

**logger_syslog=4**

**logger_syslog_level=4**

**logger_stdout=4**

**logger_stdout_level=4**

W pliku **/etc/default/hostapd** dopisujemy:

**DAEMON_CONF="/etc/hostapd/hostapd.conf"**

Ponieważ obsługa karty pojawiła się już w systemie, czas na jej konfigurację.
W pliku **/etc/network/interfaces** dopisujemy sekcję:

**auto wlan0**

**iface wlan0 inet static**

**address 192.168.20.1**

**netmask 255.255.255.0**

**network 192.168.20.0**

**broadcast 192.168.20.255**

!!!Adresy ip musisz wpisać właściwe Twojej sieci!!!.

Żeby nie bawić się w ręczne wpisywanie adresów ip w komputerach w sieci lokalnej, warto zainstalować serwer DHCP:

**aptitude install isc-dhcp-server**

Edytujemy jago plik konfiguracyjny **/etc/dhcp/dhcpd.conf** i wklejamy zawartość:.

**#konfiguracja sieci LAN**

**#zamiast example.com wpisz nazwę domeny w której znajdują się Twoje komputery**

**option domain-name "example.com";**

**#adresy serwerów DNS**

**option domain-name-servers 208.67.222.222, 208.67.220.220;**

**#adres routera, czyli adres karty na którym działa serwer DHCP**

**#w naszym przypadku karty wifi**

**option routers 192.168.20.1;**

**#czas ważności przydzielonego adresu ip w sekundach**

**default-lease-time 3600;**

**#subnet: adres sieci LAN i maska sieciowa**

**subnet 192.168.20.0 netmask 255.255.255.0 {**

**#zakres adresów jakie będzie przydzialał serwer DHCP**

**range 192.168.20.2 192.168.20.20;**

**#poniżej opcjonalne przyznawanie adresów ip na stałe wybranym komputerem**

**#stałe adresy muszą być spoza puli dynamicznej**

**host komputer_1 {**
       **hardware ethernet 00:30:4F:34:EC:A1;**
       **fixed-address  192.168.20.41;**
   **}**

   **host kompunter_2 {**
       **hardware ethernet 00:0B:6A:86:1C:0D;**
       **fixed-address  192.168.20.42;**
   **}**

   **host komputer_3 {**
       **hardware ethernet 00:4F:4E:14:CE:1F;**
       **fixed-address  192.168.20.43;**
   **}**
**}**


Jeszcze tylko dopisujemy do pliku **/etc/default/isc-dhcp-server**:

**INTERFACES="wlan0"**

i konfiguracja DHCP zakończona.

Żeby nasz router mógł przekazywać pakiety do sieci, należy w jądrze włączyć tę opcję.
Najprościej w pliku **/etc/sysctl.conf** odszukać linijkę:

**#net.ipv4.ip_forward=1**

i skasować **#**.

Tak radzi większość internetowych tutoriali, jednak poprawny (zgodny z dokumentacją) sposób modyfikacji ustawień jądra polega na utworzeniu pliku z rozszerzeniem .conf w folderze /etc/sysctl.d/
nano /etc/sysctl.d/local.conf
net.ipv4.ip_forward=1
Takie podejście znacznie ułatwia cofnięcie się do ustawień "fabrycznych" jeśli za bardzo namieszamy.

Teraz już tylko **reboot** i włączenie funkcji NAT przez wpisanie w konsoli po restarcie:

**iptables -t nat -A POSTROUTING -s 192.168.0.0/16 -o eth0 -j MASQUERADE**


Mój dom, moja twierdza
Podstawowym środkiem bezpieczeństwa każdego routera jest firewall.
Poniżej nie będę starał się opisać zasady konfiguracji iptables bo to temat zbyt obszerny a jedynie przedstawię szkic skryptu filtra pakietów odpowiedni moim zdaniem dla routera.
Na początek tworzymy tworzymy plik zawierający regułki dla IPv4 czyli to czego używamy na codzień:
nano /usr/local/bin/firewall
Dlaczego akurat w tym miejscu? Ponieważ w systemach uniksowych, folder /usr/local/ jest właściwym miejscem na programy spoza systemu bazowego o czym niestety twórcy "Linuksów" zapomnieli.
Ponieważ lista reguł iptables jest dosyć długa, dla wygody Twojej i mojej zamieściłem ją w tym pliku.
Następnie zmieniamy prawa dostępu do skryptu:
chown root:root /usr/local/bin/firewall
i dajemy prawo do uruchamiania:
chmod u+x /usr/local/bin/firewall
Skrypt wczytamy wydając polecenie:
firewall
Jeśli okaże się, że firewall zablokował Ci dostęp do routera, wystarczy go zresetować aby przywrócić do niego dostęp. Jeśli wszystko jest w porządku, kopiujemy go do folderu z którego będzie automatycznie uruchamiany podczas startu systemu.
cp /usr/local/bin/firewall /etc/network/if-pre-up.d/firewall
Wszystkie skrypty znajdujące się w tym folderze zostaną wykonane PRZED uruchomieniem sieci co w przypadku firewalla jest zdecydowanie dobrym pomysłem.
Mało kto pamięta o przygotowaniu firewalla dla IPv6, ponieważ jest jeszcze bardzo rzadko używany, mimo to wiele demonów uruchamianych w systemach unixowych nasłuchuje na adresach IPv4 oraz IPv6. Przezorny zawsze zabezpieczony więc i my się przygotujmy. Podobnie jak wcześniej, tworzymy plik:
nano /etc/network/if-pre-up.d/ip6firewall
Wklejamy zawartość (pod warunkiem, że naprawdę nie korzystamy z IPv6):
#!/bin/sh
IPTABLES=/sbin/ip6tables
# kasowanie starych zasad i ustawianie domyślnych reguł w łańcuchach jako DROP
echo "[+] Kasowanie starych reguł..."
$IPTABLES -F
$IPTABLES -X
$IPTABLES -P INPUT DROP
$IPTABLES -P OUTPUT DROP
$IPTABLES -P FORWARD DROP
$IPTABLES -t mangle -P PREROUTING DROP
$IPTABLES -t mangle -P POSTROUTING DROP
I nadajemy odpowiednie prawa:
chown root:root /etc/network/if-pre-up.d/ip6firewall
chmod u+x /etc/network/if-pre-up.d/ip6firewall
Firewall gotowy, to teraz zajmiemy się pozostałymi usługami działającymi na naszym routerze.
Na początek serwer SSH. Domyślnie uruchamiany jest w Debianie z prawem do logowania się roota co jest wysoce niewskazane. Otwieramy plik /etc/ssh/sshd_config i linijkę
PermitRootLogin yes
poprawiamy na
PermitRootLogin no
/etc/init.d/ssh restart
Logowanie się za pomocą kluczy dramatycznie zwiększa bezpieczeństwo serwera SSH. Jak to zrobić opisałem tutaj.
Przystawmy szklankę do ściany...
Domyślnie Debian uruchamia kilka usług. Są to serwery ssh,exim4, portmap i rpc.bind. Żeby dowiedzieć się jakie usługi nasłuchują w sieci, wydajemy polecenie:
netstat -untap
SSHD jest raczej niezbędny. Exim nasłuchuje na pętli zwrotnej lo więc jest nieszkodliwy. Reszta do niczego nam się nie przyda a do tego pod względem bezpieczeństwa cieszy się raczej wątpliwą sławą. Wobec tego wyłączymy im automatyczny start razem z systemem.
update-rc.d nfs-common remove
update-rc.d rpc.statd remove
update-rc.d portmap remove

Jeszcze tylko zmieniamy klika ustawień jądra dopisując do pliku /etc/sysctl.d/local.conf kilka linijek:
net.ipv4.conf.default.rp_filter=1
net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
Wydajemy polecenie:
sysctl -p /etc/sysctl.d/local.conf
Router powinien działać i być jako tako zabezpieczony.