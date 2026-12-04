# Rejestr wydruków

Rejestr wydruków to przenośna aplikacja dla Windows x64 do analizy zleceń etykietowania w systemie **etiLabel**. Czyta pliki zapisane przez usługę drukowania **etiGHOST** w folderach `out` i `error`. Pozwala wyszukać zlecenie, odczytać komunikat błędu i wyeksportować raport do Excela. Dokumentacja dotyczy wersji **1.2.0**, skompilowanej **4 grudnia 2026 r.** Autor aplikacji: **Robert Wojdat**.

W zakładce **Instrukcja** znajdziesz skrót obsługi bezpośrednio w aplikacji: odczyt danych, filtry rekordów, raport okresowy, dziennik usługi i eksport do Excela. Instrukcja działa offline.

## Pierwsze uruchomienie

1. Rozpakuj pakiet aplikacji. Umieść `Rejestr_Wydrukow.exe` bezpośrednio obok folderów `out` i `error` na dysku lub pendrivie. Katalog nadrzędny może mieć dowolną nazwę.
2. Uruchom plik EXE. Pozostaw otwarte okno konsoli. Interfejs otworzy się w domyślnej przeglądarce. Jeżeli karta nie otworzy się samoczynnie, skopiuj adres z konsoli do aktualnej wersji Edge lub Chrome na tym samym komputerze.
3. Po zakończeniu odczytu wybierz źródło **error** w zakładce **Rekordy**. Kliknij wiersz, aby odczytać komunikat błędu. **Eksportuj widok .xlsx** zapisuje wszystkie wiersze odpowiadające filtrom.
4. Aby porównać wolumen i błędy z całego okresu, przejdź do **Raport okresowy**, wybierz daty i kliknij **Oblicz raport**.

| Potrzebuję… | Dokument |
|---|---|
| Obsłużyć stanowisko, filtry i eksport | [Podręcznik użytkownika](obsluga.md) |
| Zrozumieć strukturę plików i wynik raportu | [Format danych i statystyki](dane-i-raporty.md) |
| Poznać sposób odczytu, przepływ danych i protokół lokalny | [Architektura aplikacji](architektura.md) |
| Zbudować pakiet lub przygotować nowe wydanie | [Budowanie i wydania](wydania.md) |
| Sprawdzić wynik na powtarzalnym przykładzie | [Scenariusz odbioru](testy.md) |
| Rozwiązać problem na stanowisku | [Diagnostyka](diagnostyka.md) |

Przykłady w dokumentacji używają fikcyjnych danych. Pakiet dokumentacji zawiera pliki Markdown. Program jest dystrybuowany osobno jako [Rejestr_Wydrukow_1.2.0.zip](https://github.com/ameba-eba/rejestr-wydrukow/releases/download/v1.2.0/Rejestr_Wydrukow_1.2.0.zip).
