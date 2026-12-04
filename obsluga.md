# Obsługa stanowiska

## Instrukcja w oknie programu

Wybierz **Instrukcja** obok zakładki **Dziennik usługi**. Cztery części opisują wczytywanie danych, wyszukiwanie i eksport rekordów, raport okresowy oraz dziennik. Powrót do zakładki **Rekordy** zachowuje filtry. Instrukcja działa offline.

## Wymagania i katalogi

Na stanowisku z systemem **etiLabel** umieść `Rejestr_Wydrukow.exe` w katalogu usługi drukowania **etiGHOST**, obok analizowanych folderów `out` i `error`. Do analizy poza stanowiskiem zachowaj ten sam układ katalogów w kopii.

Przygotuj Windows x64 z systemowym Windows PowerShell, środowiskiem .NET Framework obsługującym `Add-Type` oraz aktualną przeglądarką Edge lub Chrome. Użytkownik potrzebuje odczytu katalogu danych i możliwości zapisywania plików pobieranych z przeglądarki. Excel lub inny czytnik XLSX przydaje się do otwarcia gotowego raportu. Sam eksport odbywa się w przeglądarce.

| Położenie względem EXE | Zawartość |
|---|---|
| `out/` | Zlecenia zaklasyfikowane do wyjścia, również w podfolderach |
| `error/` | Zlecenia błędne, z opisem błędu lub bez niego |
| `error/main.log` | Opcjonalny dziennik usługi |

Na pendrive przenieś EXE oraz foldery, które chcesz analizować. Czas startu zależy przede wszystkim od odczytu wielu małych plików i rozmiaru dziennika. Po uruchomieniu poczekaj na komunikat z liczbą zleceń. Przeczytaj także informację o pominiętych plikach.

## Rekordy

Wybierz datę początkową, końcową lub obie. Granice przedziału wchodzą do wyniku. Pole wyszukiwania sprawdza identyfikator, datę i wartości atrybutów. Wyszukiwanie tekstowe ignoruje wielkość liter. Wybór źródła **out** obejmuje też jego podfoldery.

Aby znaleźć błędy wybranej drukarki, ustaw źródło **error**, naciśnij **+ Filtr atrybutu**, wybierz **Drukarka**, operator **równa się** i wpisz nazwę urządzenia. Dodaj kolejny filtr dla **Komunikat błędu**, wybierz **zawiera** i wpisz fragment komunikatu. Wszystkie aktywne warunki muszą być spełnione. Operator **jest puste** znajduje brak atrybutu i pustą wartość.

Lista pokazuje najnowsze zlecenia na początku, po 60 rekordów na stronie. Kliknij wiersz lub zaznacz go klawiaturą i naciśnij Enter. Okno szczegółów zawiera pełny zestaw pól. **Wyczyść** usuwa filtry. **Eksportuj widok .xlsx** obejmuje wyniki ze wszystkich stron i pełne atrybuty.

## Raport okresowy

Wskaż obie daty i wybierz **Oblicz raport**. Lista **Zestawienie** pozwala przełączać podsumowanie, drukarki, referencje, przedziały czasowe oraz pozostałe atrybuty. Raport ma własny zakres dat. Filtry zakładki Rekordy nie ograniczają raportu. Po zmianie dat ponownie wykonaj obliczenie. **Eksportuj raport .xlsx** zapisuje zestawienia i wiersze źródłowe. Pozostaw kartę otwartą do zakończenia pobierania.

## Dziennik i odświeżanie

W zakładce **Dziennik usługi** wybierz dzień, opcjonalnie wpisz fragment komunikatu i kliknij **Pokaż wpisy**. Strona pokazuje do 100 wierszy. Eksport obejmuje wszystkie dopasowania tego dnia. Można wskazać inny plik dziennika. Wtedy dzienne liczby wierszy w raporcie pochodzą z wybranego dziennika.

**Odśwież dane** oraz F5 ponownie skanują katalog przy EXE i resetują bieżący widok. **Wczytaj inny folder** pozwala wybrać katalog danych lub jeden z katalogów źródłowych na czas sesji. Zakończ pracę, zamykając kartę i konsolę. Przy aktualizacji zamknij poprzednią instancję, wypakuj nowe EXE obok katalogów źródłowych i sprawdź wersję w stopce.
