# Test odbiorczy na fikcyjnych danych

Test odwzorowuje pliki zleceń i dziennik usługi drukowania **etiGHOST** w systemie **etiLabel**. Do sprawdzenia odczytu i raportów wystarczy lokalny zestaw fikcyjnych danych.

Utwórz pusty folder roboczy. W nim umieść kopię EXE. W PowerShell uruchom poniższe polecenia z tego folderu. Przykład zapisuje cztery pliki danych pod wskazanymi nazwami, dlatego użyj osobnego katalogu próbnego.

```powershell
New-Item -ItemType Directory -Path out,error
@('#PrinterName=DEMO-A','#Quantity=12','salesNumber=DEMO-01','barcodeX1=000123') |
  Set-Content -Encoding UTF8 out/20260115T080000000Z.txt
@('#PortName=DEMO-B','#Quantity=3','salesNumber=DEMO-02') |
  Set-Content -Encoding UTF8 error/20260115T090000000Z.txt
'2026-01-15 10:00:05 Testowy brak odpowiedzi' |
  Set-Content -Encoding UTF8 error/20260115T090000000Z.err
@('2026-01-15 09:00:00 Test start','2026-01-15 10:00:05 Test koniec') |
  Set-Content -Encoding ASCII error/main.log
```

| Próba | Czynność | Oczekiwany wynik |
|---|---|---|
| Start | Uruchom EXE i poczekaj na dane. | Dwa zlecenia. Błędne zlecenie ma oznaczenie TXT + ERR. |
| Czas | Otwórz szczegóły obu rekordów. | Dnia 15 stycznia godziny lokalne to 09:00 i 10:00. |
| Filtr | Wybierz źródło error i filtr Drukarka równa się DEMO-B. | Jeden wynik z referencją DEMO-02 i ilością 3. |
| Eksport widoku | Przy aktywnym filtrze pobierz XLSX. | Jeden wiersz danych w arkuszu Rekordy. |
| Raport | Przy aktywnym filtrze listy oblicz raport od 15.01.2026 do 15.01.2026. | 2 ogółem, 1 out, 1 error, udział error 50%, ilość out 12, ilość error 3, średnia ilość 7,5. |
| Integralność eksportu | Wyeksportuj raport i otwórz arkusze Podsumowanie i Rekordy. | 2 wiersze szczegółowe. Kod 000123 zachowuje zera wiodące. |
| Dziennik | Wybierz dzień 15.01.2026 i wyszukaj „koniec”. | Jeden pasujący wiersz. W raporcie okresowym dziennik nadal ma dwa wiersze. |
| Granica dat | Oblicz raport tylko za 16.01.2026. | Zero zleceń. |
| Odświeżenie | Dodaj kopię pierwszego TXT pod nazwą out/20260116T080000000Z.txt, następnie odśwież dane. | Trzy zlecenia ogółem. Raport tylko za 15.01 wciąż obejmuje dwa. |
| Instrukcja | Ustaw filtr źródła, otwórz zakładkę Instrukcja i wróć do Rekordów. | Cztery części instrukcji są widoczne. Po powrocie filtr zachowuje wartość. Stopka wskazuje 1.2.0. |
| Zakończenie | Zamknij kartę i konsolę. | Sesja kończy pracę. Ponowne uruchomienie odczytuje dane z dysku. |

Ten scenariusz służy do odbioru na docelowym stanowisku. W projekcie wcześniej sprawdzono analizę danych i zgodność wygenerowanych skoroszytów poza Windows. Start finalnego EXE w Windows, wygląd ikony w Eksploratorze i działanie na firmowym obrazie systemu wymagają sprawdzenia na tym stanowisku.
