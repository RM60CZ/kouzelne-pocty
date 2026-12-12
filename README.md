# Kouzelné počty

Matematická koulovačka pro děti: sčítání, odčítání, násobení a dělení zpaměti.
Šašek se koulí se šesti bručouny; každý správný výsledek je zásah.

Hra je jeden soubor `index.html`, stačí ho otevřít v prohlížeči.

## Více dětí a rodičovský přístup

- Dokud rodič nezaloží žádné dítě, hra běží bez přihlašování (nahoře je „Nepřihlášený“) a výsledky i trénink
  ukládá a ukazuje. Po založení prvního dítěte nepřihlášené výsledky zmizí a dítě začíná od nuly.
- Rodičovský přístup: dvojklik na bručouna vpravo. Poprvé se nastaví rodičovský kód.
- V rodičovském režimu se zakládají děti s PINem; pak se každé dítě přihlašuje svým PINem
  a výsledky má zvlášť. Mazat výsledky může jen rodič.
- Centrální kódy jsou dva, oba otevřou rodičovský režim na každém zařízení a na velikosti písmen nezáleží.
  Jeden z nich je zároveň mazací (viz níže). V repozitáři jsou jen jejich otisky v souboru `centralni-kod.json`; nový soubor vytvoří stránka `centralni-kod.html` (mazací kód zachová).

## Vymazání všeho

- Dvojklik na šaška vlevo a mazací kód: bez ptaní vymaže na tomto zařízení všechno (výsledky, Trénink, hvězdičky,
  nastavení, děti s PINy i rodičovský kód) a hra začne jako úplně poprvé. Nejde to vrátit.

## Zkoušení dětí (zkratka)

- Dvojklik na šaška vlevo a slovo `zkratka` (okno se samo zavře). Místo NEVÍM je pak tlačítko VÝSLEDEK: ukáže výsledek,
  dalším stiskem (DALŠÍ) přijde nový příklad. Hra jinak běží normálně, ale nikam se nic nezapisuje.
  Při přepnutí bručouna, nastavení nebo NOVÉ HŘE se neptá na ukončení a vrátí se na úvodní „Dáme koulovačku?“.
- Vypne se stejně: dvojklik na šaška a slovo `zkratka`. Také odhlášením nebo znovunačtením stránky.
