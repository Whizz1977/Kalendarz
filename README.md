# Domowy kalendarz

Jeden plik, `index.html`, bez instalacji i bez serwera. Zegar, pogoda, imieniny, wywóz śmieci, urodziny, plan lekcji dzieci, słońce i księżyc, tło zmieniające się z porą roku i świętami.

## Jak uruchomić na GitHub Pages

1. Utwórz repozytorium na GitHubie (np. `domowy-kalendarz`).
2. Wgraj plik `index.html` do głównego katalogu repozytorium (Add file → Upload files).
3. Wejdź w Settings → Pages. W polu Source wybierz „Deploy from a branch”, gałąź `main` i folder `/ (root)`. Zapisz.
4. Po minucie lub dwóch strona będzie pod adresem `https://TWOJA-NAZWA.github.io/domowy-kalendarz/`.

Na iPadzie otwórz ten adres w Safari, naciśnij ikonę udostępniania i wybierz „Do ekranu początkowego”. Kalendarz uruchomi się jak aplikacja. Żeby ekran nie gasł, ustaw w Ustawieniach, w „Ekran i jasność”, automatyczną blokadę na „Nigdy”.

## Skąd dane

- **Pogoda:** Open-Meteo (open-meteo.com), bez klucza i bez logowania. Wyszukiwanie miejscowości też z Open-Meteo. Do użytku niekomercyjnego.
- **Imieniny, święta, słońce i księżyc:** liczone w samym pliku, bez internetu.
- **Twoje dane** (wywozy, urodziny, plan lekcji, miejscowości, wygląd) zapisują się tylko w przeglądarce, na tym urządzeniu. W repozytorium nie ma żadnych danych osobistych, więc można je bezpiecznie udostępnić publicznie.

## Kopia ustawień i przenoszenie na inne urządzenie

W zakładce Wywóz, na dole, są przyciski „Zapisz kopię ustawień” i „Wczytaj kopię”. Kopia to jeden plik `.json` z całą konfiguracją. Możesz w ten sposób przenieść dane z wersji w Claude albo z jednego tabletu na drugi. Plik kopii zawiera Twoje dane osobiste (np. urodziny rodziny), więc nie wrzucaj go do publicznego repozytorium.

## Uwagi

- Strona działa w nowszych przeglądarkach. Na iPadzie Air 2 (iPadOS 15) nie była sprawdzana na prawdziwym urządzeniu.
- Godziny wschodu i zachodu Słońca i Księżyca są obliczane przybliżeniem i mogą różnić się o kilka minut. Pokazywane są w czasie urządzenia.

## Rodzina, odliczanie, tryb nocny i zdjęcia

- Zakładka **Rodzina**: wydarzenia z kolorami osób, powtarzanie (co tydzień, miesiąc, rok), odliczanie do ważnych dat oraz ustawienia ekranu nocnego i pokazu zdjęć.
- Zakładka **Plan**: sprawdziany i zadania z przypomnieniem, rzeczy do zabrania na lekcje (np. WF) oraz tygodnie A i B.
- **Zdjęcia** są zapisywane wyłącznie w przeglądarce na danym urządzeniu (maks. 40). Nie ma ich w pliku kopii ustawień ani w repozytorium. Na drugim tablecie trzeba dodać je od nowa.
- **Tryb nocny i pokaz zdjęć** działają, gdy ekran jest włączony. Na iPadzie ustaw Ustawienia, Ekran i jasność, Automatyczna blokada, Nigdy. Nocą apka zaciemnia ekran i pokazuje duży zegar, a podświetlenie zmniejszysz w Centrum sterowania.

## Terminy i ostrzeżenia

- W zakładce **Rodzina** jest karta „Terminy domowe i samochodowe” (przegląd auta, OC, opony, kocioł, komin). Termin cykliczny po naciśnięciu „Zrobione” przesuwa się sam. Na ekranie Dziś pojawia się przypomnienie przed terminem, a po terminie czerwony pasek.
- Na ekranie Dziś pojawia się czerwony pasek **ostrzeżenia pogodowego** (burza, śnieg, gołoledź, silny mróz, upał, silny wiatr), gdy prognoza na dziś lub jutro to przewiduje.

## Animacje

