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
- Centrální kód otevře rodičovský režim na každém zařízení. V repozitáři je jen jeho otisk
  v souboru `centralni-kod.json`; nový soubor vytvoří stránka `centralni-kod.html`.

## Zkoušení dětí (zkratka)

- Dvojklik na šaška vlevo a slovo `zkratka` (okno se samo zavře). Místo NEVÍM je pak tlačítko VÝSLEDEK: ukáže výsledek,
  dalším stiskem (DALŠÍ) přijde nový příklad. Hra jinak běží normálně, ale nikam se nic nezapisuje.
  Při přepnutí bručouna, nastavení nebo NOVÉ HŘE se neptá na ukončení a vrátí se na úvodní „Dáme koulovačku?“.
- Vypne se stejně: dvojklik na šaška a slovo `zkratka`. Také odhlášením nebo znovunačtením stránky.
