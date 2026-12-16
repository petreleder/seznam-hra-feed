# Seznam hra ve feedu – prototyp

Živý prototyp mobilního feedu homepage s novou kartou **Seznam hra – Mini Sudoku na dnešní den**.

Podklad: Figma [Vize HP / Mini Sudoku](https://www.figma.com/design/Xj94uIb3Ct6KQjAdLaqO1A/Vize-HP?node-id=5395-70851)
(karta 5387:69754 a 5364:67615, hra 5415:70856).

## Spuštění

Stačí otevřít `index.html` v prohlížeči. Celý prototyp je jeden soubor bez závislostí.

- **Mobil** (šířka do 600 px): feed přes celou obrazovku.
- **Desktop:** feed v rámečku telefonu 375 × 812 px uprostřed stránky.

## Co umí

- Feed článků z veřejných RSS (Novinky.cz, Seznam Zprávy, iROZHLAS, ČT24) přes proxy rss2json / allorigins.
  Když se RSS nenačte, zobrazí se ukázková data. Stav ukazuje panel vpravo.
- Karta Seznam hra ve dvou variantách:
  - **A:** Vyzkoušet hru → výběr obtížnosti / Nechci dostávat hry / Prozkoumat jiné hry
  - **B:** rovnou výběr obtížnosti a Spustit dnešní hru
- Hratelné Mini Sudoku 6×6 přímo v kartě:
  - Lehká 20, Střední 15, Těžká 11 předvyplněných čísel
  - zadání se mění každý den a má jediné řešení
  - časovač, refresh hry, zvýraznění chyb, ovládání i z klávesnice
- Výchozí stav: varianta A (Vyzkoušet hru → výběr obtížnosti), karta po 1. článku.
  Varianty a pozici karty přepíná pracovní verze prototypu s bočním panelem, která v repozitáři není.

## Design

- Písmo Arial / Arial Bold, rozměry a rozestupy podle Figmy (šířka 375 px).
- Barvy jen z palety LightRed (seznam je v komentáři na začátku stylů).
- Ilustrace a ikony jsou SVG exportované z Figmy.

## K doplnění

- `LEADERBOARD_URL` ve skriptu: adresa žebříčku pro tlačítko „Zobrazit žebříček“ po vyřešení hry (zatím jen upozornění).
- Napojení na interní API feedu místo veřejných RSS (`FEEDS` / `loadArticles`).
- Počty „Líbí se“ a „Komentáře“ jsou zástupné hodnoty.

- Rozcestník her: Hledej slovo a Pět písmen (podle Figmy 5449:86912).
