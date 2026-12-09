# Chatterd

Chatterd to webowy komunikator internetowy, podobny do Messengera, WhatsAppa czy Discorda. Służy do prywatnych i grupowych rozmów ze znajomymi. Na czacie liczy się tekst: można odpowiadać na konkretne wiadomości, reagować na nie, a każdej rozmowie nadać własny charakter.

Najważniejsze w projekcie jest to, że użytkownik decyduje, kto może do niego pisać. Osoba spoza listy znajomych może wysłać tylko jedną wiadomość, która jest jednocześnie prośbą o kontakt. Dopiero odpowiedź otwiera rozmowę i dodaje nadawcę do znajomych. Niechcianych rozmówców można zablokować albo wyciszyć tak, żeby się o tym nie dowiedzieli.

Interfejs jest domyślnie ciemny, z możliwością przełączenia na jasny motyw. Zdjęcia profilowe zastępuje jeden wspólny awatar, a każdy użytkownik wybiera dla niego własny kolor.

## Mock-upy

Pracę nad projektem rozpoczęły mock-upy przygotowane w Figmie. Leżą w [`frontend/mockups`](frontend/mockups), w dwóch wersjach: [`desktop`](frontend/mockups/desktop) (1440 px) i [`mobile`](frontend/mockups/mobile) (390 px, eksport w 2×).

Wspólny język wizualny:

- **Kolory:** ciemne grafitowe tła (`#0E1016`, `#151821`, `#1D2130`), fioletowy akcent (`#7C5CFF`), turkus dla statusów (`#2DD4BF`), czerwień dla akcji niszczących (`#F0616D`) i bursztyn dla ostrzeżeń (`#F5B83D`). Jasny motyw zachowuje ten sam układ z odwróconymi tłami.
- **Typografia:** nagłówki w kroju Sora, tekst w DM Sans.
- **Komponenty:** zaokrąglone karty i dymki wiadomości, awatar z sylwetką na kolorowym tle oraz wspólny wiersz listy czatów.

Ekrany desktopowe:

| Plik | Co przedstawia |
| --- | --- |
| `01-strona-glowna` | Strona startowa z opisem komunikatora, sekcją funkcji i krokami „jak to działa” |
| `02-logowanie` | Modal logowania i rejestracji na tle strony startowej |
| `03-czat-prywatny` | Główny widok aplikacji: nawigacja, lista czatów i rozmowa z odpowiedziami, reakcjami oraz paskiem „odpowiadasz na…” |
| `04-czat-grupowy` | Czat grupowy z nickami uczestników, motywem kolorystycznym „Ocean” i panelem szczegółów rozmowy |
| `05-nicki-w-rozmowie` | Modal ustawiania nicków w rozmowie |
| `06-prosba-o-wiadomosc` | Widok odbiorcy wiadomości od nieznajomego: wyraźna informacja, że odpowiedź doda tę osobę do znajomych, oraz przyciski blokady i shadow-blocka |
| `07-wiadomosc-do-nieznajomego` | Widok nadawcy: wysłana jedna wiadomość, limit 1/1 i zablokowane pole pisania do czasu odpowiedzi |
| `08-znajomi` | Lista znajomych z zakładkami, zaproszeniami, listami zablokowanych i shadow-blockowanych oraz rozwiniętym menu akcji |
| `09-ustawienia` | Profil z wyborem koloru awatara, wybór motywu jasny/ciemny i ustawienia prywatności |
| `10-czat-jasny-motyw` | Widok czatu w jasnym motywie |

Ekrany mobilne pokazują, jak układ zwija się na wąskim ekranie. Lista czatów i rozmowa są osobnymi widokami, nawigacja przechodzi do dolnego paska kart, a przyciski w powiadomieniu o prośbie układają się pionowo. Pliki: `01-strona-glowna`, `02-lista-czatow`, `03-czat` (z wyborem reakcji), `04-prosba-o-wiadomosc`, `05-znajomi`, `06-ustawienia`.
