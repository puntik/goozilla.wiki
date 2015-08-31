# Developer rules

## zadna todo
pokud je potreba, pouzije se anotace @todo spolu s cislem tasku, pod kterym je vedeny v amande

## veskere kody v psr2
veskere kody budou v syntaxi psr2 (s moznou vyjimkou  tabulatoru na zacatku radek, kde psr predepisuje 4 mezery)

### deklarace use
jedna deklarace = jeden use, zadne retezeni nebo odradkovani (psr2 - bod 3)

## github - config.local.neon do githuby nepatri
misto toho je potreba udelat neco jako config.local.neon.example jako ukazku a kazdy si to nastavi podle potreby

## pozor na bludna cisla
vsiml jsem si, ze se casto pouzivaji absolutni konstanty, neni to uplne dobra practice. Vyvarujme se ji proto definovani const nebo private promennych.

## lokalizace (forms/partnerformfactory)
Zadne nelokalizovatelne texty v kodu, vsechno pres gettext nebo neco ekvivalentniho

## komentare
komentovat, komentovat, komentovat