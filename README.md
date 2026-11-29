# Kalkulator cyfry kontrolnej Księgi Wieczystej (KW)

Prosta aplikacja webowa działająca w przeglądarce do obliczania i weryfikacji cyfry kontrolnej numeru księgi wieczystej według algorytmu stosowanego w systemie Elektronicznych Ksiąg Wieczystych.

## Funkcje

* **Obliczanie cyfry kontrolnej na żywo** — po podaniu 4-znakowego kodu wydziału i 8-cyfrowego numeru księgi (uzupełnianego automatycznie zerami wiodącymi).
* **Weryfikacja pełnego numeru KW** — sprawdzanie poprawności kompletnego numeru w formacie `XXXX/00000000/C`.
* **Rozpis algorytmu krok po kroku** — podgląd wartości znaków, wag, iloczynów, sumy i operacji modulo 10.
* **Historia ostatnich numerów** — zapisywana lokalnie w przeglądarce (`localStorage`) z możliwością szybkiego ponownego użycia.
* **Kopiuj i otwórz EKW** — kopiuje pełny numer KW do schowka i otwiera stronę wyszukiwania EKW (`przegladarka-ekw.ms.gov.pl`) w nowej karcie.

## Jak opublikować na GitHub Pages

1. Zmień nazwę pliku aplikacji na `index.html`.
2. Utwórz nowe publiczne repozytorium na GitHubie i wgraj `index.html` oraz `README.md`.
3. Wejdź w **Settings → Pages**, wybierz gałąź `main` oraz folder `/ (root)` i zapisz zmiany.
4. Po krótkiej chwili strona będzie dostępna pod adresem `https://TWOJ-LOGIN.github.io/NAZWA-REPOZYTORIUM/`.

## Szybkie wklejanie numeru na stronie EKW (Tampermonkey)

Ze względów bezpieczeństwa przeglądarki zewnętrzna strona nie może bezpośrednio wypełnić formularza na domenie `przegladarka-ekw.ms.gov.pl` ani automatycznie pobrać pliku PDF. Wygodnym obejściem jest skrypt użytkownika w **Tampermonkey**, który dodaje nad formularzem wyszukiwania KW panel do wklejenia numeru ze schowka i rozbija go na trzy pola:
* kod wydziału (`#kodWydzialuInput` oraz `#kodWydzialu`),
* numer księgi wieczystej (`#numerKsiegiWieczystej`),
* cyfrę kontrolną (`#cyfraKontrolna`).

Po otwarciu podglądu księgi wieczystej w EKW zapiszesz ją do PDF skrótem `Ctrl + P` → **Zapisz jako PDF**.
