# Architektura wersji 1.1.2

W systemie **etiLabel** usługą drukowania jest **etiGHOST**. Rejestr wydruków odczytuje z dysku pliki zleceń i dziennik tej usługi. Źródłem danych może być również kopia katalogów ze stanowiska.

## Cykl życia

1. Natywny program Windows x64 ustala pełną ścieżkę własnego EXE i wskazuje ją procesowi potomnemu przez zmienną `REJESTR_WYDRUKOW_PATH`.
2. Launcher uruchamia systemowy Windows PowerShell. PowerShell otwiera dołączony do EXE kontener ZIP, odczytuje `Viewer.cs` oraz `viewer.html`, kompiluje kod C# przez `Add-Type` i wywołuje `RejestrWydrukow.Run`.
3. Proces C# wiąże `TcpListener` z adresem pętli zwrotnej i wolnym portem. Losowy prefiks ścieżki obowiązuje przez czas pracy procesu. Adres startowy otwiera się w domyślnej przeglądarce.
4. Przeglądarka pobiera dane zleceń strumieniowo, buduje indeks w pamięci, następnie pobiera indeks dziennika. Filtrowanie, obliczanie raportu i generowanie XLSX odbywają się w karcie.
5. Zamknięcie konsoli kończy proces obsługi danych. Zamknięcie samej karty pozostawia proces w konsoli.

## Kontrakt lokalnego odczytu

Wszystkie ścieżki poniżej są względne wobec losowego adresu sesji. Obsługiwane są żądania GET z nagłówkiem Host odpowiadającym lokalnemu adresowi i portowi.

| Ścieżka | Odpowiedź i zastosowanie |
|---|---|
| katalog główny sesji | Strona HTML z osadzonym interfejsem, stylami, ikoną i kodem eksportu. |
| `records` | Jeden wiersz na plik: ścieżka UTF-8 w Base64, tabulator, zawartość w Base64. Wiersz końcowy zawiera znak wykrzyknika, liczbę wysłanych plików, pominiętych elementów i dostępnych katalogów źródłowych. Brak podsumowania oznacza przerwany odczyt. |
| `journal` | Indeks JSON z rozmiarem, tokenem generacji i zakresami `[dzień, początek, koniec, liczba wierszy]`. Brak pliku daje pustą tablicę. |
| `slice/{token}/{początek}/{koniec}` | Bajty dziennika od początku włącznie do końca wyłącznie. Serwer sprawdza aktualny token i granice zakresu. |

Serwer przeszukuje `out` i `error` rekurencyjnie, pomija punkty ponownej analizy systemu plików i otwiera źródła z dopuszczeniem jednoczesnego zapisu oraz usunięcia. W trakcie skanowania producent logów może zmienić pliki. Wynik reprezentuje stan odczytany w trakcie przebiegu, bez transakcyjnej migawki całego katalogu. Dla powtarzalnej analizy użyj kopii danych z ustalonej chwili.

## Pamięć i eksport

Indeks w przeglądarce przechowuje listę kluczy, słownik unikalnych wartości i tablicę rekordów. Zmiana filtra wybiera rekordy z tego indeksu bez ponownego odczytu dysku. Buforowany wynik raportu jest unieważniany po zmianie zakresu dat. Skan dziennika zapisuje przesunięcia bajtowe dla dni, a przegląd jednego dnia pobiera właściwe zakresy. Ponowne indeksowanie dziennika zmienia token.

Generator XLSX zapisuje skoroszyt Office Open XML, tworzy arkusze i kompresuje je w przeglądarce. Plik wynikowy trafia do pobrań użytkownika. Logika aplikacji nie wymaga zewnętrznej bazy danych ani połączenia z usługą internetową.

## Granice dostępu

Aplikacja czyta pliki z uprawnieniami uruchamiającego ją użytkownika. Lokalny adres i token są przypisane do sesji. Nie publikuj adresu sesji w zgłoszeniach. Raport szczegółowy może zawierać komplet referencji, kodów, nazw drukarek i komunikatów błędów. Do odtworzenia usterki można użyć zestawu fikcyjnego z [testu odbiorczego](testy.md).
