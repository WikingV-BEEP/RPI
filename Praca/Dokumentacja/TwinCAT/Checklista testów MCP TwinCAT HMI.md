# Checklista testów MCP TwinCAT HMI

Powiązane: [[Codex - start projektu TwinCAT HMI]]

**Stan na 2026-12-04** · Serwer `hmi_engineering` 0.1.0, `TcHmiAutomation.dll` 14.19.60.1, 388 wystawionych narzędzi. W próbie na `TwinCAT Project1.sln` wywołano 82 narzędzia odczytowe i pomocnicze. Pozostałe 93 z tej grupy pominięto z powodu brakujących danych wejściowych. Szczegóły są w `reports/hmi-mcp-read.md` oraz `knowledge/api/engineering-mcp-catalog.md` w repozytorium agenta.

Zaznacz punkt po porównaniu wyniku z oczekiwanym stanem w Engineering. Przy zapisie pracuj na kopii projektu testowego. Przy próbach z runtime i publikacją użyj wydzielonego celu testowego. Zapisuj nazwę narzędzia, przeciążenie, wersję, przypadek testowy i wynik bez danych poufnych.

## 1. Priorytet: edycja Content przez MCP

**Próba 2026-12-04 — ponowne otwarcie pliku:** na tymczasowym Content zmieniono szerokość 800 → 777 przez `SetSource`, użyto `SaveAllFiles`, zamknięto i ponownie otwarto Content. `IsOpenAndReady=true`, a `GetSource` zgadzało się znak w znak z oczekiwaną treścią. `Item.Remove` zwróciło `false`, mimo że plik zniknął; osierocony wpis `content` usunięto przez MCP. Nie zamykano całego rozwiązania, więc test ponownego otwarcia projektu pozostaje otwarty.

- [x] Uruchomić serwer, wykonać handshake i pobrać katalog `tools/list`.
- [x] Wybrać otwartą sesję po pełnej ścieżce rozwiązania, pobrać projekty DTE i projekt HMI.
- [x] Odczytać widok startowy przez `hmi_File_GetSource` na `TwinCAT Project1`.
- [x] Pobrać uchwyt testowego `.content` i zapisać jego stan początkowy przez `hmi_File_GetSource`. **2026-12-04:** `Pages/EnergyDashboard.content`, 81 409 znaków, SHA-256 `76cff85386cfe2c4ac11d4f8b847b3172c8ee971f27c46e093214015b7ddcdb9`; kopia w `examples/native-dashboard-staging/mcp-test-baseline.content`.
- [x] Zmienić tekst jednej kontrolki przez `hmi_File_SetSource`. Odczytać źródło ponownie i sprawdzić, czy diff zawiera tylko tę zmianę. **2026-12-04:** `DashboardTitle` w `Pages/EnergyDashboard.content`: `Dashboard` → `Dashboard energii`. `SetSource` zwróciło `true`, a ponowny `GetSource` zgadzał się znak w znak z oczekiwaną treścią. Zmiana była widoczna także na dysku bez wywoływania `SaveAllFiles`.
- [ ] Sprawdzić tę samą zmianę w edytorze graficznym Engineering i edytorze właściwości.
- [ ] Zapisać przez `hmi_Automation_SaveAllFiles`. Porównać zawartość na dysku i powtórzyć odczyt po ponownym otwarciu projektu.
- [ ] Powtórzyć test z niezapisanymi zmianami w otwartym edytorze. Ustalić, jaki stan zwraca `GetSource` i co stanie się z istniejącą zmianą po `SetSource` i zapisie.
- [x] Sprawdzić nieprawidłowe źródło. Zanotować wynik, `LastError` i stan pliku po próbie. **2026-12-04:** dla testowego Content niezamknięty fragment `<div data-tchmi-type="broken">` został przyjęty, `SetSource=true`, `LastError` pusty, a `GetSource` zwrócił przekazany fragment. Testowy Content usunięto. `true` nie oznacza walidacji składni.
- [x] Cofnąć zmianę przez `SetSource` i potwierdzić stan początkowy po zapisie. **2026-12-04:** `Dashboard energii` → `Dashboard`, `SetSource=true`, odczyt przed i po `SaveAllFiles` zgodny znak w znak. Zmiana na dysku ograniczona do odwrócenia testowego nagłówka.

## 2. Kontrolki, pliki i konfiguracja

**Lokalizacja 2026-12-04:** `AddLocalizationEntries` dodało testowy klucz z wartością `tekst testowy` do plików `en` i `de`. `RemoveLocalizationEntries` go usunęło; oba pliki po teście mają zawartość JSON zgodną ze stanem początkowym.

**Obiekt lokalizacji 2026-12-04:** oba przeciążenia `GetLocalizationEntryInstance` zwróciły obiekt; settery i gettery nazwy oraz wartości przekazały `McpDetachedTest_1204` i `tekst testowy`. Test w pamięci, bez dodawania do projektu.

**Odczyty 2026-12-04:** Automation.Version=1, PID=24568; `IsPublishRunning=false`; dwa źródła NuGet. `Childs` zwróciło 16 elementów z możliwymi do odczytu nazwami, przy `ChildCount=17`. `LookupChild`, `get_DteProjectItem` i `GetHmiFile` wykorzystano do odczytu i kontrolowanego przywrócenia konfiguracji; `GetAllIdentifiers` odczytało 42 identyfikatory widoku diagnostycznego.

**Próba 2026-12-04 — właściwości i usuwanie symbolu:** dla tymczasowego symbolu settery `Persist` i `IsReadonly` zmieniły wartości odczytywane z obiektu. Ponowne `AddInternalSymbol` nie zaktualizowało poprzedniego wpisu; potrzebne były dwa wywołania usuwania, oba zwróciły `false`, choć ostatecznie symbol zniknął. Odczyt konfiguracji z dysku potwierdził brak symbolu testowego; 15 symbolów `Diag_*` i 27 `Dashboard_*` pozostało. Nie potwierdzono trwałego zapisu zmian setterów.

**Próba 2026-12-04 — ChangeLocale:** powtórzenie z `de` nie zgłosiło wyjątku, ale `GetConfigValue(Locale)` nadal zwróciło `client`. Przywrócono wartość początkową `client`. Odczyt i znaczenie zmiany wymagają dalszej diagnozy.

**Próba 2026-12-04 — plik tekstowy:** `AddFolder` i `AddItem_2(GeneralBlankText, McpNote)` zwróciły uchwyty. Plik otrzymał nazwę `McpNote.text.txt` (podwójne rozszerzenie — do wyjaśnienia). `set_Name` zmieniło ją na `McpRenamed.txt`, `LookupChild` znalazło nową nazwę, a `DeleteChild` i `Item.Remove` zwróciły `true`; ponowny `LookupChild` potwierdził brak pliku i folderu.

**Próba 2026-12-04 — kolejność kontrolek:** na tymczasowym Content dodano `McpMiddle`, `McpBefore` przez `AddControlBefore` i `McpAfter` przez `AddControlAfter`. `GetChildIdentifiers` oraz `GetSource` potwierdziły kolejność Before → Middle → After. Po `Item.Remove` i zapisie plik został usunięty, ale pozostał wpis `content` w konfiguracji; usunięto go przez MCP z kontrolą pozostałej konfiguracji.

**Próba 2026-12-04 — istniejący widok:** otwarto `KaletaDiagnostic.view` przez `File.Open`; `IsOpenAndReady=true`, `GetAllIdentifiers` zwróciło 42 identyfikatory, w tym `KaletaDiagTitle`, lecz `GetControl(KaletaDiagTitle)=null`. Problem dotyczy również widoku utworzonego wcześniej przez MCP. Nadal wymaga wyjaśnienia.

