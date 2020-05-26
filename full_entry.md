**Janusz S. Bień: Elektroniczny indeks do słownika Lindego (druga wersja wstępna)**
* * *

* [Powrót do strony głównej](Home.md)
* [Przejście do strony następnej](URL.md)

***
**Opis wyrażeń hasłowych**
* * * 

Wyrażenia hasłowe mogą mieć wersje i warianty, które są objaśnione
niżej, a zapisywane w [identyfikatorze hasła](comment.md) w
komentarzu. Są one używane jeszcze w niewielkim stopniu, częściowo
eksperymentalnie.

W wyrażeniach hasłowych oprócz liter współczesnego języka polskiego
występuje dodatkowo *e pochyłe* (`é`),
por. np. [`szpérka`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=35&zoom=width&showposition=0.5,0.18&highlight=741,2106,166,48),
oraz apostrof (`'`, w standarcie Unicode `APOSTROPHE` `U+0027`)
oznaczający miękkość poprzedzającej spółgłoski,
por. np. [`drab'`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=68&zoom=width&showposition=0.5,0.18&highlight=1705,2159,122,45),
[`wid'ma`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=48&zoom=width&showposition=0.5,0.18&highlight=1691,2149,125,48),
[`żółf'`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=313&zoom=width&showposition=0.5,0.39&highlight=1614,1464,93,39),
`siedm'` (pominięte w indeksie *a tergo*),
[`karp'`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=295&zoom=width&showposition=0.5,0.59&highlight=804,900,117,51),
[`bat'ko`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=280&zoom=width&showposition=0.5,0.48&highlight=472,1349,127,47),
[`Wrocław'`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=313&zoom=width&showposition=0.5,0.18&highlight=1524,2450,187,49). Apostrof
występuje sporadycznie również w wyrazach obcych, niektóre hasła
zawierają łącznik,
np. [`chef-d'oeuvre`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=211&zoom=width&showposition=0.5,0.18&highlight=637,2155,256,46). *E
pochyłe* (`é`) w systemach Linux jest dostępne z klawiatury m.in. z
wykorzystaniem
tzw. [polskiej klawiatury międzynarodowej z martwymi klawiszami](http://marcinwolinski.pl/keyboard/)
projektu
[Marcina Wolińskiego](http://marcinwolinski.pl/keyboard/typokeyb.pdf).



Jeśli w indeksie *a tergo* przy wyrażeniu hasłowym występowały numery
homonimów, to w indeksie elektroniczym hasło homonimiczne jest
powtórzone odpowiednią liczbę razy, a numer homonimu jest podany w
specjalnym polu komentarza.

Hasła słownika z założenia
[pominięte w indeksie *a tergo*](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=4&zoom=width&showposition=0.5,0.56&highlight=280,749,1597,855)
są również pominięte w indeksie elektronicznym (można rozważyć
dodanie ich do indeksu w przyszłości). Hasła pominięte przez przeoczenie, np. [`tywon`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts=&page=3666&zoom=width&showposition=0.5,0.71&highlight=1431,620,149,49), dodajemy przypisując im następujący komentarz: numer strony `999`, numer kolumny `0`, numer wiersza - kolejny numer dodanego hasła, wersja i wariant równe `0`.

Indeks elektroniczny nie pomija żadnych haseł z indeksu *a
tergo*. Jeśli wydaje się, że jakieś hasło jest błędne, to jest ono
zachowane z odpowiednim komentarzem,
por. np. [`skwania`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=22&zoom=width&showposition=0.5,0.51&highlight=851,1038,177,36).
Dodatkowo jest utworzone jest hasło poprawione (w tym wypadku
[`skwama`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=3215&zoom=width&showposition=0.202,0.313&highlight=1000,2028,157,56)),
którego identyfikator różni się od identyfikatora hasła błędnego tylko
numerem wersji: dla tego typu poprawek przeznaczamy numer wersji `1`
(hasło niepoprawne powinno być domyślnie ukryte).

Dość często wyrażenia hasłowe w indeksie *a tergo* i w słowniku różnią
się szeroko rozumianymi diakrytami. Chodzi o pary liter: `ó` i `o`,
`e` i `é`, `ś` i `s`, `ę` i `e` itd. W indeksie elektronicznym hasło
występuje tylko w wersji zgodnej z indeksem *a tergo* (informacja o
rozbieżności czasami jest umieszczona w komentarzu),
por. np. [`chrystobójca`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=399&zoom=width&showposition=0.830,0.780&highlight=1822,681,317,63)
i
[`kapryśnica`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=1135&zoom=width&showposition=0.648,0.483&highlight=1419,1622,250,63). W
przyszłości można rozważyć tworzenie dodatkowych haseł w przypadkach
wątpliwych, np.
[`spółmodlca`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=14&zoom=width&showposition=0.5,0.18&highlight=1585,2439,218,55)
(indeks *a tergo*) i
[`spółmódlca`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=3301&zoom=width&showposition=0.328,0.819&highlight=368,518,274,49)
(słownik),
[`jędykuła`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=48&zoom=width&showposition=0.5,0.18&highlight=460,2013,168,50)
(indeks *a tergo*) i
[`jedykuła`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=1086&zoom=width&showposition=0.560,0.297&highlight=1229,2226,210,56)
(słownik). Dla takich dodatkowych haseł przewidujemy numer wariantu
`1`.

Jeśli w indeksie *a tergo* dokonano modernizacji pisowni, w indeksie
elektronicznym występuje tylko hasło w pisowni zmodernizowanej. W
przyszłości warto rozważyć tworzenie w takich przypadkach dodatkowych
haseł,
np. [`Apolonia`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=23&zoom=width&showposition=0.5,0.72&highlight=385,278,178,49)
i
[`Apollonia`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=155&zoom=width&showposition=0.089,0.637&highlight=105,1130,227,72,ff0000#Linde),
[`ambasada`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=18&zoom=width&showposition=0.5,0.18&highlight=407,2395,202,42)
i
[`ambassada`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=147&zoom=width&showposition=0.615,0.487&highlight=1356,1616,227,64),
[`bigoteria`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=24&zoom=width&showposition=0.5,0.18&highlight=1630,2425,177,49)
i
[`bigoterya`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=241&zoom=width&showposition=0.289,0.818&highlight=589,566,218,47),
[`solenizantka`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=37&zoom=width&showposition=0.5,0.65&highlight=1033,1076,245,43)
i
[`solennizantka`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=3274&zoom=width&showposition=0.889,0.251&highlight=1969,2367,319,52).
Dla takich dodatkowych haseł rezerwujemy numer wariantu `2`.

Jeśli w indeksie *a tergo* sprowadzono wyrażenie hasłowe do formy
podstawowej, to w takiej właśnie formie występuje ono w indeksie
elektronicznym,
np. [`pokundź`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=390&zoom=width&showposition=0.5,0.77&highlight=1626,252,188,43)
(indeks) zamiast
[`pokundziowie`](http://korpusy.klf.uw.edu.pl/djvus/linde/index.djvu?djvuopts&page=2457&zoom=width&showposition=0.129,0.496&highlight=156,1600,309,65,ff0000)
(słownik). W przyszłości można rozważyć tworzenie w takich przypadkach
dodatkowych haseł. Dla takich dodatkowych haseł rezerwujemy numer
wariantu `3`.


Wyrażenia hasłowe wielowyrazowe występują w indeksie elektronicznym w
identycznej formie, jak w indeksie *a tergo*,
por. [`z podełba`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=9&zoom=width&showposition=0.5,0.18&highlight=729,2182,196,53),
[`da, da, da`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=17&zoom=width&showposition=0.5,0.65&highlight=1108,524,215,51),
[`(w) obec`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=69&zoom=width&showposition=0.5,0.18&highlight=336,2437,173,48).
Dla haseł z nawiasami utworzono dodatkowo wersje bez nawiasów, np. `w
obec` (oznaczając je numerem wersji `1`).

Eksperymentalne dla haseł wielowyrazowych utworzono dodatkowo warianty
dla ich ważniejszych członów, np. `hor` i `la` dla
[`hor la la`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=46&zoom=width&showposition=0.5,0.45&highlight=444,1098,150,30),
lecz tylko `nienagła` dla
[`z nienagła`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=47&zoom=width&showposition=0.5,0.62&highlight=1076,959,204,39);
są one oznaczone numerem wariantu `4`, a numer wersji jest jest w
takich wypadkach wykorzystywany jako numer kolejny członu w wyrażeniu.

Występujące w słowniku wyrażenia hasłowe z błędami drukarskimi,
np. `PRZECHACHADZKA` zamiast `przechadzka`, warto w przyszłości
traktować również jako warianty haseł. Rezerwujemy dla nich numer `9`.

***
* [Powrót do strony głównej](Home.md)
* [Przejście do strony następnej](URL.md)
