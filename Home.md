**Elektroniczne indeksy do słownika Lindego**
* * *

# Podstawowe informacje

Repozytorium jest przeznaczone dla indeksów do słownika Lindego,
aktualnie zawiera ich kilka - patrz [Elektroniczne indeksy
leksykograficzne i
djview4poliqarp](https://www.slideshare.net/jsbien/jsb-i-linde181001ipi-117452985);
ważne informacje znajdują się również w pliku `Uaktualnienia-wiki.txt`.

Poniżej omówiony jest tylko podstawowy indeks, dla którego było one
pierwotnie przeznaczone, mianowicie

> Elektroniczny indeks haseł do słownika Lindego (druga wersja wstępna)


Elektroniczny indeks stanowi utwór pochodny w stosunku do opracowania:

> Renata Grzegorczykowa, Zofia Kurzowa, Jadwiga Puzynina  
> Witold Doroszewski (redaktor)  
> **Indeks *a tergo* do Słownika języka polskiego S. B. Lindego**  
> Wydawnictwa Uniwersytetu Warszawskiego  
> Warszawa 1965  
Dygitalizacja dostępna pod adresem [http://ebuw.uw.edu.pl/publication/339849](http://ebuw.uw.edu.pl/publication/339849) (wcześniej http://wbl.klf.uw.edu.pl/19/).  


> Tworzenie utworów pochodnych jest możliwe dzięki udostępnieniu
> oryginalnego utworu na swobodnej licencji, za co serdeczne
> podziękowania należą się wszystkim aktualnym właścicielom praw
> autorskich do indeksu *a tergo*: **Renacie Grzegorczykowej, Agnieszce Kurz, Andrzejowi Kurzowi, Jadwidze Puzyninie, Janowi Doroszewskiemu, Urszuli Doroszewskiej**. Podziekowania należą się również **Ryszardowi Burkowi**, dyrektorowi Wydawnictw Uniwersytetu Warszawskiego, który szybko potwierdził brak praw Wydawnictw do utworu.

Początkowe etapy przygotowania indeksu elektronicznego były częściowo
finansowane przez projekt [IMPACT](http://bc.klf.uw.edu.pl/215/).


# Licencja #

Indeks dostępny jest na licencji

> ** Creative Commons  
Uznanie autorstwa, Na tych samych warunkach**  
(por. [http://creativecommons.org/licenses/by-sa/3.0/pl/](http://creativecommons.org/licenses/by-sa/3.0/pl/))


Oznacza to w skrócie:

**Wolno**

* kopiować i rozpowszechniać utwór,
*  tworzyć i rozpowszechniać utwory zależne (pochodne),

**pod warunkiem**

  * oznaczenia autorstwa
  * rozpowszechniania utworu oryginalnego i utworów zależnych tylko na
        zasadach takiej samej licencji.

# Korzystanie z elektronicznego indeksu

Obecnie najwygodniej korzystać z indeksu za pomocą programu
[djview4poliqarp](djview4poliqarp) (opracowanego w ramach projektu
[*Narzędzia dygitalizacji tekstów na potrzeby badań
filologicznych*](https://github.com/jsbien/ndt)) przeznaczonego
m.in. do przeglądania dygitalizacji drugiego wydania słownika Lindego
udostępnianej razem z wyszukiwarką przez [Katedrę Lingwistyki
Formalnej](http://www.klf.uw.edu.pl/) [Uniwersytetu
Warszawskiego](http://www.uw.edu.pl/); obecnie wyszukiwarka ta jest
utrzymywana przez [Fundację Języka
Polskiego](https://www.facebook.com/FundacjaJezykaPolskiego/) pod
adresem https://szukajwslownikach.uw.edu.pl/, a wspomniana
dygitalizacja jest bezpośrednio dostępna pod adresem

https://djvu.szukajwslownikach.uw.edu.pl/

Indeks może być jednak wykorzystywany do innych celów i w inny sposób.

Aktualnie rekomendowaną formą powoływania się na elektroniczny indeks w publikacjach
naukowych jest cytowanie artykułu

> Janusz S. Bień  
 Kwartalnik Językoznawczy 2015/ 3-4 (23-24) [wyd. 2018], s. 1-20. 
 DOI: 10.14746/kj.2015.3-4.1. ISSN 2081-5441 

>[http://kwartjez.amu.edu.pl/teksty/teksty2015_3-4_23-24/Bien.pdf](http://kwartjez.amu.edu.pl/teksty/teksty2015_3-4_23-24/Bien.pdf)

lub referatu

> Janusz S. Bień  
**Elektroniczny indeks do słownika Lindego (wersja wstępna)**  
V Glosa do leksykografii polskiej  
Instytut Języka Polskiego Uniwersytetu Warszawskiego  
Warszawa, 18-19 września 2014~r.

>[https://www.slideshare.net/jsbien/elektroniczny-indeks-do-sownika-lindego](https://www.slideshare.net/jsbien/elektroniczny-indeks-do-sownika-lindego)

>(wcześniej
>[http://bc.klf.uw.edu.pl/379](http://bc.klf.uw.edu.pl/379))

![Zrzut ekranu djview4poliqarp](https://bitbucket.org/jsbien/ilindecsv/wiki/Przechachadzka_z_komentarzem.png){Program *djview4poliqarp* - porównanie wyszukiwania za pomocą kwerendy i indeksu}

# Format indeksu #

Wersja 2 programu *djview4poliqarp* stosuje format, mający dodatkowe
opcjonalne pole *opis*.

Indeks ma postać pliku CSV (*Comma Separated Values*) ze średnikiem
jako separatorem pól.

Reprezentacja znaków piśmiennych jest zgodna ze standardem
[Unicode](http://www.unicode.org) i formatem UTF-8.

Każdy wiersz zawiera trzy pola:

1. [Wyrażenie hasłowe](full_entry), które w ogólnym wypadku może
   być wielowyrazowe i zawierać znaki nieliterowe.

2. [Adres wyrażenia hasłowego](URL) w dygitalizacji słownika
   udostępnionej przez [Katedrę Lingwistyki
   Formalnej](http://www.klf.uw.edu.pl/) [UW](http://www.uw.edu.pl/);
   **pewna liczba haseł nie ma jeszcze wypełnionego tego pola**.

3. [Komentarz](comment). (We wcześniejszej wersji programu
   [djview4poliqarp](djview4poliqarp) komentarz zaczynający się od
   wykrzyknika powodował ukrycie hasła przez program, tzn. było ono
   wyświetlane dopiero po wyborze odpowiedniej opcji.)

# Warianty indeksu

Pierwsza wersja indeksu została sporządzona dla udostępnionych w 2010
r. tzw. [starych
skanów](https://djvu.szukajwslownikach.uw.edu.pl/linde/), których
jakość niestety nie była zadowalająca. W październiku 2016 r. został
udostępniony indeks do tzw. [nowych
skanów](https://djvu.szukajwslownikach.uw.edu.pl/linde-t/); nazwy
nowego indeksu zaczynają się od napisu `Linde600dpi`.

Przed skorzystaniem z indeksu należy uaktualnić adresy skanów!

Aktualnie wszelkie poprawki są nanoszone tylko na indeks do nowych
skanów.

Historia zmian jest dostępna
[tutaj](https://github.com/jsbien/iLindeCSV/commits/master).

# Zastosowania

* [Zastosowania dydaktyczne](didactics)

# Przykłady

* [Przykładowe zrzuty ekranów (starsza wersja programu)](screens)

Zrzuty zostały wykonane dla maszyny wirtualnej dostępnej
[tutaj](https://clarin-pl.eu/dspace/handle/11321/468).