**Próba 2026-12-04 — motyw, locale i start:** `ChangeTheme` zmieniło `Base` na `Base-Dark`, po czym przywrócono `Base`. `ChangeStartupView` zmieniło `KaletaDiagnostic.view` na `Dashboard.view`, po czym przywrócono `KaletaDiagnostic.view`; każdy wynik potwierdzono przez `GetConfigValue`. `ChangeLocale(en)` zakończyło się bez wyjątku, ale odczyt pozostał `client`; przywrócono `client`. Trwałość po ponownym otwarciu nie została sprawdzona.

**Próba 2026-12-04 — AddView:** `AddView` z `McpTestView_1204.view` zwróciło uchwyt, `LookupChild` znalazło widok i `GetSource` potwierdziło identyfikator. `Item.Remove=true` i zapis usunęły plik, ale pozostawiły wpis w `tchmiconfig.json`. Usunięto go przez MCP z kontrolą, że pozostała konfiguracja się nie zmieniła. Poprzedni wynik dla ścieżki bez rozszerzenia wymaga osobnego wyjaśnienia.

**Próba 2026-12-04 — tworzenie elementów:** `AddFolder`, `AddContent` i `AddUserControl` zwróciły uchwyty, źródła Content i User Control zawierały oczekiwane identyfikatory. `AddView` zwróciło `null`, ale w konfiguracji pojawił się wpis `McpView.view.view`. `Item.Remove` dla folderu zwróciło `true`, lecz po zapisie trzy wpisy w `tchmiconfig.json` pozostały. Usunięto je przez `GetSource` / `SetSource`, potwierdzając zgodność pozostałej konfiguracji i zachowanie 27 symboli dashboardu. `AddView` i sprzątanie wpisów wymagają dalszego sprawdzenia.

**Próba 2026-12-04 — konfiguracja:** `GetConfigValue(ScaleMode)` zwróciło `None`. `ChangeScaleMode(ScaleToFit)` i odczyt potwierdziły zmianę, następnie przywrócono i odczytano `None`. Motyw, locale oraz widok startowy pozostają do sprawdzenia.

**Próba 2026-12-04 — zbiorcze atrybuty:** `ChangeAttributes` zwróciło `true`, a `GetSource` potwierdził szerokość `240` i binding `%i%Dashboard_AlarmCount%/i%`. Odczyt `Control.Attributes` z pierwotnego uchwytu nadal pokazał poprzednie wartości `150` i `Textblock`. Ponowne `GetControl` zwróciło nowy uchwyt z aktualnymi wartościami `240` i `%i%Dashboard_AlarmCount%/i%`. Złożony `data-tchmi-text-color` również sprawdzono: wartość `{"color":"#123456"}` pojawiła się w źródle i po ponownym pobraniu kontrolki, `IsComplex=true`.

**Próba 2026-12-04:** dla nowo dodanej kontrolki `McpLabel` w testowym Content `GetControl` zwróciło uchwyt, a `ChangeAttribute(data-tchmi-text)` zwróciło `true`; odczyt źródła potwierdził zmianę. Kontrolkę i Content usunięto. `GetControl` w istniejącym dashboardzie nadal zwraca `null`, więc pełny scenariusz pozostaje otwarty.

**Próba 2026-12-04:** `AddContent` i `AddControl` utworzyły testowy Content i Textblock, odczytano 8 atrybutów, `RemoveControl` i `Item.Remove` zwróciły `true`. Widoczność w edytorze i utrwalenie po ponownym otwarciu nie zostały jeszcze sprawdzone. `GetControl` dla istniejącego `DashboardTitle` nadal zwraca `null` mimo `IsOpenAndReady=true`; `LastError` jest pusty.

- [ ] Wyjaśnić przypadek, w którym `GetAllIdentifiers` zwrócił identyfikator, a `GetControl` dał `null`. Potwierdzić odczyt istniejącej kontrolki i jej atrybutów. **2026-12-04:** lista zawiera 94 identyfikatory, w tym `DashboardTitle` i `EnergyDashboard`, ale `GetControl` zwrócił `null` dla obu. Punkt pozostaje otwarty.
- [ ] Dodać i usunąć natywną kontrolkę przez MCP. Sprawdzić rodzica, identyfikator, położenie, atrybuty i widoczność w Engineering.
- [x] Zmienić pojedynczy i zbiorcze atrybuty. Sprawdzić właściwość liczbową, złożony atrybut JSON i binding do symbolu wewnętrznego.
- [ ] Utworzyć folder i dodać View, Content oraz User Control. Sprawdzić rejestrację, zmianę nazwy, dodanie istniejącego pliku i usunięcie.
- [ ] Utworzyć projekt z szablonu `TwinCAT HMI Project` i sprawdzić `IsReady`. Osobno sprawdzić kandydaturę `TwinCAT HMI Framework Project` i typ wygenerowanego projektu.
- [ ] Sprawdzić `GetConfigValue` i `ChangeConfig` na testowym ustawieniu widoku startowego, motywu oraz skalowania. Porównać wynik po ponownym otwarciu.
- [ ] Porównać drzewo DTE i HMI, w tym zgłoszoną różnicę `ChildCount` 14 i `Childs` 13.

## 3. Build i podgląd

**2026-12-04 — serwer testowy:** lokalny serwer HMI na porcie 1010 odpowiadał HTTP 401 przed logowaniem. Po logowaniu przez WebSocket i użyciu otrzymanej sesji odpowiedział HTTP 200. To potwierdza dostęp do serwera, a nie działanie narzędzi publikacji MCP.

**Próba 2026-12-04:** dla `TcHmiProject1` `IsReady=true`, `Build(Debug, false)=true`, `LastError` pusty. `SaveAllFiles` zakończyło się, a ponowny `GetSource` miał tę samą sumę kontrolną. Przypadek błędnego buildu i ponowne otwarcie pozostają do sprawdzenia.

- [ ] Uruchomić `hmi_Project_Build` dla poprawnego projektu i projektu z celowym błędem. Porównać zwrócone wartości, `LastError` i diagnostykę Engineering.
- [ ] Sprawdzić `Clean` i ponowny build oraz obecność zmienionego Content w plikach wynikowych.
- [ ] Otworzyć podgląd przez MCP. Sprawdzić widok i odczyt wartości symboli na desktopie oraz przy szerokości telefonu. Wcześniejszy build z MSBuild przeszedł, a próba przeglądarkowa zatrzymała się na WebSocket. Te wyniki nie potwierdzają działania MCP Build ani LiveView.

## 4. Symbole i serwer

**Próba 2026-12-04 — mieszany odczyt:** `ReadSymbols` dla jednego mapowanego i jednego brakującego symbolu zwróciło `null`. `LastError` wskazało kod `513`, `SYMBOL_NOT_MAPPED`. Odpowiedź zawierała również identyfikator sesji, którego nie zapisano w notatce. Należy uważać na ujawnianie pełnego `LastError` w logach. Testowe mapowanie usunięto i potwierdzono brak.

**Próba 2026-12-04 — zapis tekstu:** dla tymczasowego mapowania offline `string` `WriteSymbol` zwróciło `true`, odczyt `po`; `WriteSymbols` zwróciło `true`, odczyt `zmienione`. Przy analogicznej próbie `integer` oba zwróciły `false`, `LastError=server request`. Mapowania testowe usunięto. Potrzebna dalsza diagnoza formatowania wartości liczbowych i potwierdzenie na innych typach.

**Próba 2026-12-04 — zapis do tymczasowego mapowania offline `integer`:** wartość początkowa `851`. `WriteSymbol("852")` zwróciło `false`, odczyt nadal `851`. `WriteSymbolJson("853")` zwróciło `true`, odczyt `853`. `WriteSymbols` z instancją wartości `854` zwróciło `false`, odczyt nadal `853`. Mapowanie usunięto przez `UnMapSymbol=true`, a `GetMappedSymbol` zwróciło `null`. Przyczyna dwóch wyników `false` wymaga ustalenia; pełnego scenariusza nie odhaczono.

