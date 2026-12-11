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

## Szkielet strony i strona główna

Strona to statyczny HTML i CSS z Bootstrapem 5.3 i Bootstrap Icons, ładowanymi z CDN. Bootstrap dostarcza siatkę, nawigację, formularze i modale. Wygląd nadaje im własny arkusz [`frontend/css/style.css`](frontend/css/style.css). Nie ma tu własnego JavaScriptu: jedyny skrypt to `bootstrap.bundle.js`, który obsługuje modale i zwijane menu.

Arkusz stylów jest podzielony na sekcje: paleta i motywy, baza, komponenty wspólne, dopasowanie Bootstrapa, style strony głównej oraz responsywność.

- **Paleta** to zestaw zmiennych CSS w `:root`: tła, tekst, akcenty, osiem kolorów awatarów i sześć motywów czatu. Komponenty korzystają wyłącznie z tych zmiennych. Zmienne Bootstrapa (`--bs-body-bg`, `--bs-btn-*`, `--bs-modal-*`) są do nich podpięte, dzięki czemu przyciski, pola formularzy i modale pasują do reszty strony.
- **Motyw jasny i ciemny:** domyślny jest ciemny. Przełącznik w nawigacji to ukryty checkbox z etykietą-ikoną. Gdy jest zaznaczony, reguła `:root:has(#theme-switch:checked)` nadpisuje zmienne palety jasnymi wartościami, a ikona słońca zamienia się w księżyc.
- **Typografia:** nagłówki są w kroju Sora, tekst w DM Sans (oba z Google Fonts). Rozmiar nagłówków skaluje się płynnie dzięki `clamp()`.
- **Awatar** (`.avatar`) to jedna generyczna sylwetka ([`img/avatar.svg`](frontend/img/avatar.svg)) na kolorowym kole. Kolor pochodzi z dziedziczonej zmiennej `--tint`, którą ustawiają klasy `.tint-*`.
- **Wiadomości:** dymki, cytat odpowiedzi i reakcje (`.msg`, `.bubble`, `.reply-quote`, `.reactions`). Dymki własnych wiadomości biorą kolor ze zmiennej `--chat-theme`, czyli z motywu danej rozmowy.

Strona główna ([`frontend/index.html`](frontend/index.html)) ma semantyczną strukturę `header` / `nav` / `main` / `section` / `article` / `footer` i jeden nagłówek `h1`. Składa się z następujących części:

- **Nawigacja:** przyklejony nagłówek z rozmytym tłem. Poniżej szerokości `lg` linki chowają się pod przyciskiem menu (Bootstrap collapse). Linki są podkreślane animowanym pseudoelementem `::after`.
- **Sekcja hero:** hasło, krótki opis i przyciski rejestracji. Obok znajduje się podgląd przykładowej rozmowy grupowej w motywie „Ocean”, z odpowiedzią na wiadomość i reakcjami ([`img/reactions`](frontend/img/reactions)).
- **Funkcje:** sześć kart w siatce CSS Grid (3 → 2 → 1 kolumna). Przy najechaniu karta się unosi, a pseudoelement `::after` rozjaśnia jej tło.
- **Jak to działa:** trzy kroki w liście `ol`. Numery w kółkach rysuje licznik CSS (`counter()`) w `::before`.
- **Wezwanie do rejestracji** i stopka.
- **Logowanie i rejestracja** to dwa modale Bootstrapa. Przełącznik „Logowanie / Rejestracja” u góry przechodzi z jednego do drugiego. Formularz rejestracji pozwala wybrać kolor awatara. Kolory to przyciski radio z etykietami-próbkami, a podgląd awatara zmienia kolor sam dzięki selektorom `:has()`.

Dostępność:

- link „Przejdź do treści” na początku strony;
- widoczny `:focus-visible` na wszystkich elementach interaktywnych;
- etykiety `aria-label` na przyciskach z samymi ikonami, a dekoracyjne ikony ukryte przed czytnikami (`aria-hidden`);
- teksty alternatywne obrazków;
- każde pole formularza powiązane z etykietą;
- przy `prefers-reduced-motion` animacje są wyłączane.

## Widok czatów

Po zalogowaniu (na razie formularze z modali po prostu przenoszą dalej) użytkownik trafia do [`frontend/chats.html`](frontend/chats.html). Style podstron aplikacji są w osobnym arkuszu [`frontend/css/app.css`](frontend/css/app.css), ładowanym po `style.css`, więc korzystają z tej samej palety i komponentów.

Układ to siatka CSS Grid z trzema kolumnami:

