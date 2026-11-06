# Dziennik ciśnienia (PWA)

Osobista aplikacja do zapisu pomiarów ciśnienia: jeden plik `index.html` + `sw.js`, `manifest.json`, `jspdf.umd.min.js`. Hostowana na GitHub Pages (repo `arturswiba83-sys/cisnienie`, gałąź `main`).

## Stałe zasady
- Dane w localStorage (`cisnienie.v1`); synchronizacja telefon<->komputer przez Dysk Google (appDataFolder, `cisnienie.json`, scope `drive.appdata`). Merge po `id`, lokalna wersja wygrywa; usunięcia w `cisnienie.v1.del`.
- Pierwsze logowanie Google z ikony PWA daje błąd 400; pomaga otwarcie w zwykłej karcie Chrome.
- Brak blokady PIN (decyzja usera). Średnia ciśnienia usunięta ze statystyk i raportów (decyzja usera).
- Push do repo tylko za zgodą usera. Żadnych kluczy/sekretów OAuth w repo.

## Otwarte sprawy (stan: 2026-11-06)
- Brak.

## Dziennik sesji

## Zamknięcie sesji 2026-11-06

- **Zrobione dzisiaj**: dodana edycja pomiaru w `index.html` (przycisk ✎ w tabeli, ładowanie wpisu do formularza, „Zapisz zmiany" / „Anuluj edycję", zapis pod tym samym `id`, więc sync nadpisuje zamiast dublować). Potwierdzone przez usera na telefonie; posłużyło do poprawy ramienia w pomiarach z 4–5.11.
- **Zapis**: commit `b2deda2` (wypchnięty na `main`) + commit z tym plikiem.
- **Nieukończone / do zrobienia przy następnej okazji**: nic.
