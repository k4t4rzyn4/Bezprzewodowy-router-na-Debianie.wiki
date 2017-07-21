Firewall – konfiguracja iptables

 

Jeżeli udało się nam już skonfigurować kartę sieciową, i kiedy już mamy połączenie z siecią lokalną

lub z Internetem czas najwyższy, aby się trochę ukryć przed innymi lub jak kto woli zabezpieczyć.

Potrzebny do tego nam będzie program iptables następca popularnego ipchains.

Jest on na standardowym wyposażeniu Linuksów z jądrem 2.4 i wyższych.

W jądrze przechodzimy do gałęzi:

           Device Drivers  --->

                        Networking support  --->       

                                   Networking options  --->

                                               Network packet filtering (replaces ipchains)  --->

                                                           IP: Netfilter Configuration  --->

i zaznaczamy interesujące nas opcje.

Instrukcję kompilacji jądra znajdziecie w rozdziale 4.

Niestety PLD w wersji 1.0 ra nie posiada pakietów iptables.

Musimy zainstalować je ze źródeł.

[Przysporzyło nam to nie lada kłopotu zanim znaleźliśmy dobre rozwiązanie ]       

 

Ściągamy źródełka i przenosimy je do katalogu /usr/src

 

                  #cp iptables-1.2.11.tar.bz2 /usr/src

 

Rozpakowujemy:

 

                  #tar –xjvf iptables-1.2.11.tar.bz2

 

Czas na kompilacje i instalacje:

 

                   #cd iptables-1.2.11

                   #make KERNEL_DIR=/usr/src/linux-2.4.26

                   #make install KERNEL_DIR=/usr/src/linux-2.4.26

 

Teraz mamy nowego iptables który znajduje się w /usr/local/sbin/iptables

Jeżeli działa nasz upragniony program możemy zabrać się do pracy.

[Więcej szczegółów o instalacji iptables dział 6]

Jak rozchodzą się pakiety ??

 
![](http://www.physd.amu.edu.pl/~m_jurga/pld/firewall/Firewall_pliki/image002.jpg)
 

 

Jądro rozpoczyna pracę z trzema predefiniowanymi listami reguł w tabeli filtrującej.

Są to łańcuchy:

- INPUT (wejściowy),

- OUTPUT (wyjściowy) 

- FORWARD (przekazujący).

Każdy pakiet docierający do hosta jest sprawdzany pod kątem miejsca przeznaczenia.

Na tej podstawie kernel decyduje, czy ma zostać przekazany do sieci położonej gdzieś dalej czy skierowany do niego samego.

Pakiet skierowany do tego komputera pozostaje "przetrawiony" przez reguły łańcucha INPUT.

Jeżeli jego obecność zostanie tu zaakceptowana, pakiet będzie dopuszczony do procesu, do którego został skierowany.

W przeciwnym wypadku zostanie odrzucony.

Jeżeli posiadasz włączone przekazywanie pakietów i pakiet jest przeznaczony dla innego interfejsu sieciowego,

pakiet przechodzi przez zestaw reguł łańcucha FORWARD. Reguły łańcucha zadecydują, czy może zostać przesłany dalej czy zostać odrzucony.

Procesu uruchamiane na naszym hoście także mogą być źródłem pakietów wydostających się do Internetu.

Takie pakiety przechodzą przez łańcuch OUTPUT. Po akceptacji docierają do interfejsu sieciowego.

 

Podstawowe operacje na łańcuchach.

 

-P        - zmiana zasady dla wbudowanego łańcucha

-L        - listowanie reguł w łańcuchu

-F        - wyczyszczenie reguł z łańcucha

-A        - dodanie nowej reguły do łańcucha

-I         - wstawienie reguły do łańcucha na określoną pozycję

-R        - wymiana reguły na określonej pozycji

-D        - skasowanie reguły

-X        - skasowanie pustego łańcucha

-Z        - zerowanie liczników w łańcuchu

 

Opcje filtrowania.

 

-p         -użycie reguły dla konkretnego protokołu

-s         -określenie adresu źródłowego pakietu

-d         -określenie adresu docelowego pakietu

-i          -określenie interfejsu sieciowego

--sport             -określenie portu źródłowego 

--dport             -określenie portu docelowego

 

            -j          - określa co należy wykonać z pakietem pasującym do reguły

 

Możliwe stany dla –j to:

 

            DENY

            ACCEPT

            DROP

            RETURN

 

[Uwaga: Wielkość liter ma znaczenie!!!]

 

Oczywiście to nie są wszystkie reguły – patrz man iptables J

Iptables, w porównaniu ze Ipchains posiada rozbudowane możliwości kontroli bitów pola KOD z nagłówka TCP.

O ile Ipchains wykorzystywał tylko kontrolę bitu SYN, to Iptables może kontrolować zawartość wszystkich sześciu bitów tj.:

 

URG, SYN, PSH, FIN, ACK, RST.

 

Numery portów z jakich korzystają poszczególne protokoły możemy odnaleźć w pliku /etc/services 

Najpopularniejsze z nich to:

 

port
	

protokół
	

aplikacja

7
	

tcp/udp
	

echo

20
	

tcp/udp
	

ftp-data

21
	

tcp/udp
	

ftp

22
	

tcp/udp
	

ssh

23
	

tcp/udp
	

telnet

25
	

tcp
	

smtp

53
	

tcp/udp
	

DNS

80
	

tcp/udp
	

WWW

110
	

tcp/udp
	

pop3

113
	

tcp
	

auth.

119
	

tcp
	

NNTP

443
	

tcp/udp
	

SSL

 

W iptables mamy jeszcze bardzo ważną opcję:

 

 –m state

 

Umożliwia ona analizę śledzenie połączeń ip_conntrack i ip_conntrack_ftp.

Stany, które można sprawdzać to:

 

            NEW                          (NOWY) - pakiet tworzący nowe połączenie;

ESTABLISHED        (NAWIĄZUJĄCY) - pakiet należący do istniejącego połączenia;

RELATED                 (ZWIĄZANY) - pakiet związany z połączeniem już ustanowionym, ale nie będący jego częścią;

INVALID                  (BŁĘDNY) - pakiet błędny lub nie do zidentyfikowania

 

Aby to wyjaśnić posłużymy się konkretnym przykładem. Chcemy, aby nasz firewall udostępniał innym serwer ftp.

Najprościej zrobić to tak:

 

            iptables –A INPUT –p tcp --dport 20:21 –j ACCEPT

 

Jednak w ten sposób dostęp mają użytkownicy pracujący  w trybie passive off .

Korzystając z flagi –m możemy udostępnić ftp dla użytkowników pasywnych.

           

            iptables –A INPUT -m state --state ESTABLISHED, RELATED –j ACCEPT

 

Nie sposób wymienić wszystkich opcji iptables i możliwości ustawień.

Każdy administrator musi dopasować firewalla do swoich potrzeb. 