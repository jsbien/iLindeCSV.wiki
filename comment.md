**Janusz S. Bień: Elektroniczny indeks do słownika Lindego (druga wersja wstępna)**
* * *

* [Powrót do strony głównej](Home.md)
* [Powrót do strony poprzedniej](URL.md)

***
**Opis komentarzy**
***

Dla haseł indeksu elektronicznego komentarz zawiera następujące pola:

1. Wskaźnik ukrycia hasła (`!`) lub spacja
2. Numer homonimu, spacja dla haseł niehomonimicznych
3. Blok informacji sformalizowanej ujętej w podwójne dwukropki:

       1. Identyfikator hasła
       2. Wybrane informacje z indeksu *a tergo*

4. Właściwy komentarz. Jeśli wyrażenie hasłowe indeksu różni się od
   zapisu w słowniku, warto w komentarzu umieścić oryginalny zapis ze
   słownika.

Przykład:

>     `ugwieścić`...` ::151-2-47-0-0-0 __ _ ()_::  UGWIESZCZĘ
>     `wpółświęty`...`::354-3-06-0-0-0 __ _ ()_::  WPÓŁŚWIĘTA`

Identyfikator hasła składa się z następujących członów połączonych
łącznikiem (`-`):

1. Numer strony w indeksie *a tergo*.
2. Numer łamu (kolumny) w indeksie *a tergo*.
3. Numer wiersza w łamie w indeksie *a tergo*.
4. Numer homonimu w sensie indeksu *a tergo* lub `0`.
5. Numer wariantu hasła (patrz [opis wyrażeń hasłowych](full_entry.md)).
6. Numer wersji wariantu hasła (patrz [opis wyrażeń hasłowych](full_entry.md)).

Informacje z indeksu *a tergo* mają następującą postać:

1. Znak `s` dla podhaseł,
   np. [`chaba`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=9&zoom=width&showposition=0.5,0.18&highlight=424,2056,106,34),
   dla haseł znak `_`.
2. Dla podhaseł typu *ad* i *zob.* odpowiednio `a`, `d` lub `z`,
   np. [`zamięszka`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=45&zoom=width&showposition=0.5,0.59&highlight=293,1079,259,48),
   [`leda`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=17&zoom=width&showposition=0.5,0.18&highlight=1546,1918,175,44),
   [`teorban`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=9&zoom=width&showposition=0.5,0.71&highlight=719,496,223,45);
   dla podhaseł typu komentarza znak `k`,
   np. [`pod-zierać`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts&page=93&zoom=width&showposition=0.5,0.24&djvuopts&highlight=1106,1761,209,54);
   w innych przypadkach znak `_`.
3. Dla
   tzw. [haseł wewnętrznych](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=7&zoom=width&showposition=0.5,0.18&highlight=246,2178,1448,132)
   znak `*`,
   np. [`sampierzyca`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=16&zoom=width&showposition=0.5,0.51&highlight=1554,1269,245,51);
   w innych przypadkach znak `_`.
4. Dla
   tzw. [haseł odtworzonych](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=6&zoom=width&showposition=0.5,0.8&highlight=639,537,1116,81)
   znaki `()`,
   np. [`poprężnica`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=13&zoom=width&showposition=0.5,0.18&highlight=1475,2189,230,51);
   w innych przypadkach znaki `__`.
5. Znak `!` jeśli występował on przy haśle w indeksie *a tergo*
   (dotyczy tylko dwóch haseł:
   [`wyżżonąć`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=131&zoom=width&showposition=0.5,0.18&highlight=717,1980,203,85),
   [`pogrzębić`](http://wbl.klf.uw.edu.pl/19/1/iiLinde.djvu?djvuopts=&page=148&zoom=width&showposition=0.5,0.57&highlight=791,812,229,65));
   w innych przypadkach znak `_`.

***
* [Powrót do strony głównej](Home.md)
* [Powrót do strony poprzedniej](URL.md)
