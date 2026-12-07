# StrataPM v2.0

> Zarządzanie projektami CAPEX zgodne z metodyką PM².
>
> Wydawca: **PM Engineering Tools**.

StrataPM to lokalna aplikacja desktopowa Windows do zarządzania projektami
inwestycyjnymi CAPEX, oparta na metodyce PM² i zasadach *Management by Exception*.
Działa offline, bez własnej usługi chmurowej, i przechowuje dane w jednej bazie
SQLite, domyślnie w `%LocalAppData%\PM2Vault`. Interfejs PL / EN wykorzystuje
.NET 8 WPF, Blazor Hybrid (`BlazorWebView`) i Tailwind CSS.

## Główne funkcjonalności

- **Start Hub i Management by Exception**: ostatnie projekty, schemat czterech
  faz PM² i operacyjny przewodnik „Zarządzanie przez wyjątki”; ekran startowy
  można włączyć lub wyłączyć w Ustawieniach.
- **Zarządczy widok portfela i CAPEX roczny**: wyszukiwanie, filtrowanie
  i archiwizacja projektów oraz agregacja aktywnych projektów osobno dla każdej
  waluty, bez mieszania walut. Widok obejmuje rozkład RAG, liczbę eskalacji,
  roczny CAPEX oraz PDF Portfela A3 Landscape; większe zestawienia mogą zająć
  więcej niż jedną stronę. Nowy projekt otrzymuje szkic Project Charter v1.
- **Executive Dashboard — Boardroom One-Pager**: widok do 10-sekundowego
  przeglądu zarządczego z paskiem faz PM², dynamicznym paskiem eskalacji,
  deltą i trendem RAG względem poprzedniego zamrożonego przeglądu lub raportu,
  kontrolą budżetu i rezerwy, lejkiem zmian (CR), najważniejszymi ryzykami
  z EMV, otwartymi problemami (ISS) i Radarem Kamieni Milowych. Umożliwia
  przejście do modułów i eksport PDF A3 Landscape.
- **Bramki decyzyjne Stage-Gate (FEL)**: przed przejściem do następnej fazy
  sprawdzana jest gotowość artefaktów inicjowania i planowania, w tym planu
  budżetu, brak otwartych problemów krytycznych oraz obecność raportu końcowego
  przed zamykaniem (wystarcza szkic). Niespełnione warunki można świadomie
  pominąć (*override*) z wymaganym uzasadnieniem i opcjonalnie powiązać decyzję
  `DEC-`. Historia obejmuje fazy i odstępstwa; przejście oraz przegląd są
  zapisywane w jednej transakcji.
- **Ważność Business Case**: automatyczne porównanie *Target CAPEX* i *Target
  Go-Live* z prognozą EAC i harmonogramem pokazuje status Aktualny, Zagrożony
  lub Wymaga rewalidacji.
- **Budżet i kontrola kosztów (CBS)**: struktura CBS, planowanie miesięczne
  z walidacją sum, wydzielona rezerwa budżetowa (*Contingency*) i kontrola tempa
  jej spalania. Przeglądy wykonania zestawiają procent postępu rzeczowego
  i finansowego oraz Bazę Pierwotną z Aktualną; wspólna skala waluty, np. `PLN`
  / `kPLN`, obejmuje tabele CBS, statusową i historię przeglądów.
- **Rejestr RAID i kontrola zmian**:
  - **Ryzyka**: ocena punktowa i opcjonalna wycena EMV w zestawieniu z pozostałą
    rezerwą; materializacja ryzyka do problemu z poziomu rejestru, z potwierdzeniem.
  - **Problemy (`ISS-`), akcje i decyzje (`DEC-`)**: śledzenie blokad, terminów
    i formalnych rozstrzygnięć; zmiany decyzji zachowują historię wersji.
  - **Zmiany (`CR-`)**: wpływ kosztowy i terminowy, *Pending Exposure*, pasek
    statusów oraz powiązania z ryzykami i decyzjami widoczne w rejestrach.
