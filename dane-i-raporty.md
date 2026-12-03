# Format danych i statystyki

Źródłem raportu są pliki usługi drukowania **etiGHOST** w systemie **etiLabel**. Folder `out` zawiera zlecenia wyjściowe, `error` zawiera zlecenia błędne, a opcjonalny `error/main.log` służy do analizy zdarzeń usługi.

## Od pliku do zlecenia

Kluczem zlecenia jest ścieżka względna z nazwą pliku bez rozszerzenia. W automatycznym skanie klucz jest porównywany bez rozróżniania wielkości liter. Para TXT i ERR w tym samym katalogu tworzy jeden rekord. Dwa pliki o tej samej nazwie w różnych katalogach tworzą dwa rekordy. Samotne TXT i ERR również są uwzględniane. Nazwa głównego folderu określa status w raportach.

Plik TXT zawiera po jednym polu w wierszu, w postaci `klucz=wartość`. Podział następuje na pierwszym znaku równości. Spacje na końcach klucza i wartości są usuwane. Przy powtórzeniu klucza pozostaje jego ostatnia wartość. Aplikacja rozpoznaje UTF-8 i stosuje Windows-1250, gdy dekodowanie UTF-8 się nie powiedzie.

| Pole | Sposób użycia |
|---|---|
| Identyfikator | Nazwa bazowa pliku. Wzorzec `YYYYMMDDTHHMMSSmmmZ` określa czas UTC, łącznie z milisekundami. |
| Data lokalna | Czas wyświetlany w strefie Europe/Warsaw. Przy nazwie spoza wzorca wykorzystywana jest lokalna data na początku treści ERR, jeżeli jest dostępna. |
| Folder, Pliki | Podkatalog źródłowy i zestaw dostępnych plików, np. `TXT + ERR`. |
| Drukarka | Pierwsza niepusta wartość z `#PrinterName` i `#PortName`. Oryginalne pola pozostają dostępne. |
| salesNumber, #LabelName, brand | Referencja, wzorzec etykiety, marka. Można ich użyć jako filtrów. |
| #Quantity | Ilość zlecona. Do agregacji ilości wchodzą wartości zapisane wyłącznie cyframi. |
| Komunikat błędu | Treść ERR po usunięciu początkowego znacznika czasu, także wielowierszowa. |
| Pozostałe pola | Atrybuty takie jak `barcodeX1`, `barcodeX46`, `caseAmount` oraz nowe klucze z TXT są dostępne w szczegółach, filtrach i eksporcie. |

Rekord bez ustalonej daty można znaleźć na liście po wyczyszczeniu obu granic dat. Raport za wybrany okres obejmuje wyłącznie rekordy datowane. Wiersze dziennika usługi mają osobną jednostkę zliczania. Wiersz kontynuacji bez rozpoznanego prefiksu daty jest przypisywany do poprzedniego dnia z tego pliku.

## Obliczenia

| Wskaźnik | Obliczenie i interpretacja |
|---|---|
| Zlecenia ogółem | Liczba rekordów w zakresie po połączeniu par plików. |
| Udział error | 100 × liczba rekordów error / liczba wszystkich rekordów w danej grupie. Pusta grupa daje 0%. |
| Ilość out i error | Dwie oddzielne sumy #Quantity. Określają ilości zlecone. Potwierdzenie fizycznego wydruku wymaga osobnego źródła. |
| Min., średnia, maks. | Wyłącznie zlecenia z liczbową ilością. Dla średniej mianownikiem jest liczba takich zleceń. Zero jest prawidłową ilością. |
| Dni aktywne | Liczba różnych dni lokalnych, w których zapisano zlecenie. |
| Różne referencje i drukarki | Liczba różnych niepustych wartości odpowiednich pól. |
| Wiersze dziennika | Liczba fizycznych wierszy main.log w zakresie. Przy braku dziennika podsumowanie wskazuje zero. |

Rozkłady obejmują dzień, miesiąc, godzinę, dzień tygodnia i każdy atrybut. Wartość pusta trafia do grupy „(brak)”. Grupowanie atrybutów rozróżnia ich oryginalną pisownię. Rozkład komunikatów błędów jest liczony dla wszystkich rekordów, dlatego zawiera też grupę bez komunikatu. Przy sumowaniu arkusza **Wszystkie atrybuty** najpierw wybierz jeden atrybut. Każde zlecenie występuje w rozkładzie każdego atrybutu.

## Excel

Eksport widoku tworzy arkusz **Rekordy**. Raport dodaje **Podsumowanie**, arkusze przekrojów czasowych, dostępne przekroje drukarek, referencji i komunikatów, **Wszystkie atrybuty** oraz **Dziennik wg dni**. Oddzielny eksport z dziennika tworzy arkusz **Dziennik**. Identyfikatory i kody kreskowe są tekstem, więc zachowują zera wiodące. Znaczniki czasu w arkuszu są tekstem w kolejności rok–miesiąc–dzień. Numeryczne wskaźniki i sumy są liczbami.

Eksport dzieli długie listy rekordów i wierszy dziennika przy 1 048 575 pozycjach danych na arkusz, z miejscem na nagłówek. Tekst komórki jest ograniczony do 32 767 znaków. Przy rozbudowanych rozkładach atrybutów lub komunikacie o limicie rozmiaru pliku podziel eksport na krótsze okresy.
