# Checklista testów MCP TwinCAT HMI

Powiązane: [[Codex - start projektu TwinCAT HMI]]

**Stan na 2026-12-04** · Serwer `hmi_engineering` 0.1.0, `TcHmiAutomation.dll` 14.19.60.1, 388 wystawionych narzędzi. W próbie na `TwinCAT Project1.sln` wywołano 82 narzędzia odczytowe i pomocnicze. Pozostałe 93 z tej grupy pominięto z powodu brakujących danych wejściowych. Szczegóły są w `reports/hmi-mcp-read.md` oraz `knowledge/api/engineering-mcp-catalog.md` w repozytorium agenta.

Zaznacz punkt po porównaniu wyniku z oczekiwanym stanem w Engineering. Przy zapisie pracuj na kopii projektu testowego. Przy próbach z runtime i publikacją użyj wydzielonego celu testowego. Zapisuj nazwę narzędzia, przeciążenie, wersję, przypadek testowy i wynik bez danych poufnych.

## 1. Priorytet: edycja Content przez MCP

- [x] Uruchomić serwer, wykonać handshake i pobrać katalog `tools/list`.
- [x] Wybrać otwartą sesję po pełnej ścieżce rozwiązania, pobrać projekty DTE i projekt HMI.
- [x] Odczytać widok startowy przez `hmi_File_GetSource` na `TwinCAT Project1`.
- [ ] Pobrać uchwyt testowego `.content` i zapisać jego stan początkowy przez `hmi_File_GetSource`.
- [ ] Zmienić tekst jednej kontrolki przez `hmi_File_SetSource`. Odczytać źródło ponownie i sprawdzić, czy diff zawiera tylko tę zmianę.
- [ ] Sprawdzić tę samą zmianę w edytorze graficznym Engineering i edytorze właściwości.
- [ ] Zapisać przez `hmi_Automation_SaveAllFiles`. Porównać zawartość na dysku i powtórzyć odczyt po ponownym otwarciu projektu.
- [ ] Powtórzyć test z niezapisanymi zmianami w otwartym edytorze. Ustalić, jaki stan zwraca `GetSource` i co stanie się z istniejącą zmianą po `SetSource` i zapisie.
- [ ] Sprawdzić nieprawidłowe źródło. Zanotować wynik, `LastError` i stan pliku po próbie.
- [ ] Cofnąć zmianę przez `SetSource` i potwierdzić stan początkowy po zapisie.

## 2. Kontrolki, pliki i konfiguracja

- [ ] Wyjaśnić przypadek, w którym `GetAllIdentifiers` zwrócił identyfikator, a `GetControl` dał `null`. Potwierdzić odczyt istniejącej kontrolki i jej atrybutów.
- [ ] Dodać i usunąć natywną kontrolkę przez MCP. Sprawdzić rodzica, identyfikator, położenie, atrybuty i widoczność w Engineering.
- [ ] Zmienić pojedynczy i zbiorcze atrybuty. Sprawdzić właściwość liczbową, złożony atrybut JSON i binding do symbolu wewnętrznego.
- [ ] Utworzyć folder i dodać View, Content oraz User Control. Sprawdzić rejestrację, zmianę nazwy, dodanie istniejącego pliku i usunięcie.
- [ ] Utworzyć projekt z szablonu `TwinCAT HMI Project` i sprawdzić `IsReady`. Osobno sprawdzić kandydaturę `TwinCAT HMI Framework Project` i typ wygenerowanego projektu.
- [ ] Sprawdzić `GetConfigValue` i `ChangeConfig` na testowym ustawieniu widoku startowego, motywu oraz skalowania. Porównać wynik po ponownym otwarciu.
- [ ] Porównać drzewo DTE i HMI, w tym zgłoszoną różnicę `ChildCount` 14 i `Childs` 13.

## 3. Build i podgląd

- [ ] Uruchomić `hmi_Project_Build` dla poprawnego projektu i projektu z celowym błędem. Porównać zwrócone wartości, `LastError` i diagnostykę Engineering.
- [ ] Sprawdzić `Clean` i ponowny build oraz obecność zmienionego Content w plikach wynikowych.
- [ ] Otworzyć podgląd przez MCP. Sprawdzić widok i odczyt wartości symboli na desktopie oraz przy szerokości telefonu. Wcześniejszy build z MSBuild przeszedł, a próba przeglądarkowa zatrzymała się na WebSocket. Te wyniki nie potwierdzają działania MCP Build ani LiveView.

## 4. Symbole i serwer

- [x] Odczytać mapowania bez wymuszenia odświeżenia. W `TwinCAT Project1` lista była pusta.
- [x] Wywołać `ReadSymbol` i `ReadSymbols` z nieistniejącą nazwą. Oba zwróciły `null`.
- [ ] Dodać symbol wewnętrzny z wartością początkową, odczytać definicję, zmienić i usunąć go. Potwierdzić trwałość definicji po ponownym otwarciu.
- [ ] Przygotować mapowanie testowe i odczytać wartość oraz typ przez `ReadSymbol` i `ReadSymbols`. Sprawdzić również listę z poprawnym i brakującym symbolem.
- [ ] Sprawdzić zapis wartości i odczyt kontrolny na izolowanym serwerze. Wykonać wariant pojedynczy, zbiorczy i JSON.
- [ ] Sprawdzić mapowanie online i offline, odświeżenie, wariant Server3 oraz usunięcie mapowania.
- [ ] Sprawdzić rozszerzenia, TMC, konfigurację Scope, historyzację, Start i Shutdown odpowiednio do dostępności testowego runtime.

## 5. Pozostałe obszary i odporność

- [ ] Sprawdzić tworzenie, modyfikację i usuwanie lokalizacji oraz dodanie i usunięcie pakietu NuGet.
- [ ] Sprawdzić testowe konta, grupy, członkostwo i uprawnienia do pliku, kontrolki oraz symbolu.
- [ ] Sprawdzić tworzenie, modyfikację, import, eksport oraz aktywację testowej receptury.
- [ ] Sprawdzić profil, `Publish`, callback i wynik na celu testowym. Osobno sprawdzić niedostępny cel.
- [ ] Sprawdzić kilka sesji Engineering, wygaśnięcie uchwytu po restarcie i uchwyt niezgodnego typu.
- [ ] Sprawdzić przeciążenia, `false`, `null`, enumy, tablice, równoczesne żądania i operacje przekraczające zwykły czas wykonania.
- [ ] Po testach uzupełnić raport i katalog agenta. Wskazać oddzielnie wynik analizy plików, działania w Engineering i prób runtime.
