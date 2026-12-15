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