**Próba 2026-12-04 — mapowanie offline i odczyt:** `MapOfflineSymbol` utworzyło `McpOfflinePortTest_1204` (`integer`, wartość domyślna 851) na podstawie przykładowego `ADS.Config::RUNTIMES::PLC1::PORT`, z `online=false`. `GetMappedSymbol` zwróciło domenę `TcHmiSrv` i typ `integer`, `ReadSymbol` wartość `851`, `ReadSymbols` jeden wynik. `UnMapSymbol(TcHmiSrv, removeHistorizedData=false)=true`, ponowny `GetMappedSymbol=null`. Częściowo błędna lista i mapowanie online pozostają do sprawdzenia.

**Próba 2026-12-04 — istniejący symbol:** `Diag_Group1State` odczytano jako typ `String`, wartość `Run`, `Persist=false`, `IsReadonly=false`. `GetDefaultValueJson` zwróciło poprawny tekst JSON `\"Run\"`.

**Próba 2026-12-04 — zmiana wartości:** na tymczasowym symbolu `McpInternalCheck_1204` `set_DefaultValue` zmieniło odczyt tego samego uchwytu z `42` na `77`, lecz nowy `GetInternalSymbol` zwrócił `42`. `RemoveInternalSymbol=false`, po czym `GetInternalSymbol=null`. Setter obiektu nie potwierdził trwałej zmiany konfiguracji. Nie odhaczono pełnego scenariusza.

**Próba 2026-12-04:** utworzono `McpTest_20261204_1325`, odczytano typ `Number` i wartość `42`. `RemoveInternalSymbol` zwróciło `false`, ale ponowny `GetInternalSymbol` zwrócił `null` i symbol nie występuje w pliku konfiguracji. Semantyka wyniku usuwania wymaga wyjaśnienia. Przypadek zmiany i ponownego otwarcia pozostaje otwarty.

- [x] Odczytać mapowania bez wymuszenia odświeżenia. W `TwinCAT Project1` lista była pusta.
- [x] Wywołać `ReadSymbol` i `ReadSymbols` z nieistniejącą nazwą. Oba zwróciły `null`.
- [ ] Dodać symbol wewnętrzny z wartością początkową, odczytać definicję, zmienić i usunąć go. Potwierdzić trwałość definicji po ponownym otwarciu.
- [ ] Przygotować mapowanie testowe i odczytać wartość oraz typ przez `ReadSymbol` i `ReadSymbols`. Sprawdzić również listę z poprawnym i brakującym symbolem.
- [ ] Sprawdzić zapis wartości i odczyt kontrolny na izolowanym serwerze. Wykonać wariant pojedynczy, zbiorczy i JSON.
- [ ] Sprawdzić mapowanie online i offline, odświeżenie, wariant Server3 oraz usunięcie mapowania.
- [ ] Sprawdzić rozszerzenia, TMC, konfigurację Scope, historyzację, Start i Shutdown odpowiednio do dostępności testowego runtime.

## 5. Pozostałe obszary i odporność

**Próba 2026-12-04 — błędne uchwyty:** nieznany uchwyt w `Item_get_Name` zwrócił `isError=true` z komunikatem o braku klucza. Uchwyt projektu przekazany do `File_GetSource` zwrócił `isError=true` i `Object does not match target type`. Wygaśnięcie uchwytu po restarcie wymaga osobnego sprawdzenia.

**Próba 2026-12-04 — GetUser/GetGroup:** `GetGroup` odnalazło `__SystemAdministrators`. `Group.GetUsers(TcHmiUserManagement)` wskazało użytkownika `__SystemAdministrator`, natomiast `Permissions.GetUser` dla tej samej domeny i nazwy zwróciło `null`; ogólna lista `Users` była pusta. Przyczyna rozbieżności pozostaje do sprawdzenia.

**Próba 2026-12-04 — odczyt uprawnień i receptur:** MCP zwróciło domenę `TcHmiUserManagement`, 4 grupy, 0 użytkowników w liście ogólnej i 0 receptur/typów. Z pierwszej grupy pobrano nazwę, stan, prawa plików i symboli oraz listę użytkowników. Puste wyniki nie potwierdzają działania odczytu istniejących receptur ani użytkownika z listy ogólnej.

**Próba 2026-12-04 — pomocnicze NuGet i szablony:** `ParseNuGetFileName` prawidłowo rozpoznało `Beckhoff.TwinCAT.HMI.Framework.14.8.48.nupkg`; `GetFileExtension(View)=.view`, `ToTemplateName(View)=View`. `hmi_nuget_version_range` dla zakresu `[1.0,2.0)` zwróciło `true` dla `0.1`, `1.0`, `1.5`, `2.0` i `3.0`. Odczyty poza zakresem są błędne; narzędzie niezaliczone i nie należy na nim polegać.

**Próba 2026-12-04 — walidacja profilu:** tymczasowy obiekt profilu otrzymał adres lokalnego serwera, użytkownika i hasło. Odczyt adresu i użytkownika był zgodny, a argument hasła był obecny w procesie. `IsValidPublishProfile_2` zwróciło `false`. `LastError` zawierał `ArgumentNullException` dla parametru `password`; przyczyna i pochodzenie błędu wymagają dalszego ustalenia. Niezależne logowanie WebSocket do serwera i żądanie HTTP z sesją zakończyły się kodem 200. Ustawienie właściwości utworzyło profil w `tchmipublish.config.json` wraz z hasłem w polu `encryptedTcHmiServerPassword` — jego wartość była taka sama jak wprowadzony tekst. Profil usunięto przez MCP, po teście plik nie zawiera profilów i według Git nie ma zmian. Nie podawaj sekretów tej metodzie bez wyjaśnienia zachowania; publikacji nie wykonywano.

**Próba 2026-12-04 — lokalizacja:** `AddLocalizationEntry` dodało testowy klucz do plików `en` i `de`, a `RemoveLocalizationEntry` usunęło go z obu. Po teście pliki lokalizacji nie miały zmian według Git. Zmiana tekstu i NuGet pozostają do sprawdzenia.

- [ ] Sprawdzić tworzenie, modyfikację i usuwanie lokalizacji oraz dodanie i usunięcie pakietu NuGet.
- [ ] Sprawdzić testowe konta, grupy, członkostwo i uprawnienia do pliku, kontrolki oraz symbolu.
- [ ] Sprawdzić tworzenie, modyfikację, import, eksport oraz aktywację testowej receptury.
- [ ] Sprawdzić profil, `Publish`, callback i wynik na celu testowym. Osobno sprawdzić niedostępny cel.
- [ ] Sprawdzić kilka sesji Engineering, wygaśnięcie uchwytu po restarcie i uchwyt niezgodnego typu.
- [ ] Sprawdzić przeciążenia, `false`, `null`, enumy, tablice, równoczesne żądania i operacje przekraczające zwykły czas wykonania.
- [ ] Po testach uzupełnić raport i katalog agenta. Wskazać oddzielnie wynik analizy plików, działania w Engineering i prób runtime.


## Katalog narzędzi do odhaczenia

Wszystkie 388 nazw z aktualnego `tools/list`, w tym przeciążenia i akcesory właściwości. Zaznaczone pozycje mają potwierdzony co najmniej jeden opisany przypadek. Szczegóły pozostałych wcześniejszych prób znajdziesz w `reports/hmi-mcp-read.md`. Przypadki wymagane do zaliczenia scenariusza są opisane powyżej.

### Sesja IDE, projekty i błędy (30)