- **Pasek nawigacji:** logo oraz linki „Czaty / Znajomi / Ustawienia” z podpisami pojawiającymi się w dymku przy najechaniu. Bieżąca podstrona jest oznaczona `aria-current="page"` i wyróżniona selektorem atrybutu. Na dole są przełącznik motywu i awatar użytkownika.
- **Lista czatów:** nagłówek, wyszukiwarka i filtr „Wszystkie / Prywatne / Grupowe”. Filtr działa bez JS: to przyciski radio, a reguła `.sidebar:has(#filter-group:checked) .chat-item[data-kind="private"]` ukrywa rozmowy innego typu. Każdy wiersz ma awatar, nazwę (czaty grupowe z ikoną grupy), godzinę, podgląd ostatniej wiadomości i licznik nieprzeczytanych. Układ wiersza opisują `grid-template-areas`.
- **Rozmowa:** nagłówek z awatarem, statusem i akcjami, przewijana lista wiadomości oraz pole pisania.

Wszystkie rozmowy są w jednym pliku jako osobne sekcje `section`. Wyświetla się tylko ta, której identyfikator jest w adresie (`chats.html#czat-fais`), dzięki pseudoklasie `:target`. Bez kotwicy pokazywana jest pierwsza rozmowa. Aktywny wiersz na liście podświetla się przez połączenie `:has()` i `:target`.

Wiadomości są uporządkowaną listą (`ol` z `role="log"`) i obejmują:

- **dymki** wiadomości przychodzących i własnych;
- **separatory dat** rysowane pseudoelementami `::before` / `::after`;
- **komunikaty systemowe**, np. o zmianie motywu;
- **cytaty odpowiedzi**;
- **reakcje** (ze swoją reakcją wyróżnioną kolorem);
- **status odczytu** pod ostatnią wiadomością.

Po najechaniu na wiadomość albo przejściu do niej klawiaturą pojawiają się akcje: odpowiedz, dodaj reakcję i więcej opcji. Wybór reakcji to element `details` / `summary` z sześcioma reakcjami ([`img/reactions`](frontend/img/reactions)). Pole pisania ma pasek „Odpowiadasz…” z cytowaną wiadomością.

**Motyw czatu** to klasa `.theme-*` na sekcji rozmowy. Ustawia ona zmienną `--chat-theme`, którą dziedziczą dymki własnych wiadomości, przycisk wysyłania i obramowanie pola pisania. Czat „Ekipa z FAIS” ma motyw „Ocean”, a jego uczestnicy mają nicki wyświetlane nad wiadomościami.

**Responsywność:**

- Poniżej 1200 px lista czatów się zwęża.
- Poniżej 768 px lista i rozmowa stają się osobnymi widokami. Bez wybranej rozmowy widać listę, a po wejściu w rozmowę lista znika i pojawia się przycisk powrotu.
- Na telefonie pasek nawigacji przechodzi na dół ekranu i wyświetla podpisy pod ikonami.
- Na ekranach dotykowych (`hover: none`) akcje przy wiadomościach są ukryte.

## Znajomi i wiadomości od nieznajomych

Zasady kontaktu są dwie. Osoba spoza listy znajomych może wysłać tylko jedną wiadomość, która od razu działa jak zaproszenie. Odpowiedź na nią automatycznie dodaje nadawcę do znajomych. Te zasady widać w interfejsie z obu stron rozmowy.

**Strona odbiorcy.** Nad listą czatów jest link „Prośby o wiadomość” z licznikiem. Prowadzi do rozmowy `chats.html#prosba-kacper`, a pasek boczny podmienia wtedy listę czatów na listę próśb (reguła `.app:has(#prosba-kacper:target)`). Nad polem pisania stoi wyraźny komunikat:

- tytuł „Kacper Lis nie jest twoim znajomym”;
- zdanie „Jeśli odpowiesz, zostaniecie automatycznie znajomymi”;
- trzy przyciski: **Zablokuj**, **Shadow-block** i **Usuń prośbę**;
- krótkie wyjaśnienie, czym jest shadow-block.

Zablokowanie i shadow-block są też dostępne z nagłówka rozmowy. Obie akcje otwierają modal Bootstrapa z potwierdzeniem i opisem skutków.

**Strona nadawcy.** W rozmowie z Anią (`#czat-ania`):

- jedyna wysłana wiadomość ma status „Wysłano”, a nie „Odczytano”;
- komunikat systemowy informuje, że zaproszenie poszło automatycznie;
- nad polem pisania stoi komunikat „Limit wiadomości: 1/1”;
- pole i przycisk wysyłania mają atrybut `disabled`.

Tak samo wygląda rozmowa dla kogoś, kto dostał shadow-blocka: jego wiadomości po prostu pozostają nieodczytane.

**Zablokowany rozmówca.** Rozmowa z Kamilem (`#czat-kamil`) pokazuje, co widzi osoba zablokowana: historia zostaje, a zamiast pola pisania jest informacja, że nie można wysyłać wiadomości.

Te komunikaty używają wspólnego komponentu `.notice`. Wariant `.notice-accent` jest przeznaczony dla próśb. Przyciski `.btn-danger-soft` i `.btn-warn-soft` mają półprzezroczyste tło liczone przez `color-mix()` z kolorów palety, więc dobrze wyglądają w obu motywach.

**Podstrona [`frontend/friends.html`](frontend/friends.html)** korzysta z tego samego paska nawigacji co czaty. Główna lista jest podzielona zakładkami Bootstrapa:

