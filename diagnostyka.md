# Diagnostyka

Jeśli w Rejestrze wydruków brakuje oczekiwanego zlecenia z systemu **etiLabel**, sprawdź, czy jego plik znajduje się w `out` lub `error` właściwej usługi drukowania **etiGHOST**. Przy pracy na kopii katalogów sprawdź również datę jej wykonania.

| Objaw | Co sprawdzić | Działanie |
|---|---|---|
| Konsola działa, karta się nie otwiera | Czy konsola wyświetla lokalny adres i port? | Wklej cały adres z bieżącej konsoli do Edge lub Chrome na tym samym komputerze. |
| Błąd podczas uruchamiania PowerShell lub Add-Type | Treść komunikatu w konsoli oraz dostępność Windows PowerShell i .NET Framework | Przekaż komunikat administratorowi stanowiska do sprawdzenia zgodności ze stosowaną polityką uruchamiania aplikacji. |
| Brak folderów albo zero rekordów | Położenie EXE po rozpakowaniu, nazwy out i error, aktywne filtry | Uruchom EXE z katalogu nadrzędnego danych. Wyczyść filtry i odśwież dane. |
| Wskazano pliki pominięte podczas skanowania | Dostęp do plików, usunięcie lub zmiana nazwy w trakcie skanu | Ponów odczyt. Jeżeli wynik ma być powtarzalny, pracuj na kopii katalogu. |
| Liczba rekordów jest mniejsza od liczby plików | Pary TXT + ERR i obecność main.log | Porównuj klucze zleceń w obrębie folderu. Dziennik ma osobny licznik wierszy. |
| Brak danych z oczekiwanego dnia | Lokalna data po przeliczeniu z UTC, poprawność nazwy pliku | Wyszukaj rekord bez granic dat i odczytaj jego datę w szczegółach. |
| Długi czas ładowania | Liczba plików, rozmiar main.log i nośnik | Poczekaj na zakończenie indeksowania. Dla porównania przenieś kopię na dysk lokalny. |
| Zlecenia są widoczne, lecz dziennik jest pusty | Dostępność error/main.log i obecność daty w dzienniku | Wybierz dzień z wpisami. Po zmianie lub rotacji dziennika odśwież stronę. |
| Raport i lista mają różne liczby | Zakres dat raportu i filtry listy | Dopasuj zakresy. Do eksportu warunków atrybutowych użyj „Eksportuj widok .xlsx”. |
| Duży eksport trwa długo lub zgłasza limit rozmiaru | Zakres dat, liczba atrybutów, dostępna pamięć | Eksportuj kolejne miesiące oddzielnie. Poczekaj na plik w pobraniach. |

Do zgłoszenia usterki dołącz wersję ze stopki, system i przeglądarkę, nazwę zakładki, zakres dat, zastosowane filtry, komunikat oraz wynik oczekiwany i otrzymany. Jeden fikcyjny plik odtwarzający problem zwykle ułatwia diagnostykę bardziej niż zrzut całego folderu produkcyjnego.