- [x] `hmi_sessions` — Wylicza widoczne instancje IDE i ścieżki otwartych rozwiązań.
- [x] `hmi_structure` — Czyta drzewo projektów i elementów DTE do 32 poziomów potomnych.
- [x] `hmi_connect` — Pobiera główny interfejs automatyzacji wybranej sesji.
- [x] `hmi_Automation_get_Version` — Czyta właściwość `Version`.
- [ ] `hmi_Automation_set_Version` — Ustawia właściwość `Version`.
- [ ] `hmi_Automation_SuppressUi` — Ustawia tłumienie interfejsu Engineering.
- [x] `hmi_Automation_SaveAllFiles` — Zapisuje wszystkie pliki sesji.
- [ ] `hmi_Automation_CloseSolution` — Zamyka rozwiązanie.
- [x] `hmi_Automation_GetProcessId` — Pobiera PID procesu Engineering.
- [x] `hmi_Automation_GetProjects` — Pobiera projekty rozwiązania przez DTE.
- [x] `hmi_Automation_GetHmiProjects` — Pobiera projekty HMI rozwiązania.
- [ ] `hmi_Automation_CreateProject` — Tworzy projekt.
- [ ] `hmi_Automation_CreateHmiProject` — Tworzy projekt HMI.
- [ ] `hmi_Automation_ShowToolWindow` — Otwiera wskazane okno Engineering.
- [ ] `hmi_Automation_GetHmiProject` — Pobiera projekt HMI.
- [ ] `hmi_Automation_GetHmiProject_2` — Pobiera projekt HMI.
- [x] `hmi_Automation_GetHmiFile` — Pobiera plik HMI.
- [ ] `hmi_AutomationError_get_LastError` — Czyta właściwość `LastError`.
- [ ] `hmi_AutomationError_get_ErrorCode` — Czyta właściwość `ErrorCode`.
- [ ] `hmi_Base_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_Base_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_Base_get_DteProject` — Czyta właściwość `DteProject`.
- [x] `hmi_Base_get_DteProjectItem` — Czyta właściwość `DteProjectItem`.
- [ ] `hmi_Base_set_DteProjectItem` — Ustawia właściwość `DteProjectItem`.
- [ ] `hmi_Error_get_LastError` — Czyta właściwość `LastError`.
- [ ] `hmi_ProjectInformation_get_Owner` — Czyta właściwość `Owner`.
- [ ] `hmi_ProjectInformation_get_ProjectDirectory` — Czyta właściwość `ProjectDirectory`.
- [x] `hmi_ProjectInformation_get_ProjectName` — Czyta właściwość `ProjectName`.
- [ ] `hmi_ProjectInformation_get_ProjectGuid` — Czyta właściwość `ProjectGuid`.
- [ ] `hmi_ProjectInformation_get_HasSccFlag` — Czyta właściwość `HasSccFlag`.

### Elementy projektu, pliki i szablony (31)

- [x] `hmi_HmiTemplatesUtils_ToTemplateName` — Zwraca nazwę szablonu.
- [x] `hmi_HmiTemplatesUtils_GetFileExtension` — Pobiera rozszerzenie pliku szablonu.
- [x] `hmi_File_GetSource` — Pobiera tekst źródłowy pliku.
- [x] `hmi_File_SetSource` — Ustawia tekst źródłowy pliku.
- [x] `hmi_File_GetAllIdentifiers` — Pobiera identyfikatory kontrolek w pliku.
- [x] `hmi_File_GetChildIdentifiers` — Pobiera identyfikatory bezpośrednich dzieci.
- [x] `hmi_File_GetControl` — Pobiera kontrolkę. Dotychczasowa próba zwróciła `null`.
- [x] `hmi_File_AddControl` — Dodaje kontrolkę.
- [x] `hmi_File_AddControlBefore` — Dodaje kontrolkę przed wskazanym elementem.
- [x] `hmi_File_AddControlAfter` — Dodaje kontrolkę za wskazanym elementem.
- [x] `hmi_File_RemoveControl` — Usuwa kontrolkę.
- [ ] `hmi_File_Beautify` — Formatuje źródło pliku. **2026-12-04:** dla testowego Content wywołanie bez błędu zmieniło źródło ze 170 na 330 znaków, ale odczyt nadal miał jedną linię; nie potwierdzono poprawności formatowania. Plik usunięto i wyczyszczono jego wpis konfiguracji przez MCP; `Remove` zwróciło `false`.
- [x] `hmi_File_Open` — Otwiera plik w IDE.
- [x] `hmi_File_Close` — Zamyka plik w IDE.
- [x] `hmi_File_IsOpen` — Sprawdza, czy plik jest otwarty.
- [x] `hmi_File_IsOpenAndReady` — Sprawdza gotowość otwartego pliku.
- [x] `hmi_Item_get_Name` — Czyta właściwość `Name`.
- [x] `hmi_Item_set_Name` — Ustawia właściwość `Name`.
- [x] `hmi_Item_get_PathName` — Czyta właściwość `PathName`.
- [x] `hmi_Item_get_Parent` — Czyta właściwość `Parent`.
- [ ] `hmi_Item_get_ChildCount` — Czyta właściwość `ChildCount`. **2026-12-04:** dwukrotnie 17 dla projektu, podczas gdy `Childs` zwróciło 16 nazwanych elementów. Przyczyna rozbieżności nieustalona.
- [x] `hmi_Item_get_Childs` — Czyta właściwość `Childs`.
- [x] `hmi_Item_Remove` — Usuwa wskazany element lub wpis.
- [x] `hmi_Item_LookupChild` — Wyszukuje element potomny.
- [x] `hmi_Item_AddFolder` — Dodaje folder.
- [ ] `hmi_Item_AddItem` — Dodaje element z szablonu.
- [x] `hmi_Item_AddItem_2` — Dodaje element z szablonu.
- [ ] `hmi_Item_AddExistingItem` — Dodaje istniejący element.
- [ ] `hmi_Item_AddExistingItem_2` — Dodaje istniejący element.
- [x] `hmi_Item_DeleteChild` — Usuwa element potomny.
- [x] `hmi_list_templates` — Wylicza nazwy szablonów z lokalnej DLL.

### Kontrolki i atrybuty (26)