- **Wszyscy:** każdy znajomy ma status aktywności, przycisk wiadomości i menu rozwijane (Bootstrap dropdown) z opcjami wysłania wiadomości, usunięcia ze znajomych, zablokowania i shadow-blocka.
- **Zaproszenia:** otrzymane, z przyciskami akceptacji, oraz wysłane, z możliwością cofnięcia.
- **Zablokowani:** z opcją odblokowania.
- **Shadow-block:** z opcją cofnięcia shadow-blocka.

Akcje z menu otwierają modale z potwierdzeniem. „Dodaj znajomego” to modal z formularzem nazwy użytkownika. Kolumna boczna zawiera szybki podgląd zaproszeń i kartę „Kto może do ciebie pisać”, która w czterech punktach streszcza zasady kontaktu. Punkty listy rysuje pseudoelement `::before`.

**Responsywność:**

- Poniżej 1200 px kolumna boczna przechodzi pod listę.
- Na telefonie pasek nawigacji jest na dole, wyszukiwarka zajmuje całą szerokość, a zakładki można przewijać w poziomie.
- Przyciski w komunikacie o prośbie układają się pionowo.

## Personalizacja, responsywność i dostępność

**Szczegóły rozmowy.** Ikony palety i informacji w nagłówku każdej rozmowy ze znajomymi otwierają wysuwany panel (Bootstrap offcanvas). Panel zawiera:

- **Motyw czatu:** sześć próbek kolorów jako przyciski radio. Zaznaczenie od razu przemalowuje dymki własnych wiadomości, przycisk wysyłania i ramkę pola pisania. Reguła `.conversation:has(.theme-input[value="ocean"]:checked)` ustawia zmienną `--chat-theme` całej sekcji, a elementy rozmowy ją dziedziczą.
- **Nicki:** lista uczestników z nickami i przycisk „Ustaw nicki”. Przycisk otwiera modal z polem tekstowym dla każdej osoby; puste pole oznacza zwykłe imię.
- **Akcja na dole:** „Opuść grupę” w czatach grupowych albo przejście do zarządzania znajomością w prywatnych.

**Podstrona [`frontend/settings.html`](frontend/settings.html)** jest jednym formularzem złożonym z trzech kart:

- **Profil:** wyświetlana nazwa, nazwa użytkownika i kolor awatara. Duży podgląd awatara oraz awatar w pasku nawigacji zmieniają kolor od razu po wyborze próbki. Robią to ogólne reguły `body:has(.tint-input[value="…"]:checked) :is(.avatar-preview, .me-avatar)`, które obsługują też formularz rejestracji.
- **Wygląd:** wybór motywu jako dwie karty z miniaturami aplikacji. Wybranie „Jasny” przełącza całą stronę, bo reguła jasnej palety reaguje teraz zarówno na przełącznik w nawigacji, jak i na ten wybór (`:root:has(#theme-switch:checked), :root:has(#theme-light:checked)`). Na tej podstronie przełącznik w pasku nawigacji jest pominięty, żeby oba nie przeczyły sobie nawzajem.
- **Prywatność:** przełączniki Bootstrapa (`form-switch`) w kolorach palety.

Na dole są przyciski wylogowania, anulowania (`type="reset"`) i zapisania.

**Responsywność:**

- Na telefonie karta profilu układa podgląd awatara nad polami.
- Przyciski formularza ustawień zajmują całą szerokość.
- Panel szczegółów rozmowy otwiera się na pełny ekran.
- Modal rejestracji na najmniejszych ekranach też jest pełnoekranowy (`modal-fullscreen-sm-down`).

**Dostępność.** Wszystkie podstrony, w obu motywach, przeszły automatyczny audyt [axe-core](https://github.com/dequelabs/axe-core) (reguły WCAG 2 A/AA i dobre praktyki) bez zgłoszonych błędów. Audyt wymusił kilka poprawek:

- **Kolor akcentu** w ciemnym motywie jest odrobinę ciemniejszy (`#7150f5` zamiast `#7c5cff` z mock-upów), żeby biały tekst na przyciskach miał kontrast co najmniej 4.5:1. Po najechaniu przycisk ciemnieje zamiast jaśnieć.
- **Kolory motywów czatów** mają przyciemnione odcienie z tym samym kontrastem do białego tekstu w dymkach.
- **Cytat odpowiedzi** w dymku ma przyciemnione tło zamiast rozjaśnionego.
- **Tekst w ostrzegawczych przyciskach i pozycjach menu** korzysta z osobnych zmiennych `--danger-text` / `--warn-text` dobranych do każdego motywu.
- **Rola `log`** jest na przewijanym kontenerze rozmowy, a nie na samej liście `ol`. Kontener ma `tabindex="0"`, więc można go przewijać klawiaturą.
- **Nagłówek `h1` „Czaty”** przy otwartej liście próśb jest ukryty tylko wizualnie, więc strona zawsze ma nagłówek pierwszego poziomu.
