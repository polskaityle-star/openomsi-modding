# OpenOmsi-OMSI 2-Modding

[Polski](#polski) · [English](#english) · [SHA-256](./SHA256SUMS.txt)

## Polski

**[Pobierz OpenOmsi-OMSI 2-Modding.skill](./OpenOmsi-OMSI%202-Modding.skill?raw=true)**

Skill do tworzenia i diagnozowania dodatków do OMSI 2 i openOMSI. Zawiera 22 tematy w każdym z 19 języków, osiem skryptów w Pythonie oraz przykłady do pracy w Blenderze i edytorze map.

### Pierwsze kroki

1. Pobierz plik `.skill`. Jeśli GitHub otworzy widok pliku, wybierz **Download raw file**.
2. Zaimportuj go w aplikacji obsługującej skille. Do czytania poradników wystarczy rozpakować kopię pliku jako ZIP i otworzyć `openomsi-modding/references/pl/guide.md`.
3. Opisz zadanie, podaj nazwę symulatora i wersję dodatku. Przy diagnozie dołącz odpowiedni fragment `logfile.txt` oraz plik, do którego odnosi się błąd.

### Co znajdziesz w paczce

| Zadanie | Od czego zacząć |
| --- | --- |
| Przygotowanie obiektu lub splajnu | Sprawdź skalę, materiały, kolizję i liczbę trójkątów. |
| Tworzenie autobusu ze zdjęć | Porównaj charakterystyczne punkty na zdjęciach i zbuduj nadwozie z przekrojów w Blenderze. |
| Uruchomienie ruchu AI | Sprawdź kostki skrzyżowań, sygnalizację, grupy pojazdów, dźwięki i rozkład TTData. |
| Naprawa dodatku | Prześledź log, ścieżki do plików, wpisy CTI, HOF, IBIS i skrypty OSC. |
| Przygotowanie wydania | Sprawdź WAV, zawartość ZIP i zgodność dodatku z docelowym symulatorem. |

### Przykład kontroli modelu

Po rozpakowaniu otwórz terminal w katalogu `openomsi-modding`. Podmień ścieżki na własne pliki O3D w wersji 1.

```sh
python3 scripts/triangle_budget.py road model/wiata.o3d model/szklo.o3d --collision model/wiata_kol.o3d
```

Skrypt sumuje widoczne siatki jednego poziomu szczegółowości, a kolizję liczy oddzielnie. Orientacyjne budżety projektu wynoszą 0–150 trójkątów dla elementów drogowych, 500–3500 dla średnich obiektów i 3500–10 000 dla dużych. Wynik poniżej zakresu nie oznacza, że trzeba dodawać geometrię. Działanie modelu, ruchu i skryptów sprawdź w grze.

## English

**[Download OpenOmsi-OMSI 2-Modding.skill](./OpenOmsi-OMSI%202-Modding.skill?raw=true)**

The package covers 22 topics in each of 19 languages and includes eight Python scripts. Import the file into a compatible skills client, or unzip a copy and open `openomsi-modding/references/guide.md` for the English guide.

Use it to build scenery and road splines, model bus bodies from reference photos, configure AI traffic and timetables, check vehicle sounds, diagnose log errors and develop plugins. Specify your simulator and version when reporting a problem. The mesh budget example above counts visible triangles and reports collision geometry separately. Run the final test in the target simulator.

## Języki / Languages

Polski · English · Čeština · Deutsch · Русский · Українська · Slovenčina · Português · Español · Nederlands · Italiano · Lietuvių · Suomi · Français · 中文 · 廣東話 · 日本語 · Türkçe · Magyar

## Źródła / Credits

Dokumentacja i przykłady z projektu [openOMSI](https://github.com/openOMSI-org/openOMSI) znajdują się w `references/upstream/`. Dołączona licencja AGPL-3.0 znajduje się w `references/upstream/LICENSE`.
