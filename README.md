# Kouzelné počty

Matematická koulovačka pro děti: sčítání, odčítání, násobení a dělení zpaměti.
Šašek se koulí se šesti bručouny; každý správný výsledek je zásah.

Hra je jeden soubor `index.html`, stačí ho otevřít v prohlížeči.

## Počet příkladů

- V sadě je 5, 10 nebo 15 příkladů. Každý počet má vlastní výsledky, hvězdičky i pořadí.
- Hvězdičky: 15 příkladů zlatá, 10 stříbrná, 5 jen obrys. V Tréninku jsou rekordy seřazené v tomto pořadí.
- Šašek se vzdá (a sada se nezapíše) po 3 NEVÍM z 5, 6 z 10 a 8 z 15 příkladů.
- Z nedohrané sady (vzdané nebo ukončené) se ukládají jen chyby pro Trénink, ne rekord, hvězdičky ani čas. Nepočítá se sada ukončená při prvním příkladu, pokud v něm ještě nebyl napsaný chybný výsledek.

## Více dětí a rodičovský přístup

- Dokud rodič nezaloží žádné dítě, hra běží bez přihlašování (nahoře je „Nepřihlášený“) a výsledky i trénink
  ukládá a ukazuje. Po založení prvního dítěte nepřihlášené výsledky zmizí a dítě začíná od nuly.
- Rodičovský přístup: dvojklik na bručouna vpravo. Poprvé se nastaví rodičovský kód.
- PIN dítěte má vždy 4 číslice, rodičovský kód 6 číslic; víc se do pole napsat nedá. Rodičovský režim slouží
  jen ke správě, kdo chce hrát (i rodič), přihlásí se jako dítě.
- V rodičovském režimu se zakládají děti s PINem; pak se každé dítě přihlašuje svým PINem
  a výsledky má zvlášť. Mazat výsledky může jen rodič.
- Po otevření hry je nahoře vždy „Nepřihlášený“ a hraje se dál tam, kde naposledy skončil nepřihlášený.
  Jsou-li založené děti, je pod nápisem tlačítko Přihlásit: jména pod sebou, PIN, a dítě má své výsledky
  i nastavení (počet příkladů, číslice, zápis, bručoun). Rozehraný příklad se nepamatuje.
- Pevný rodičovský kód autora je přímo v `index.html` (jen jako otisk) a otevře rodičovský režim vždy a na každém zařízení,
  i když je rodičovský kód zamčený.
- Centrální kódy jsou dva, oba otevřou rodičovský režim na každém zařízení a na velikosti písmen nezáleží.
  Jeden z nich je zároveň mazací (viz níže). V repozitáři jsou jen jejich otisky v souboru `centralni-kod.json`; nový soubor vytvoří stránka `centralni-kod.html` (mazací kód zachová).

## Vymazání všeho

- Dvojklik na šaška vlevo a mazací kód: bez ptaní vymaže na tomto zařízení všechno (výsledky, Trénink, hvězdičky,
  nastavení, děti s PINy i rodičovský kód) a hra začne jako úplně poprvé. Nejde to vrátit.

## Zkoušení dětí (zkratka)

- Dvojklik na šaška vlevo a slovo `zkratka` (okno se samo zavře). Místo NEVÍM je pak tlačítko VÝSLEDEK: ukáže výsledek,
  dalším stiskem (DALŠÍ) přijde nový příklad. I tyto příklady se počítají, po nastaveném počtu (5, 10, 15) sada skončí. Hra jinak běží normálně, ale nikam se nic nezapisuje.
  Při přepnutí bručouna, nastavení nebo NOVÉ HŘE se neptá na ukončení a vrátí se na úvodní „Dáme koulovačku?“.
- Vypne se stejně: dvojklik na šaška a slovo `zkratka`. Také odhlášením nebo znovunačtením stránky.
