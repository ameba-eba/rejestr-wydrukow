# Budowanie, aktualizacja i historia

Dokumentacja wydania 1.2.0 dotyczy aplikacji Rejestr wydruków dla systemu **etiLabel** z usługą drukowania **etiGHOST**. Numer wydania i nazwa pakietu ZIP odnoszą się do Rejestru wydruków.

## Mapa źródeł

Poniższe ścieżki dotyczą drzewa deweloperskiego aplikacji. Archiwum dokumentacji można czytać samodzielnie. Do przebudowania EXE potrzebna jest oddzielna kopia źródeł z wymienionymi plikami.

| Plik źródłowy | Odpowiedzialność |
|---|---|
| `build/START.html`, `build/Aplikacja/style.css` | Układ bazowy i style interfejsu |
| `build/Aplikacja/app.js` | Filtry, szczegóły, agregacje i obsługa zdarzeń |
| `build/Aplikacja/excel.js` | Serializacja arkuszy i pakietu XLSX |
| `live/start.js` | Wczytywanie danych z lokalnego serwera |
| `live/Viewer.cs` | Odczyt katalogów i dziennika, obsługa żądań |
| `live/build.py` | Składanie wariantu HTML do `live/page.html`; generuje też historyczny wariant CMD |
| `orange/main.c`, `orange/link.py` | Launcher x64 i linkowanie obrazu PE |
| `orange/art.png`, `orange/theme.css`, `orange/package.py` | Ikony, kolorystyka, nazwa wydania, stopka i końcowy pakiet |

Treść zakładki „Instrukcja” znajduje się w `orange/instrukcja.html`. Skrypt `orange/package.py` osadza ją w stronie podczas budowania EXE.

## Kompilacja z pełnej kopii źródeł

Referencyjne środowisko budowania to Linux x86-64, Python 3 z Pillow i bazą stref czasowych, GCC oraz GNU binutils. Potrzebne polecenia to `as`, `ld`, `objdump` i `gcc`. Linker musi obsługiwać emulację `i386pep`. Skrypty ustalają ścieżki względem bieżącego katalogu i zapisują wynik w `/mnt/data`. Uruchom je w kopii roboczej z zapisem do tego katalogu.

```sh
mkdir -p /mnt/data
python live/build.py
(cd orange && python package.py)
unzip -t /mnt/data/Rejestr_Wydrukow_1.2.0.zip
unzip -l /mnt/data/Rejestr_Wydrukow_1.2.0.zip
```

Skrypt pakujący tworzy zasoby ikon w rozmiarach 16–256 pikseli, linkuje EXE i dołącza część aplikacyjną. Zewnętrzny ZIP wydania 1.2.0 powinien zawierać wyłącznie `Rejestr_Wydrukow.exe`. Do budowania wariantu live nie potrzeba katalogów produkcyjnych ani historycznych indeksów.

## Nowa wersja

1. Zmień właściwe źródło bazowe lub plik wariantu live. Przy zmianach w przetwarzaniu danych uwzględnij zarówno automatyczny skan przy EXE, jak i ręczny wybór katalogu.
2. Zaktualizuj numer wersji oraz nazwę ZIP we wszystkich miejscach w `orange/package.py`. Data stopki jest nadawana przy pakowaniu w strefie Europe/Warsaw.
3. Przebuduj pakiet. Wypakuj go do osobnego katalogu próbnego. Przeprowadź [test odbiorczy](testy.md) i sprawdź ikonę w Eksploratorze oraz wersję w stopce.
4. Przed podmianą pliku na stanowisku zamknij konsolę poprzedniego wydania. Do powrotu do wcześniejszej wersji wystarczy ponownie uruchomić jej EXE obok tych samych folderów.

## Historia udokumentowanych wydań

| Wersja | Zmiana widoczna dla użytkownika |
|---|---|
| 1.1.0 | Stała stopka z autorem, wersją i datą kompilacji |
| 1.1.1 | Zmiana nazwy produktu i prefiksów eksportu |
| 1.1.2 | Nazwa „Rejestr wydruków”, nowe nazwy EXE i raportów, nazwisko autora w stopce |
| 1.2.0 | Wbudowana zakładka „Instrukcja”, dostępna offline. Wydano 4 grudnia 2026 r. |