Karty wjeżdżają po przełączeniu zakładki, aktywna zakładka przesuwa się płynnie, odliczanie liczy w górę, ostrzeżenie pogodowe pulsuje, a w dniu urodzin spada konfetti. Na starszym tablecie możesz je wyłączyć w zakładce Wywóz, w karcie Wygląd, w polu „Animacje interfejsu”. Apka respektuje też systemowe ustawienie ograniczenia ruchu.

## Ustawienia

Ikona zębatki na końcu paska zakładek otwiera wszystkie ustawienia: miejscowość pogody, przypomnienia o wywozie, wygląd i animacje, tryb nocny i zdjęcia oraz kopię zapasową. Komunikaty o zapisie pokazują się teraz jako krótki dymek u dołu ekranu w każdej zakładce.

## Pogoda w 3D

Karta pogody ma chmury z cieniowaniem i głębią (trzy plany z różną prędkością), krople deszczu z pluskami, płatki śniegu różnej wielkości, słońce i księżyc jak kule oraz lekkie przechylanie karty pod palcem. Wyłączysz to razem z innymi animacjami w Ustawieniach, w polu „Animacje interfejsu”.

## Śmieciarka

Pod pogodą, w karcie wywozu, jeździ śmieciarka. Podjeżdża do pojemników w kolorach odpadów, które odbierane są dziś lub jutro, opróżnia je i odjeżdża. Gdy nie ma wywozu, śpi. Wyłączysz ją razem z innymi animacjami w Ustawieniach.

## Harmonogram Twojej gminy

W zakładce **Wywóz** wybierz gminę (na razie Działoszyn, dla innych użyj kreatora poniżej), potem miejscowość (dla Trębaczewa także grupę ulic) i kliknij „Wczytaj harmonogram". Aplikacja wypełni terminy zmieszanych, szkła, plastiku i makulatury, bio oraz popiołu na lata 2026 i 2027. Terminy z tych lat zostaną zastąpione, inne lata zostają bez zmian. Nowy rok wymaga dopisania danych z nowego PDF-a.

## Kreator terminów krok po kroku

W zakładce **Wywóz**, w karcie „Wpisz terminy krok po kroku", wybierasz rok i rodzaje odpadów. Apka pyta o każdy rodzaj i każdy miesiąc po kolei, a Ty dotykasz dni wywozu na małym kalendarzu (tak jak w PDF-ie od gminy). Po każdym rodzaju terminy są zapisywane. Istniejące terminy z danego roku są podpowiadane do poprawy.

## Plastik i makulatura osobno

Plastik i makulatura to dwa osobne rodzaje odpadów, bo w niektórych gminach wywożone są w różne dni. Przy wczytaniu harmonogramu Działoszyna oba dostają te same terminy (tak jest w PDF-ie od gminy). W starszych kopiach zapasowych dawne terminy „plastik i makulatura" trafiają do obu rodzajów.

## Własna gmina

Jeśli Twojej gminy nie ma na liście, wybierz „Mojej gminy nie ma na liście", wpisz nazwę gminy i miejscowość, a potem wpisz daty w kreatorze. Nazwa jest zapamiętywana i pokazywana nad kreatorem.

## Import pliku .ics

W opcji „Mojej gminy nie ma na liście" możesz wgrać plik kalendarza `.ics` od gminy lub firmy odbierającej odpady. Apka zgaduje rodzaj odpadu po nazwie wydarzenia (np. „Szkło", „Papier"), a Ty sprawdzasz przypisanie i potwierdzasz. Nierozpoznane wydarzenia możesz pominąć. Wydarzenia powtarzalne (RRULE) wczytują się tylko jako pierwszy termin.

## Automatyczne aktualizacje

Od tej wersji apka sama sprawdza, czy na GitHubie leży nowszy `index.html`: 5 sekund po uruchomieniu, po powrocie do apki i co 30 minut. Gdy znajdzie nowszą wersję:

- jeśli nikt jej nie dotyka od 3 minut albo włączony jest tryb nocny, odświeża się sama,
- w przeciwnym razie na dole ekranu pojawia się pasek „Dostępna nowa wersja" z przyciskiem „Odśwież".

Dane (terminy, urodziny, plan, zdjęcia) zostają na urządzeniu i nie giną przy aktualizacji. Wystarczy wgrać nowy `index.html` do repozytorium, a GitHub Pages publikuje go zwykle po minucie lub dwóch. Urządzenia, które mają starszą wersję bez tej funkcji, trzeba odświeżyć ręcznie jeden raz.
