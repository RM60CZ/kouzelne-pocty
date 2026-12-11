# Kouzelné počty

Matematická koulovačka pro děti: sčítání, odčítání, násobení a dělení zpaměti.
Šašek se koulí se šesti bručouny; každý správný výsledek je zásah.

Hra je jeden soubor `index.html`, stačí ho otevřít v prohlížeči.

## Více dětí a rodičovský přístup

- Dokud rodič nezaloží žádné dítě, hra běží volně bez přihlašování.
- Rodičovský přístup: dvojklik na bručouna vpravo. Poprvé se nastaví rodičovský kód.
- V rodičovském režimu se zakládají děti s PINem; pak se každé dítě přihlašuje svým PINem
  a výsledky má zvlášť. Mazat výsledky může jen rodič.
- Centrální kód otevře rodičovský režim na každém zařízení. V repozitáři je jen jeho otisk
  v souboru `centralni-kod.json`; nový soubor vytvoří stránka `centralni-kod.html`.