- **Dokumenty PM² i raportowanie**: Project Charter, Business Case, Project
  Handbook i Work Plan obsługują cykl szkic → zamrożenie (SHA-256) → nowa
  wersja. Raporty okresowe i raport końcowy umożliwiają edycję szkicu,
  zamrożenie i eksport; raport okresowy pokazuje uporządkowane podsumowanie
  budżetu i boks ważności Business Case. Raporty okresowe tworzy się osobno
  dla kolejnych okresów; interfejs nie tworzy nowej wersji raportu końcowego.
  Wydruki QuestPDF są przygotowywane w formacie A3 Landscape z fontem Lato;
  część dokumentów korzysta również z fontów systemu Windows.
- **Governance i role**: zarządzanie rolami i kamieniami milowymi projektu oraz
  osobny wydruk Governance.

Pieczęć SHA-256 wykrywa zmianę treści względem zapisanego skrótu, ale nie jest
podpisem cyfrowym: osoba mająca dostęp do bazy może zmienić dane i ponownie
obliczyć skrót. Zamrożenie dokumentu planowania nie oznacza jego zatwierdzenia.

## Instalacja i bezpieczeństwo

Wymagany jest Windows 10 lub 11 x64 oraz Microsoft Edge WebView2 Runtime.
Instalator publikuje aplikację jako samodzielną (*self-contained*), więc nie
wymaga oddzielnej instalacji .NET 8 Desktop Runtime. Przy uruchamianiu kompilacji
niesamodzielnej potrzebny jest również .NET 8 Desktop Runtime.

1. Pobierz `StrataPM_Setup_v2.0.exe` z wydania.
2. Przed uruchomieniem porównaj sumę SHA-256 pliku z sumą publikowaną przy
   wydaniu. W PowerShell można obliczyć ją poleceniem:

   ```powershell
   Get-FileHash .\StrataPM_Setup_v2.0.exe -Algorithm SHA256
   ```

3. Uruchom instalator, zaakceptuj licencję i postępuj zgodnie z instrukcjami.
   Instalacja domyślnie nie wymaga uprawnień administratora. Wybierz lokalny
   folder danych poza synchronizacją w chmurze; domyślnie jest to
   `%LocalAppData%\PM2Vault`.

Aplikacja nie posiada obecnie komercyjnego certyfikatu Code Signing, dlatego
Windows SmartScreen może wyświetlić ostrzeżenie. Po sprawdzeniu źródła i sumy
kontrolnej wybierz **Więcej informacji → Uruchom mimo to** (*More info → Run
anyway*).

## Dane lokalne i kopie zapasowe

Istniejąca baza SQLite jest automatycznie rozszerzana w sposób wstecznie
kompatybilny i idempotentny, bez usuwania danych. Przy uruchomieniu aplikacja
kopiuje istniejącą bazę do podfolderu `Backups` wybranego katalogu danych
(maksymalnie siedem kopii); baza nie jest usuwana przy odinstalowaniu.
Regularnie wykonuj własne kopie zapasowe. Można je przechowywać w OneDrive,
ale bieżącą bazę należy trzymać poza synchronizowanym folderem i nie otwierać
jednocześnie na różnych komputerach. OneDrive nie zapewnia współedycji aplikacji.

Ustawienia pokazują bazę, kopie, wersję i licencje oraz umożliwiają wybór języka
i katalogu danych. Nowy katalog jest zapisywany w `settings.json` i obowiązuje
po restarcie; istniejące dane nie są automatycznie przenoszone. Treści użytkownika,
wartości w bazie i pieczęcie integralności nie są automatycznie tłumaczone.
Błędy odczytu i zapisu ustawień są kierowane do `System.Diagnostics.Trace`.

## Licencja i zastrzeżenia

StrataPM jest udostępniany jako **Freeware (EULA)**: bezpłatnie do użytku
prywatnego, edukacyjnego i komercyjnego, bez prawa do odsprzedaży lub
modyfikacji plików binarnych. Szczegółowe warunki, w tym zasady bezpłatnej
redystrybucji, zawiera [LICENSE.txt](LICENSE.txt). Informacje o licencjach
składników zewnętrznych znajdują się w
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