- [x] `hmi_Control_get_Attributes` — Czyta właściwość `Attributes`.
- [x] `hmi_Control_ChangeAttribute` — Zmienia atrybut kontrolki.
- [x] `hmi_Control_ChangeAttributes` — Zmienia atrybuty kontrolki.
- [ ] `hmi_Control_AddLocalization` — Dodaje lokalizację.
- [ ] `hmi_Control_GetPermissions` — Pobiera uprawnienia kontrolki.
- [ ] `hmi_Control_GetPermissions_2` — Pobiera uprawnienia kontrolki.
- [ ] `hmi_Control_SetPermission` — Ustawia uprawnienie.
- [ ] `hmi_Control_SetPermission_2` — Ustawia uprawnienie.
- [ ] `hmi_Control_RemovePermission` — Usuwa uprawnienie.
- [ ] `hmi_Control_RemovePermission_2` — Usuwa uprawnienie.
- [ ] `hmi_ControlAccessRight_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_ControlAccessRight_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_ControlAccessRight_get_Access` — Czyta właściwość `Access`.
- [ ] `hmi_ControlAccessRight_set_Access` — Ustawia właściwość `Access`.
- [ ] `hmi_ControlAccessRight_get_GroupName` — Czyta właściwość `GroupName`.
- [ ] `hmi_ControlAccessRight_set_GroupName` — Ustawia właściwość `GroupName`.
- [ ] `hmi_ControlAccessRight_get_GroupPermission` — Czyta właściwość `GroupPermission`.
- [ ] `hmi_ControlAccessRight_set_GroupPermission` — Ustawia właściwość `GroupPermission`.
- [ ] `hmi_ControlAttribute_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_ControlAttribute_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [x] `hmi_ControlAttribute_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_ControlAttribute_set_Name` — Ustawia właściwość `Name`.
- [x] `hmi_ControlAttribute_get_Value` — Czyta właściwość `Value`.
- [ ] `hmi_ControlAttribute_set_Value` — Ustawia właściwość `Value`.
- [x] `hmi_ControlAttribute_get_IsComplex` — Czyta właściwość `IsComplex`.
- [x] `hmi_ControlAttribute_set_IsComplex` — Ustawia właściwość `IsComplex`.

### Projekt HMI, konfiguracja i fabryki obiektów (61)

- [ ] `hmi_Project_ToggleSubscriptionMode` — Ustawia tryb subskrypcji projektu.
- [x] `hmi_Project_IsReady` — Sprawdza gotowość projektu.
- [ ] `hmi_Project_ShowInBrowser` — Otwiera podgląd w przeglądarce.
- [ ] `hmi_Project_RefreshSymbols` — Odświeża symbole.
- [x] `hmi_Project_Build` — Buduje projekt w podanej konfiguracji rozwiązania.
- [ ] `hmi_Project_Clean` — Czyści wynik budowania projektu.
- [ ] `hmi_Project_GetPublishProfile` — Pobiera profil publikacji.
- [ ] `hmi_Project_IsValidPublishProfile` — Sprawdza poprawność profilu publikacji.
- [ ] `hmi_Project_IsValidPublishProfile_2` — Sprawdza poprawność profilu publikacji.
- [ ] `hmi_Project_Publish` — Rozpoczyna publikację przy użyciu profilu.
- [ ] `hmi_Project_Publish_2` — Rozpoczyna publikację przy użyciu profilu.
- [ ] `hmi_Project_GetPublishResult` — Pobiera wynik publikacji.
- [x] `hmi_Project_GetNuGetSources` — Pobiera źródła NuGet projektu.
- [ ] `hmi_Project_AddNuGetPackage` — Dodaje pakiet NuGet.
- [ ] `hmi_Project_RemoveNuGetPackage` — Usuwa pakiet NuGet.
- [x] `hmi_Project_AddLocalizationEntry` — Dodaje wpis lokalizacji.
- [x] `hmi_Project_AddLocalizationEntries` — Dodaje wpisy lokalizacji.
- [x] `hmi_Project_RemoveLocalizationEntry` — Usuwa wpis lokalizacji.
- [x] `hmi_Project_RemoveLocalizationEntries` — Usuwa wpisy lokalizacji.
- [x] `hmi_Project_GetConfigValue` — Pobiera wartość pola konfiguracji.
- [ ] `hmi_Project_ChangeConfig` — Zmienia pole konfiguracji.
- [x] `hmi_Project_ChangeTheme` — Zmienia motyw.
- [ ] `hmi_Project_ChangeLocale` — Zmienia ustawienie języka.
- [x] `hmi_Project_ChangeScaleMode` — Zmienia tryb skalowania.
- [x] `hmi_Project_ChangeStartupView` — Zmienia widok startowy.
- [ ] `hmi_Project_ChangeWebsocketIntervalTime` — Zmienia interwał WebSocket.
- [ ] `hmi_Project_ChangeWebsocketTimeout` — Zmienia limit czasu WebSocket.
- [ ] `hmi_Project_ChangeWebsocketSystemTimeout` — Zmienia systemowy limit czasu WebSocket.
- [ ] `hmi_Project_ChangeLoginPage` — Zmienia stronę logowania.
- [x] `hmi_Project_GetProjectInformation` — Pobiera informacje o projekcie.
- [x] `hmi_Project_IsPublishRunning` — Sprawdza, czy publikacja trwa.
- [ ] `hmi_Project_Rename` — Zmienia nazwę projektu.
- [ ] `hmi_Project_GetServerInterface` — Udostępnia interfejs `Server`.
- [x] `hmi_Project_GetPermissionInterface` — Udostępnia interfejs `Permission`.
- [x] `hmi_Project_GetRecipeInterface` — Udostępnia interfejs `Recipe`.
- [ ] `hmi_Project_GetControlInstance` — Pobiera instancję `Control` do kolejnych wywołań.
- [x] `hmi_Project_GetProfileInstance` — Pobiera instancję `Profile` do kolejnych wywołań.
- [x] `hmi_Project_GetLocalizationEntryInstance` — Pobiera instancję `LocalizationEntry` do kolejnych wywołań.
- [x] `hmi_Project_GetLocalizationEntryInstance_2` — Pobiera instancję `LocalizationEntry` do kolejnych wywołań.
- [ ] `hmi_Project_GetControlAttributeInstance` — Pobiera instancję `ControlAttribute` do kolejnych wywołań.
- [x] `hmi_Project_GetControlAttributeInstance_2` — Pobiera instancję `ControlAttribute` do kolejnych wywołań.
- [ ] `hmi_Project_GetControlAccessRightInstance` — Pobiera instancję `ControlAccessRight` do kolejnych wywołań.
- [ ] `hmi_Project_GetFilePermissionInstance` — Pobiera instancję `FilePermission` do kolejnych wywołań.
- [ ] `hmi_Project_GetMappedSymbolInstance` — Pobiera instancję `MappedSymbol` do kolejnych wywołań.
- [ ] `hmi_Project_GetNuGetSourceInstance` — Pobiera instancję `NuGetSource` do kolejnych wywołań.
- [ ] `hmi_Project_GetServerExtensionInstance` — Pobiera instancję `ServerExtension` do kolejnych wywołań.
- [x] `hmi_Project_GetSymbolInstance` — Pobiera instancję `Symbol` do kolejnych wywołań.
- [ ] `hmi_Project_GetSymbolPermissionInstance` — Pobiera instancję `SymbolPermission` do kolejnych wywołań.
- [ ] `hmi_Project_GetInternalSymbolInstance` — Pobiera instancję `InternalSymbol` do kolejnych wywołań.
- [x] `hmi_Project_GetInternalSymbolInstance_2` — Pobiera instancję `InternalSymbol` do kolejnych wywołań.
- [ ] `hmi_Project_GetHistorizeSettingsInstance` — Pobiera instancję `HistorizeSettings` do kolejnych wywołań.
- [ ] `hmi_Project_GetRecordingSettingsInstance` — Pobiera instancję `RecordingSettings` do kolejnych wywołań.
- [x] `hmi_Project_AddView` — Dodaje widok.
- [x] `hmi_Project_AddContent` — Dodaje plik Content.
- [x] `hmi_Project_AddUserControl` — Dodaje User Control.
- [ ] `hmi_Project_AddLocalization` — Dodaje lokalizację.
- [ ] `hmi_Project_AddTheme` — Dodaje motyw.
- [x] `hmi_Project_AddInternalSymbol` — Dodaje symbol wewnętrzny.
- [x] `hmi_Project_GetInternalSymbol` — Pobiera symbol wewnętrzny.
- [ ] `hmi_Project_RemoveInternalSymbol` — Usuwa symbol wewnętrzny.
- [ ] `hmi_Project_RemoveInternalSymbol_2` — Usuwa symbol wewnętrzny. **2026-12-04:** dla symbolu testowego zwróciło `false`, mimo że kolejne `GetInternalSymbol` potwierdziło jego brak także po zapisie. Przed dodaniem zmieniono `DefaultValue` z 42 na 77, a odczyt dodanego symbolu zwrócił 77.

### Lokalizacje (11)

- [ ] `hmi_LocalizationEntry_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_LocalizationEntry_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [x] `hmi_LocalizationEntry_get_Name` — Czyta właściwość `Name`.
- [x] `hmi_LocalizationEntry_set_Name` — Ustawia właściwość `Name`.
- [x] `hmi_LocalizationEntry_get_Value` — Czyta właściwość `Value`.
- [x] `hmi_LocalizationEntry_set_Value` — Ustawia właściwość `Value`.
- [ ] `hmi_LocalizationItem_get_DteProjectItem` — Czyta właściwość `DteProjectItem`.
- [ ] `hmi_LocalizationItem_get_Entries` — Czyta właściwość `Entries`.
- [ ] `hmi_LocalizationItem_AddEdit` — Dodaje lub aktualizuje wpis językowy.
- [ ] `hmi_LocalizationItem_Remove` — Usuwa wskazany element lub wpis.
- [ ] `hmi_LocalizationItem_GetItemInterface` — Udostępnia interfejs `Item`.

### Pakiety i źródła NuGet (11)

- [ ] `hmi_NuGetSource_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_NuGetSource_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_NuGetSource_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_NuGetSource_get_Source` — Czyta właściwość `Source`.
- [ ] `hmi_TcHmiAutomationUtilities_SupportedVisualStudios` — Wylicza obsługiwane wersje Visual Studio.
- [ ] `hmi_TcHmiAutomationUtilities_AddNuGetPackage` — Dodaje pakiet NuGet.
- [ ] `hmi_TcHmiAutomationUtilities_AddNuGetPackage_2` — Dodaje pakiet NuGet.
- [ ] `hmi_TcHmiAutomationUtilities_AddNuGetPackageFile` — Dodaje pakiet NuGet z pliku.
- [ ] `hmi_TcHmiAutomationUtilities_RemoveNuGetPackage` — Usuwa pakiet NuGet.
- [x] `hmi_TcHmiNuGetFileIdentifier_ParseNuGetFileName` — Rozpoznaje identyfikator i wersję z nazwy pakietu.
- [ ] `hmi_nuget_version_range` — Sprawdza, czy wersja kandydata mieści się w zakresie.

### Symbole, serwer i rozszerzenia (62)

- [ ] `hmi_InternalSymbol_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_InternalSymbol_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [x] `hmi_InternalSymbol_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_InternalSymbol_set_Name` — Ustawia właściwość `Name`.
- [x] `hmi_InternalSymbol_get_Datatype` — Czyta właściwość `Datatype`.
- [ ] `hmi_InternalSymbol_set_Datatype` — Ustawia właściwość `Datatype`.
- [x] `hmi_InternalSymbol_get_DefaultValue` — Czyta właściwość `DefaultValue`.
- [x] `hmi_InternalSymbol_set_DefaultValue` — Ustawia właściwość `DefaultValue`.
- [x] `hmi_InternalSymbol_get_Persist` — Czyta właściwość `Persist`.
- [x] `hmi_InternalSymbol_set_Persist` — Ustawia właściwość `Persist`.
- [x] `hmi_InternalSymbol_get_IsReadonly` — Czyta właściwość `IsReadonly`.
- [x] `hmi_InternalSymbol_set_IsReadonly` — Ustawia właściwość `IsReadonly`.
- [ ] `hmi_InternalSymbol_SetDefaultValueJson` — Ustawia wartość domyślną w formacie JSON.
- [x] `hmi_InternalSymbol_GetDefaultValueJson` — Pobiera wartość domyślną w formacie JSON.
- [ ] `hmi_MappedSymbol_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_MappedSymbol_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [x] `hmi_MappedSymbol_get_Domain` — Czyta właściwość `Domain`.
- [ ] `hmi_MappedSymbol_get_Hidden` — Czyta właściwość `Hidden`.
- [ ] `hmi_MappedSymbol_get_MappedName` — Czyta właściwość `MappedName`.
- [ ] `hmi_MappedSymbol_get_ReadOnly` — Czyta właściwość `ReadOnly`.
- [x] `hmi_MappedSymbol_get_Type` — Czyta właściwość `Type`.
- [ ] `hmi_MappedSymbol_get_DataTypeDisplayName` — Czyta właściwość `DataTypeDisplayName`.
- [ ] `hmi_MappedSymbol_get_HistorizeSettings` — Czyta właściwość `HistorizeSettings`.
- [ ] `hmi_MappedSymbol_ApplyHistorizeSettings` — Stosuje ustawienia historyzacji mapowania.
- [ ] `hmi_Server_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_Server_GetServerExtensions` — Pobiera rozszerzenia serwera.
- [ ] `hmi_Server_GetMetadata` — Pobiera metadane serwera.
- [x] `hmi_Server_WriteSymbol` — Zapisuje symbol.
- [x] `hmi_Server_WriteSymbols` — Zapisuje symbole.
- [x] `hmi_Server_WriteSymbolJson` — Zapisuje wartość symbolu z tekstu JSON.
- [x] `hmi_Server_ReadSymbol` — Odczytuje symbol. Sprawdzono tylko brakujący symbol (`null`).
- [x] `hmi_Server_ReadSymbols` — Odczytuje symbole. Sprawdzono tylko listę z brakującym symbolem (`null`).
- [x] `hmi_Server_GetMappedSymbols` — Pobiera mapowania symboli. Potwierdzono pustą listę. Przypadek z mapowaniem pozostaje do sprawdzenia.
- [x] `hmi_Server_GetMappedSymbol` — Pobiera mapowanie symbolu.
- [ ] `hmi_Server_MapSymbol` — Tworzy mapowanie symbolu.
- [x] `hmi_Server_MapOfflineSymbol` — Tworzy mapowanie offline.
- [x] `hmi_Server_UnMapSymbol` — Usuwa mapowanie.
- [ ] `hmi_Server_Shutdown` — Zatrzymuje serwer HMI.
- [ ] `hmi_Server_Start` — Uruchamia serwer HMI.
- [ ] `hmi_Server_RefreshSymbols` — Odświeża symbole.
- [ ] `hmi_Server_AttachTmcFile` — Dołącza plik TMC.
- [ ] `hmi_Server_DetachTmcFile` — Odłącza plik TMC.
- [ ] `hmi_Server2_AddScopeConfig` — Dodaje konfigurację Scope.
- [ ] `hmi_Server2_RemoveScopeConfig` — Usuwa konfigurację Scope.
- [ ] `hmi_Server3_MapSymbol` — Tworzy mapowanie symbolu.
- [ ] `hmi_ServerExtension_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_ServerExtension_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_ServerExtension_get_ServerCtx` — Czyta właściwość `ServerCtx`.
- [ ] `hmi_ServerExtension_get_RuntimeIdentifier` — Czyta właściwość `RuntimeIdentifier`.
- [ ] `hmi_ServerExtension_get_TargetPlatform` — Czyta właściwość `TargetPlatform`.
- [ ] `hmi_ServerExtension_get_DomainName` — Czyta właściwość `DomainName`.
- [ ] `hmi_ServerExtension_get_State` — Czyta właściwość `State`.
- [ ] `hmi_ServerExtension_get_Loaded` — Czyta właściwość `Loaded`.
- [ ] `hmi_ServerExtension_get_ConfigVersion` — Czyta właściwość `ConfigVersion`.
- [ ] `hmi_ServerExtension_get_Version` — Czyta właściwość `Version`.
- [ ] `hmi_ServerExtension_get_Guid` — Czyta właściwość `Guid`.
- [ ] `hmi_ServerExtension_Disable` — Wyłącza rozszerzenie.
- [ ] `hmi_ServerExtension_Enable` — Włącza rozszerzenie.
- [ ] `hmi_Symbol_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_Symbol_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [x] `hmi_Symbol_get_SymbolName` — Czyta właściwość `SymbolName`.
- [x] `hmi_Symbol_get_Value` — Czyta właściwość `Value`.

### Historyzacja i rejestracja (16)

- [ ] `hmi_HistorizeSettings_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_HistorizeSettings_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_HistorizeSettings_get_Interval` — Czyta właściwość `Interval`.
- [ ] `hmi_HistorizeSettings_set_Interval` — Ustawia właściwość `Interval`.
- [ ] `hmi_HistorizeSettings_get_RowLimit` — Czyta właściwość `RowLimit`.
- [ ] `hmi_HistorizeSettings_set_RowLimit` — Ustawia właściwość `RowLimit`.
- [ ] `hmi_HistorizeSettings_get_MaxEntries` — Czyta właściwość `MaxEntries`.
- [ ] `hmi_HistorizeSettings_set_MaxEntries` — Ustawia właściwość `MaxEntries`.
- [ ] `hmi_HistorizeSettings_get_RecordingSettings` — Czyta właściwość `RecordingSettings`.
- [ ] `hmi_HistorizeSettings_set_RecordingSettings` — Ustawia właściwość `RecordingSettings`.
- [ ] `hmi_RecordingSettings_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_RecordingSettings_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_RecordingSettings_get_PublishConfiguration` — Czyta właściwość `PublishConfiguration`.
- [ ] `hmi_RecordingSettings_set_PublishConfiguration` — Ustawia właściwość `PublishConfiguration`.
- [ ] `hmi_RecordingSettings_get_Recording` — Czyta właściwość `Recording`.
- [ ] `hmi_RecordingSettings_set_Recording` — Ustawia właściwość `Recording`.

### Użytkownicy, grupy i uprawnienia (68)

- [ ] `hmi_FilePermission_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_FilePermission_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_FilePermission_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_FilePermission_set_Name` — Ustawia właściwość `Name`.
- [ ] `hmi_FilePermission_get_AccessRight` — Czyta właściwość `AccessRight`.
- [ ] `hmi_FilePermission_set_AccessRight` — Ustawia właściwość `AccessRight`.
- [ ] `hmi_Group_get_Project` — Czyta właściwość `Project`.
- [ ] `hmi_Group_get_Permissions` — Czyta właściwość `Permissions`.
- [x] `hmi_Group_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_Group_set_Name` — Ustawia właściwość `Name`.
- [x] `hmi_Group_get_Enabled` — Czyta właściwość `Enabled`.
- [ ] `hmi_Group_set_Enabled` — Ustawia właściwość `Enabled`.
- [x] `hmi_Group_get_SymbolAccess` — Czyta właściwość `SymbolAccess`.
- [ ] `hmi_Group_set_SymbolAccess` — Ustawia właściwość `SymbolAccess`.
- [ ] `hmi_Group_get_SymbolAccessString` — Czyta właściwość `SymbolAccessString`.
- [x] `hmi_Group_get_FileAccess` — Czyta właściwość `FileAccess`.
- [ ] `hmi_Group_set_FileAccess` — Ustawia właściwość `FileAccess`.
- [ ] `hmi_Group_get_FileAccessString` — Czyta właściwość `FileAccessString`.
- [ ] `hmi_Group_get_SymbolPermissions` — Czyta właściwość `SymbolPermissions`.
- [ ] `hmi_Group_get_FilePermissions` — Czyta właściwość `FilePermissions`.
- [x] `hmi_Group_GetUsers` — Pobiera użytkowników.
- [ ] `hmi_Group_ApplySettings` — Stosuje ustawienia obiektu.
- [ ] `hmi_Group2_SetFilePermission` — Ustawia uprawnienie do pliku.
- [ ] `hmi_Group2_SetSymbolPermission` — Ustawia uprawnienie do symbolu.
- [ ] `hmi_Permissions_get_Project` — Czyta właściwość `Project`.
- [x] `hmi_Permissions_get_AvailableDomains` — Czyta właściwość `AvailableDomains`.
- [ ] `hmi_Permissions_get_Users` — Czyta właściwość `Users`.
- [x] `hmi_Permissions_get_Groups` — Czyta właściwość `Groups`.
- [ ] `hmi_Permissions_RefreshData` — Odświeża dane uprawnień.
- [ ] `hmi_Permissions_GetUser` — Pobiera użytkownika.
- [x] `hmi_Permissions_GetGroup` — Pobiera grupę.
- [ ] `hmi_Permissions_AddUser` — Dodaje użytkownika.
- [ ] `hmi_Permissions_RemoveUser` — Usuwa użytkownika.
- [ ] `hmi_Permissions_RemoveUsers` — Usuwa użytkowników.
- [ ] `hmi_Permissions_RemoveUser_2` — Usuwa użytkownika.
- [ ] `hmi_Permissions_AddGroup` — Dodaje grupę.
- [ ] `hmi_Permissions_RemoveGroup` — Usuwa grupę.
- [ ] `hmi_Permissions_RemoveGroups` — Usuwa grupy.
- [ ] `hmi_Permissions_RemoveGroup_2` — Usuwa grupę.
- [ ] `hmi_Permissions_AddUserToGroup` — Dodaje użytkownika do grupy.
- [ ] `hmi_Permissions_AddUsersToGroup` — Dodaje użytkowników do grupy.
- [ ] `hmi_Permissions_RemoveUserFromGroup` — Usuwa użytkownika z grupy.
- [ ] `hmi_Permissions_RemoveUsersFromGroup` — Usuwa użytkowników z grupy.
- [ ] `hmi_Permissions_GetUserInterface` — Udostępnia interfejs `User`.
- [ ] `hmi_Permissions_GetUserInterface_2` — Udostępnia interfejs `User`.
- [ ] `hmi_Permissions_GetGroupInterface` — Udostępnia interfejs `Group`.
- [ ] `hmi_Permissions_GetGroupInterface_2` — Udostępnia interfejs `Group`.
- [ ] `hmi_SymbolPermission_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_SymbolPermission_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_SymbolPermission_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_SymbolPermission_set_Name` — Ustawia właściwość `Name`.
- [ ] `hmi_SymbolPermission_get_AccessRight` — Czyta właściwość `AccessRight`.
- [ ] `hmi_SymbolPermission_set_AccessRight` — Ustawia właściwość `AccessRight`.
- [ ] `hmi_User_get_Project` — Czyta właściwość `Project`.
- [ ] `hmi_User_get_Permissions` — Czyta właściwość `Permissions`.
- [ ] `hmi_User_get_Domain` — Czyta właściwość `Domain`.
- [ ] `hmi_User_get_Name` — Czyta właściwość `Name`.
- [ ] `hmi_User_set_Name` — Ustawia właściwość `Name`.
- [ ] `hmi_User_set_Password` — Ustawia właściwość `Password`.
- [ ] `hmi_User_get_AutoLogin` — Czyta właściwość `AutoLogin`.
- [ ] `hmi_User_set_AutoLogin` — Ustawia właściwość `AutoLogin`.
- [ ] `hmi_User_get_AutoLogout` — Czyta właściwość `AutoLogout`.
- [ ] `hmi_User_set_AutoLogout` — Ustawia właściwość `AutoLogout`.
- [ ] `hmi_User_get_Enabled` — Czyta właściwość `Enabled`.
- [ ] `hmi_User_set_Enabled` — Ustawia właściwość `Enabled`.
- [ ] `hmi_User_get_Language` — Czyta właściwość `Language`.
- [ ] `hmi_User_set_Language` — Ustawia właściwość `Language`.
- [ ] `hmi_User_ApplySettings` — Stosuje ustawienia obiektu.

### Receptury i typy receptur (27)

- [ ] `hmi_Recipes_get_Project` — Czyta właściwość `Project`.
- [x] `hmi_Recipes_GetRecipeNames` — Pobiera nazwy receptur.
- [x] `hmi_Recipes_GetRecipeTypeNames` — Pobiera nazwy typów receptur.
- [x] `hmi_Recipes_GetRecipeTypeNamesDisabled` — Pobiera nazwy wyłączonych typów receptur.
- [ ] `hmi_Recipes_AddRecipeFolder` — Dodaje folder receptur.
- [ ] `hmi_Recipes_AddRecipeTypeFolder` — Dodaje folder typów receptur.
- [ ] `hmi_Recipes_AddRecipe` — Dodaje  recepturę.
- [ ] `hmi_Recipes_AddRecipeType` — Dodaje typ receptury.
- [ ] `hmi_Recipes_DeleteRecipe` — Usuwa  recepturę.
- [ ] `hmi_Recipes_DeleteRecipeFolder` — Usuwa folder receptur.
- [ ] `hmi_Recipes_DeleteRecipeType` — Usuwa typ receptury.
- [ ] `hmi_Recipes_DeleteRecipeTypeFolder` — Usuwa folder typów receptur.
- [ ] `hmi_Recipes_RenameRecipe` — Zmienia nazwę elementu  recepturę.
- [ ] `hmi_Recipes_RenameRecipeFolder` — Zmienia nazwę elementu folder receptur.
- [ ] `hmi_Recipes_RenameRecipeType` — Zmienia nazwę elementu typ receptury.
- [ ] `hmi_Recipes_RenameRecipeTypeFolder` — Zmienia nazwę elementu folder typów receptur.
- [ ] `hmi_Recipes_ActivateRecipe` — Aktywuje  recepturę.
- [ ] `hmi_Recipes_GetRecipes` — Pobiera receptury.
- [ ] `hmi_Recipes_UpdateRecipes` — Aktualizuje receptury.
- [ ] `hmi_Recipes_GetRecipeData` — Pobiera dane receptury.
- [ ] `hmi_Recipes_GetRecipeTypeData` — Pobiera dane typu receptury.
- [ ] `hmi_Recipes_SetRecipeData` — Ustawia dane receptury.
- [ ] `hmi_Recipes_SetRecipeTypeData` — Ustawia dane typu receptury.
- [ ] `hmi_Recipes_ImportRecipes` — Importuje receptury.
- [ ] `hmi_Recipes_ExportRecipes` — Eksportuje receptury.
- [ ] `hmi_Recipes_MoveRecipeLocation` — Przenosi recepturę do wskazanej lokalizacji.
- [ ] `hmi_Recipes_MoveRecipeTypeLocation` — Przenosi typ receptury do wskazanej lokalizacji.

### Publikacja, profile i postęp (45)

- [ ] `hmi_Profile_get_ProjectContext` — Czyta właściwość `ProjectContext`.
- [ ] `hmi_Profile_set_ProjectContext` — Ustawia właściwość `ProjectContext`.
- [ ] `hmi_Profile_get_ProfileName` — Czyta właściwość `ProfileName`.
- [ ] `hmi_Profile_set_ProfileName` — Ustawia właściwość `ProfileName`.
- [ ] `hmi_Profile_get_DeleteAllFilesBeforePublish` — Czyta właściwość `DeleteAllFilesBeforePublish`.
- [ ] `hmi_Profile_set_DeleteAllFilesBeforePublish` — Ustawia właściwość `DeleteAllFilesBeforePublish`.
- [ ] `hmi_Profile_get_DeleteExtensionDateBeforePublish` — Czyta właściwość `DeleteExtensionDateBeforePublish`.
- [ ] `hmi_Profile_set_DeleteExtensionDateBeforePublish` — Ustawia właściwość `DeleteExtensionDateBeforePublish`.
- [ ] `hmi_Profile_get_AbortOnErrors` — Czyta właściwość `AbortOnErrors`.
- [ ] `hmi_Profile_set_AbortOnErrors` — Ustawia właściwość `AbortOnErrors`.
- [ ] `hmi_Profile_get_CreatePublishLog` — Czyta właściwość `CreatePublishLog`.
- [ ] `hmi_Profile_set_CreatePublishLog` — Ustawia właściwość `CreatePublishLog`.
- [x] `hmi_Profile_get_TargetUrl` — Czyta właściwość `TargetUrl`.
- [x] `hmi_Profile_set_TargetUrl` — Ustawia właściwość `TargetUrl`.
- [ ] `hmi_Profile_get_SocketTimeout` — Czyta właściwość `SocketTimeout`.
- [ ] `hmi_Profile_set_SocketTimeout` — Ustawia właściwość `SocketTimeout`.
- [x] `hmi_Profile_get_ServerUsername` — Czyta właściwość `ServerUsername`.
- [x] `hmi_Profile_set_ServerUsername` — Ustawia właściwość `ServerUsername`.
- [ ] `hmi_Profile_set_ServerPassword` — Ustawia właściwość `ServerPassword`.
- [ ] `hmi_Profile_get_ClientCertificateCN` — Czyta właściwość `ClientCertificateCN`.
- [ ] `hmi_Profile_set_ClientCertificateCN` — Ustawia właściwość `ClientCertificateCN`.
- [ ] `hmi_Profile_get_UseClientCertificate` — Czyta właściwość `UseClientCertificate`.
- [ ] `hmi_Profile_set_UseClientCertificate` — Ustawia właściwość `UseClientCertificate`.
- [ ] `hmi_Profile_get_UseTls` — Czyta właściwość `UseTls`.
- [x] `hmi_Profile_set_UseTls` — Ustawia właściwość `UseTls`.
- [ ] `hmi_Profile_get_PublishConfiguration` — Czyta właściwość `PublishConfiguration`.
- [ ] `hmi_Profile_set_PublishConfiguration` — Ustawia właściwość `PublishConfiguration`.
- [ ] `hmi_Profile_get_LaunchBrowserAfterPublish` — Czyta właściwość `LaunchBrowserAfterPublish`.
- [ ] `hmi_Profile_set_LaunchBrowserAfterPublish` — Ustawia właściwość `LaunchBrowserAfterPublish`.
- [ ] `hmi_Profile_get_CreateVirtualDirectoriesOnTargetSystem` — Czyta właściwość `CreateVirtualDirectoriesOnTargetSystem`.
- [ ] `hmi_Profile_set_CreateVirtualDirectoriesOnTargetSystem` — Ustawia właściwość `CreateVirtualDirectoriesOnTargetSystem`.
- [ ] `hmi_PublishProgress_get_MessageType` — Czyta właściwość `MessageType`.
- [ ] `hmi_PublishProgress_set_MessageType` — Ustawia właściwość `MessageType`.
- [ ] `hmi_PublishProgress_get_Message` — Czyta właściwość `Message`.
- [ ] `hmi_PublishProgress_set_Message` — Ustawia właściwość `Message`.
- [ ] `hmi_PublishProgress_get_ImportanceLevel` — Czyta właściwość `ImportanceLevel`.
- [ ] `hmi_PublishProgress_set_ImportanceLevel` — Ustawia właściwość `ImportanceLevel`.
- [ ] `hmi_PublishResult_get_Result` — Czyta właściwość `Result`.
- [ ] `hmi_PublishResult_set_Result` — Ustawia właściwość `Result`.
- [ ] `hmi_PublishResult_get_IsCompleted` — Czyta właściwość `IsCompleted`.
- [ ] `hmi_PublishResult_set_IsCompleted` — Ustawia właściwość `IsCompleted`.
- [ ] `hmi_PublishResult_get_SubmissionId` — Czyta właściwość `SubmissionId`.
- [ ] `hmi_PublishResult_set_SubmissionId` — Ustawia właściwość `SubmissionId`.
- [ ] `hmi_publish_observer` — Tworzy obserwatora do argumentu progressCallback.
- [ ] `hmi_publish_progress` — Czyta ostatnie 128 komunikatów obserwatora.