### Nota dotycząca metodyki PM²

Atrybucja: *PM² Project Management Methodology Guide*, Komisja Europejska
(European Commission), © Unia Europejska (European Union). Materiały metodyki
PM² są udostępniane na licencji [Creative Commons Uznanie autorstwa 4.0
Międzynarodowa (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
StrataPM jest niezależnym produktem PM Engineering Tools; nie jest powiązany
z Unią Europejską, Komisją Europejską ani CoEPM², ani przez nie zatwierdzony
lub sponsorowany.

Oprogramowanie jest dostarczane bez gwarancji, zgodnie z warunkami EULA.

© 2026 Michał Dębek

## Lokalne style interfejsu v2.0

Style w `scr\PM2Vault.Presentation\Styles\app.css` kompiluje Tailwind Standalone
CLI dla Windows x64, bez Node.js. Z katalogu głównego repozytorium uruchom:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
```

Przy pierwszym uruchomieniu skrypt pobiera najnowsze oficjalne wydanie CLI
z GitHub do ignorowanego `tools\tailwindcss.exe`. Kolejne uruchomienia działają
bez sieci; usunięcie tego pliku pozwala pobrać nowsze wydanie. Skanowane są pliki
`.razor` i `.html` projektu Presentation z pominięciem `bin` i `obj`.
Po zmianie klas lub stylów uruchom skrypt ponownie i dołącz wynikowy,
zminifikowany `scr\PM2Vault.Presentation\wwwroot\css\app.css` do zmian w repozytorium.
Zwykły `dotnet build` korzysta z zapisanego CSS i nie pobiera narzędzi.

Font Inter Variable jest dostarczany lokalnie w
`scr\PM2Vault.Presentation\wwwroot\fonts\InterVariable.woff2` na licencji
SIL OFL 1.1 (`scr\PM2Vault.Presentation\wwwroot\fonts\OFL.txt`); interfejs
nie wymaga CDN ani Google Fonts.

## Kontakt

Błędy i pytania można zgłaszać pod adresem
[pm2vault@outlook.com](mailto:pm2vault@outlook.com).

## Informacje techniczne i budowanie

Stack: .NET 8, WPF, Blazor Hybrid, Tailwind CSS, Entity Framework Core,
SQLite, QuestPDF i Inno Setup 6. Do budowania i uruchamiania testów wymagane
są Windows oraz .NET SDK 8. W katalogu głównym repozytorium wykonaj:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
dotnet build scr/PM2Vault.sln -c Release
dotnet test scr/PM2Vault.sln --configuration Release --no-build --no-restore
```

Struktura repozytorium:

- `scr\PM2Vault.Domain` — model domenowy i lokalizacja.
- `scr\PM2Vault.Application` — logika aplikacji i interfejsy.
- `scr\PM2Vault.Infrastructure` — SQLite, usługi i generatory PDF.
- `scr\PM2Vault.Presentation` — powłoka WPF, komponenty Blazor i zasoby UI.
- `scr\PM2Vault.Tests` — testy; `tools` — narzędzia budowania CSS.
- `docs` — dokumentacja techniczna; `PM2Vault_Installer.iss` i
  `build-installer.ps1` — konfiguracja i budowanie instalatora.

Do zbudowania instalatora wymagany jest dodatkowo Inno Setup 6 z kompilatorem
`ISCC.exe`. Uruchom:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-installer.ps1
```

Skrypt publikuje samodzielną aplikację Windows x64 i tworzy instalator
`installer_output\StrataPM_Setup_v2.0.exe`. Opcjonalny parametr `-Version`
ustawia wersję aplikacji, nazwę instalatora i jego metadane; przy bezpośrednim
użyciu ISCC należy przekazać zarówno `MyAppVersion`, jak i czteroczłonowy
`MyAppVersionInfo`.
