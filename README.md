<div align="center">

# StrataPM v2.0

**Przejrzysta kontrola projektów inwestycyjnych (CAPEX) — od pomysłu po zamknięcie.**  
**Clear CAPEX & Project Governance — from business case to final handover.**

*by **PM Engineering Tools***

<br/>

![Version](https://img.shields.io/badge/Version-2.0-1e3a8a?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0f766e?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25%20Offline-No%20Cloud-334155?style=for-the-badge)
![Languages](https://img.shields.io/badge/Interface-PL%20%7C%20EN-475569?style=for-the-badge)
![License](https://img.shields.io/badge/License-Freeware-15803d?style=for-the-badge)

<br/>

**[Pobierz StrataPM v2.0 (Windows)](https://github.com/PaisenPaisen/StrataPM-release-v2.0.0/releases/tag/2.0.0)** &nbsp;·&nbsp; **[Polski](#polski)** &nbsp;·&nbsp; **[English](#english)**

<br/>

<img src="docs/screenshots/StartScreen.png" alt="StrataPM — OnePager" width="900" />

| Portfolio Overview | CAPEX Budget Control (CBS) |
| :---: | :---: |
| <img src="docs/screenshots/executivedashboard.png" alt="StrataPM — Executive Dashboard" width="440" /> | <img src="docs/screenshots/budgetdashboard.png" alt="StrataPM — Budget CBS" width="440" /> |

</div>

---

## Polski

### Koniec z rozproszonymi arkuszami Excela i ręcznym sklejaniem raportów dla zarządu

Prowadzenie projektu inwestycyjnego oznacza zwykle dziesiątki plików: osobny budżet w Excelu, rejestr ryzyk na dysku sieciowym, wnioski o zmianę w mailach i comiesięczną walkę o spójny slajd na komitet sterujący. **StrataPM** zbiera cały cykl życia inwestycji w jednym, uporządkowanym programie na Twój komputer — opartym na otwartej metodyce **PM²** i zasadach *Management by Exception*, gotowym do pracy od razu po instalacji, bez zakładania kont, abonamentów i wysyłania wrażliwych danych firmy do chmury.

| | |
| :--- | :--- |
| **Przegląd zarządczy w 10 sekund**<br/>Jeden czytelny ekran (*Boardroom One-Pager*) od razu pokazuje kondycję projektu, kluczowe ryzyka, otwarte blokady i najbliższe kamienie milowe — z eksportem do gotowego wydruku PDF A3. | **Realna kontrola budżetu CAPEX**<br/>Planuj koszty w czytelnej strukturze budżetu (CBS), śledź wykonanie miesiąc po miesiącu i kontroluj tempo zużycia rezerwy, zanim przekroczenia zaskoczą zarząd. |
| **Porządek w decyzjach i zmianach**<br/>Każda zmiana zakresu, problem, akcja i formalna decyzja mają swoją historię, odpowiedzialnego właściciela i wyraźny ślad — wiesz dokładnie, *dlaczego* projekt wygląda dziś tak, a nie inaczej. | **Pełna prywatność i praca offline**<br/>Żadnych serwerów zewnętrznych i logowania. Twoje projekty, kwoty i raporty zostają wyłącznie na Twoim dysku w jednej bazie SQLite, z automatycznymi kopiami zapasowymi przy każdym uruchomieniu. |

**Dla kogo powstał StrataPM?**

- **Kierownicy projektów inwestycyjnych i inżynieryjnych (CAPEX)**, którzy potrzebują lekkiego, konkretnego narzędzia wspierającego codzienną kontrolę harmonogramu, kosztów i zmian.
- **Kierownicy działów technicznych, produkcji i PMO**, którzy chcą w kilka sekund porównać kondycję całego portfela projektów bez przeklikiwania się przez ciężkie systemy korporacyjne.
- **Zespoły pracujące w oparciu o otwartą metodykę PM² i bramki decyzyjne (Stage-Gate)**, ceniące gotową, spójną dokumentację od Uzasadnienia Biznesowego po Raport Końcowy.

> **Szybki start:** Pobierz `StrataPM_Setup_v2.0.exe` z sekcji **[Releases](https://github.com/PaisenPaisen/StrataPM-release-v2.0.0/releases/tag/2.0.0)**, zainstaluj bez uprawnień administratora i załóż pierwszy projekt w niecałą minutę.

### Główne funkcjonalności

- **Start Hub i Management by Exception**: ostatnie projekty, schemat czterech faz PM² i operacyjny przewodnik „Zarządzanie przez wyjątki”; ekran startowy można włączyć lub wyłączyć w Ustawieniach.
- **Zarządczy widok portfela i CAPEX roczny**: wyszukiwanie, filtrowanie i archiwizacja projektów oraz agregacja aktywnych projektów osobno dla każdej waluty, bez mieszania walut. Widok obejmuje rozkład RAG, liczbę eskalacji, roczny CAPEX oraz PDF Portfela A3 Landscape; większe zestawienia mogą zająć więcej niż jedną stronę. Nowy projekt otrzymuje szkic Project Charter v1.
- **Executive Dashboard — Boardroom One-Pager**: widok do 10-sekundowego przeglądu zarządczego z paskiem faz PM², dynamicznym paskiem eskalacji, deltą i trendem RAG względem poprzedniego zamrożonego przeglądu lub raportu, kontrolą budżetu i rezerwy, lejkiem zmian (CR), najważniejszymi ryzykami z EMV, otwartymi problemami (ISS) i Radarem Kamieni Milowych. Umożliwia przejście do modułów i eksport PDF A3 Landscape.
- **Bramki decyzyjne Stage-Gate (FEL)**: przed przejściem do następnej fazy sprawdzana jest gotowość artefaktów inicjowania i planowania, w tym planu budżetu, brak otwartych problemów krytycznych oraz obecność raportu końcowego przed zamykaniem (wystarcza szkic). Niespełnione warunki można świadomie pominąć (*override*) z wymaganym uzasadnieniem i opcjonalnie powiązać decyzję `DEC-`. Historia obejmuje fazy i odstępstwa; przejście oraz przegląd są zapisywane w jednej transakcji.
- **Ważność Business Case**: automatyczne porównanie *Target CAPEX* i *Target Go-Live* z prognozą EAC i harmonogramem pokazuje status Aktualny, Zagrożony lub Wymaga rewalidacji.
- **Budżet i kontrola kosztów (CBS)**: struktura CBS, planowanie miesięczne z walidacją sum, wydzielona rezerwa budżetowa (*Contingency*) i kontrola tempa jej spalania. Przeglądy wykonania zestawiają procent postępu rzeczowego i finansowego oraz Bazę Pierwotną z Aktualną; wspólna skala waluty, np. `PLN` / `kPLN`, obejmuje tabele CBS, statusową i historię przeglądów.
- **Rejestr RAID i kontrola zmian**:
  - **Ryzyka**: ocena punktowa i opcjonalna wycena EMV w zestawieniu z pozostałą rezerwą; materializacja ryzyka do problemu z poziomu rejestru, z potwierdzeniem.
  - **Problemy (`ISS-`), akcje i decyzje (`DEC-`)**: śledzenie blokad, terminów i formalnych rozstrzygnięć; zmiany decyzji zachowują historię wersji.
  - **Zmiany (`CR-`)**: wpływ kosztowy i terminowy, *Pending Exposure*, pasek statusów oraz powiązania z ryzykami i decyzjami widoczne w rejestrach.
- **Dokumenty PM² i raportowanie**: Project Charter, Business Case, Project Handbook i Work Plan obsługują cykl szkic → zamrożenie (SHA-256) → nowa wersja. Raporty okresowe i raport końcowy umożliwiają edycję szkicu, zamrożenie i eksport; raport okresowy pokazuje uporządkowane podsumowanie budżetu i boks ważności Business Case. Raporty okresowe tworzy się osobno dla kolejnych okresów; interfejs nie tworzy nowej wersji raportu końcowego. Wydruki QuestPDF są przygotowywane w formacie A3 Landscape z fontem Lato; część dokumentów korzysta również z fontów systemu Windows.
- **Governance i role**: zarządzanie rolami i kamieniami milowymi projektu oraz osobny wydruk Governance.

> **Uwaga o integralności:** Pieczęć SHA-256 wykrywa zmianę treści względem zapisanego skrótu, ale nie jest podpisem cyfrowym — osoba mająca dostęp do bazy może zmienić dane i ponownie obliczyć skrót. Zamrożenie dokumentu planowania nie oznacza jego zatwierdzenia.

### Instalacja i bezpieczeństwo

Wymagany jest **Windows 10 lub 11 (64-bit)** oraz **Microsoft Edge WebView2 Runtime** (standardowo obecny w aktualnym systemie Windows). Instalator publikuje aplikację jako samodzielną (*self-contained*), więc nie wymaga oddzielnej instalacji .NET 8 Desktop Runtime. Przy uruchamianiu kompilacji niesamodzielnej potrzebny jest również .NET 8 Desktop Runtime.

1. Pobierz `StrataPM_Setup_v2.0.exe` z sekcji **[Releases](https://github.com/PaisenPaisen/StrataPM-release-v2.0.0/releases/tag/2.0.0)**.
2. Przed uruchomieniem porównaj sumę SHA-256 pobranego pliku z sumą publikowaną przy wydaniu. W PowerShell obliczysz ją poleceniem:

   ```powershell
   Get-FileHash .\StrataPM_Setup_v2.0.exe -Algorithm SHA256
   ```

3. Uruchom instalator, zaakceptuj licencję i postępuj zgodnie z instrukcjami. Instalacja domyślnie nie wymaga uprawnień administratora. Wybierz lokalny folder danych poza synchronizacją w chmurze; domyślnie jest to `%LocalAppData%\PM2Vault`.

#### Skanowanie bezpieczeństwa (VirusTotal) i Windows SmartScreen

Plik instalatora `StrataPM_Setup_v2.0.exe` został przeskanowany w usłudze **VirusTotal** przed publikacją wydania:

- **Raport VirusTotal (`StrataPM_Setup_v2.0.exe`):** [Zobacz raport skanowania](https://www.virustotal.com/gui/file/718a3ba6e6a2ed0d021d1e1e924eaef4bf9db61d29245945c5dc1ab60910794b?nocache=1)
- **SHA-256:** `718a3ba6e6a2ed0d021d1e1e924eaef4bf9db61d29245945c5dc1ab60910794b`

Aplikacja nie posiada obecnie komercyjnego certyfikatu Code Signing, dlatego Windows SmartScreen może wyświetlić ostrzeżenie (*„Nieznany wydawca”*), a pojedyncze silniki heurystyczne w VirusTotal mogą sporadycznie zgłaszać fałszywe alarmy (*false positives*) typowe dla niepodpisanych instalatorów Inno Setup / .NET. Po zweryfikowaniu źródła, raportu VirusTotal i zgodności sumy SHA-256 wybierz **Więcej informacji → Uruchom mimo to** (*More info → Run anyway*).

### Dane lokalne i kopie zapasowe

Istniejąca baza SQLite jest automatycznie rozszerzana w sposób wstecznie kompatybilny i idempotentny, bez usuwania danych. Przy uruchomieniu aplikacja kopiuje istniejącą bazę do podfolderu `Backups` wybranego katalogu danych (maksymalnie siedem kopii); baza nie jest usuwana przy odinstalowaniu. Regularnie wykonuj własne kopie zapasowe. Można je przechowywać w OneDrive, ale bieżącą bazę należy trzymać poza synchronizowanym folderem i nie otwierać jednocześnie na różnych komputerach. OneDrive nie zapewnia współedycji aplikacji.

Ustawienia pokazują bazę, kopie, wersję i licencje oraz umożliwiają wybór języka i katalogu danych. Nowy katalog jest zapisywany w `settings.json` i obowiązuje po restarcie; istniejące dane nie są automatycznie przenoszone. Treści użytkownika, wartości w bazie i pieczęcie integralności nie są automatycznie tłumaczone. Błędy odczytu i zapisu ustawień są kierowane do `System.Diagnostics.Trace`.

### Licencja i zastrzeżenia

StrataPM jest udostępniany jako **Freeware (EULA)**: bezpłatnie do użytku prywatnego, edukacyjnego i komercyjnego, bez prawa do odsprzedaży lub modyfikacji plików binarnych. Szczegółowe warunki, w tym zasady bezpłatnej redystrybucji, zawiera [LICENSE.txt](LICENSE.txt). Informacje o licencjach składników zewnętrznych znajdują się w [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

#### Nota dotycząca metodyki PM²

Atrybucja: *PM² Project Management Methodology Guide*, Komisja Europejska (European Commission), © Unia Europejska (European Union). Materiały metodyki PM² są udostępniane na licencji [Creative Commons Uznanie autorstwa 4.0 Międzynarodowa (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). StrataPM jest niezależnym produktem **PM Engineering Tools**; nie jest powiązany z Unią Europejską, Komisją Europejską ani CoEPM², ani przez nie zatwierdzony lub sponsorowany.

Oprogramowanie jest dostarczane bez gwarancji, zgodnie z warunkami EULA.

© 2026 Michał Dębek

### Kontakt

Błędy i pytania można zgłaszać pod adresem [pm2vault@outlook.com](mailto:pm2vault@outlook.com).

<details>
<summary><strong>Informacje techniczne, style UI i budowanie ze źródeł (dla deweloperów)</strong></summary>

#### Stack i budowanie

Stack: .NET 8, WPF, Blazor Hybrid (`BlazorWebView`), Tailwind CSS, Entity Framework Core, SQLite, QuestPDF i Inno Setup 6. Do budowania i uruchamiania testów wymagane są Windows oraz .NET SDK 8. W katalogu głównym repozytorium wykonaj:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
dotnet build scr/PM2Vault.sln -c Release
dotnet test scr/PM2Vault.sln --configuration Release --no-build --no-restore
```

#### Struktura repozytorium

- `scr\PM2Vault.Domain` — model domenowy i lokalizacja.
- `scr\PM2Vault.Application` — logika aplikacji i interfejsy.
- `scr\PM2Vault.Infrastructure` — SQLite, usługi i generatory PDF.
- `scr\PM2Vault.Presentation` — powłoka WPF, komponenty Blazor i zasoby UI.
- `scr\PM2Vault.Tests` — testy; `tools` — narzędzia budowania CSS.
- `docs` — dokumentacja techniczna; `PM2Vault_Installer.iss` i `build-installer.ps1` — konfiguracja i budowanie instalatora.

#### Lokalne style interfejsu v2.0

Style w `scr\PM2Vault.Presentation\Styles\app.css` kompiluje Tailwind Standalone CLI dla Windows x64, bez Node.js:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
```

Przy pierwszym uruchomieniu skrypt pobiera najnowsze oficjalne wydanie CLI z GitHub do ignorowanego `tools\tailwindcss.exe`. Kolejne uruchomienia działają bez sieci; usunięcie tego pliku pozwala pobrać nowsze wydanie. Skanowane są pliki `.razor` i `.html` projektu Presentation z pominięciem `bin` i `obj`. Po zmianie klas lub stylów uruchom skrypt ponownie i dołącz wynikowy, zminifikowany `scr\PM2Vault.Presentation\wwwroot\css\app.css` do zmian w repozytorium. Zwykły `dotnet build` korzysta z zapisanego CSS i nie pobiera narzędzi.

Font Inter Variable jest dostarczany lokalnie w `scr\PM2Vault.Presentation\wwwroot\fonts\InterVariable.woff2` na licencji SIL OFL 1.1 (`scr\PM2Vault.Presentation\wwwroot\fonts\OFL.txt`); interfejs nie wymaga CDN ani Google Fonts.

#### Budowanie instalatora

Wymagany jest dodatkowo Inno Setup 6 z kompilatorem `ISCC.exe`:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-installer.ps1
```

Skrypt publikuje samodzielną aplikację Windows x64 i tworzy instalator `installer_output\StrataPM_Setup_v2.0.exe`. Opcjonalny parametr `-Version` ustawia wersję aplikacji, nazwę instalatora i jego metadane; przy bezpośrednim użyciu ISCC należy przekazać zarówno `MyAppVersion`, jak i czteroczłonowy `MyAppVersionInfo`.

</details>

---

## English

### Leave scattered spreadsheets and manual boardroom slides behind

Delivering a capital investment project usually means juggling a budget workbook, a separate risk log, change requests buried in emails, and hours spent assembling a consistent status report for the steering committee. **StrataPM** brings the entire project lifecycle into one focused Windows desktop application — built around the open **PM²** methodology and *Management by Exception* principles, ready to use in seconds with no accounts, no subscriptions, and no sensitive company figures leaving your computer.

| | |
| :--- | :--- |
| **10-Second Executive Overview**<br/>A single *Boardroom One-Pager* surfaces project health, top risks, active blockers, and upcoming milestones at a glance — ready to export as a print-ready A3 PDF. | **Practical CAPEX Budget Control**<br/>Build a structured Cost Breakdown Structure (CBS), track monthly execution and commitments, and monitor contingency burn rate before overruns catch leadership off guard. |
| **Traceable Decisions & Changes**<br/>Every change request, issue, action, and formal decision keeps a clear history and owner — so you always know *what* changed, *why*, and at what cost. | **100% Local & Private**<br/>No external cloud, no logins, no vendor lock-in. Your budgets, baselines, and reports stay strictly on your machine in a single SQLite database, backed up automatically on startup. |

**Who is StrataPM built for?**

- **CAPEX & Engineering Project Managers** looking for a fast, structured daily workspace to stay on top of budget, milestones, risks, and scope changes.
- **Engineering Managers, Operations Leaders & PMO Leads** who need an instant portfolio-wide view without deploying heavy enterprise software.
- **Teams following the open PM² methodology and Stage-Gate governance**, looking for consistent, versioned project documentation from Business Case to Project-End Report.

> **Quick start:** Download `StrataPM_Setup_v2.0.exe` from **[Releases](https://github.com/PaisenPaisen/StrataPM-release-v2.0.0/releases/tag/2.0.0)**, install without administrator privileges, and set up your first project in under a minute.

### Key Features

- **Start Hub & Management by Exception**: quick access to recent projects, a four-phase PM² lifecycle overview, and an operational *Management by Exception* guide; the start screen can be toggled on or off in Settings.
- **Executive Portfolio View & Annual CAPEX**: project search, filtering, and archiving with active portfolio aggregation calculated separately per currency (never mixing currencies). Includes RAG distribution, escalation counts, annual CAPEX summary, and A3 Landscape Portfolio PDF export (larger portfolios automatically span multiple pages). Every new project is initialized with a draft Project Charter v1.
- **Executive Dashboard — Boardroom One-Pager**: designed for a 10-second executive review, featuring the PM² phase bar, dynamic escalation strip, RAG delta and trend relative to the previous frozen review or report, budget and contingency tracking, Change Request (CR) funnel, top risks with EMV, open issues (ISS), and a Milestone Radar. Supports direct drill-down into modules and A3 Landscape PDF export.
- **Stage-Gate Decision Gates (FEL)**: validates readiness of initiating and planning artifacts (including the budget plan), confirms no open critical issues remain, and checks for a Project-End Report prior to closing (a draft is sufficient). Unmet criteria can be consciously bypassed (*override*) with mandatory justification and an optional linked `DEC-` decision. Phase transitions and overrides are tracked in history and persisted together with the gate review in a single transaction.
- **Business Case Validity**: automatically compares *Target CAPEX* and *Target Go-Live* against the current EAC forecast and schedule, displaying *Valid*, *At Risk*, or *Revalidation Required* status.
- **Budget & Cost Control (CBS)**: hierarchical Cost Breakdown Structure (CBS), monthly cash-flow planning with sum validation, a dedicated Contingency Reserve with burn-rate monitoring, and execution reviews comparing physical vs. financial progress as well as Original vs. Current Baseline. A shared currency display scale (e.g., `PLN` / `kPLN`) synchronizes across CBS tables, status summaries, and review history.
- **RAID Logs & Change Control**:
  - **Risks**: scoring matrix and optional EMV valuation compared against remaining contingency; direct risk-to-issue materialization from the log with confirmation.
  - **Issues (`ISS-`), Actions & Decisions (`DEC-`)**: tracking of blockers, due dates, and formal resolutions; updates to decisions preserve version history.
  - **Change Requests (`CR-`)**: cost and schedule impact, *Pending Exposure*, status distribution bar, and cross-links to risks and decisions visible directly in the logs.
- **PM² Artifacts & Reporting**: Project Charter, Business Case, Project Handbook, and Project Work Plan follow a structured draft → freeze (SHA-256) → new version lifecycle. Periodic Progress Reports and Project-End Reports support draft editing, freezing, and PDF export; Periodic Reports include a structured budget summary and a Business Case validity box. Periodic reports are created separately per reporting period; the UI does not create multiple versions of the Project-End Report. QuestPDF exports use A3 Landscape layouts with the Lato typeface (select documents also utilize standard Windows system fonts).
- **Governance & Roles**: management of project roles and milestones with a dedicated Governance PDF report.

> **Integrity note:** A SHA-256 seal detects content changes relative to the stored hash, but it is not a digital signature — anyone with direct access to the database file could alter data and recompute the hash. Freezing a planning artifact does not constitute formal approval.

### Installation & Security

Requires **Windows 10 or 11 (x64)** and **Microsoft Edge WebView2 Runtime** (preinstalled on modern Windows). The installer packages the application as *self-contained*, so a separate .NET 8 Desktop Runtime installation is not required. Running a framework-dependent build additionally requires .NET 8 Desktop Runtime.

1. Download `StrataPM_Setup_v2.0.exe` from **[Releases](https://github.com/PaisenPaisen/StrataPM-release-v2.0.0/releases/tag/2.0.0)**.
2. Before running the installer, verify its SHA-256 checksum against the hash published with the release. In PowerShell:

   ```powershell
   Get-FileHash .\StrataPM_Setup_v2.0.exe -Algorithm SHA256
   ```

3. Launch the installer, accept the license agreement, and follow the wizard. Installation does not require administrator privileges by default. Choose a local data folder outside cloud synchronization; the default path is `%LocalAppData%\PM2Vault`.

#### Security Scanning (VirusTotal) & Windows SmartScreen

The `StrataPM_Setup_v2.0.exe` installer has been scanned with **VirusTotal** prior to release:

- **VirusTotal Report (`StrataPM_Setup_v2.0.exe`):** [View scan report](https://www.virustotal.com/gui/file/718a3ba6e6a2ed0d021d1e1e924eaef4bf9db61d29245945c5dc1ab60910794b?nocache=1)
- **SHA-256:** `718a3ba6e6a2ed0d021d1e1e924eaef4bf9db61d29245945c5dc1ab60910794b`

Because the application is currently distributed without a commercial Code Signing certificate, Windows SmartScreen may show an *"Unknown publisher"* warning, and occasional heuristic engines on VirusTotal may flag false positives common to unsigned Inno Setup / .NET binaries. After verifying the download source, the VirusTotal report, and the SHA-256 checksum, select **More info → Run anyway**.

### Local Data & Backups

Existing SQLite databases are upgraded automatically in a backward-compatible, idempotent manner without deleting user data. On startup, the application copies the existing database into the `Backups` subfolder of the selected data directory (retaining up to seven copies); uninstalling the app does not delete your database. Maintain regular independent backups. Backups may be archived in OneDrive, but the active database must remain outside cloud-synced folders and must not be opened simultaneously on multiple machines, as OneDrive does not support concurrent database access.

Settings displays database paths, backups, version details, and licenses, and allows changing the UI language and data directory. A new data directory is stored in `settings.json` and takes effect after restart; existing files are not moved automatically. User-entered text, database values, and integrity seals are not automatically translated. Settings read/write errors are logged to `System.Diagnostics.Trace`.

### License & Disclaimers

StrataPM is distributed as **Freeware (EULA)**: free of charge for personal, educational, and commercial use, with no right to resell or modify the binaries. Full terms, including conditions for free redistribution, are detailed in [LICENSE.txt](LICENSE.txt). Third-party open-source component licenses are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

#### PM² Methodology Notice

Attribution: *PM² Project Management Methodology Guide*, European Commission, © European Union. PM² methodology materials are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). StrataPM is an independent product of **PM Engineering Tools** and is not affiliated with, endorsed by, or sponsored by the European Union, the European Commission, or the Centre of Excellence in PM² (CoEPM²).

The software is provided "as is", without warranty of any kind, as set forth in the EULA.

© 2026 Michał Dębek

### Contact

Bug reports and questions can be sent to [pm2vault@outlook.com](mailto:pm2vault@outlook.com).

<details>
<summary><strong>Technical Details, Local UI Styles & Building from Source (for developers)</strong></summary>

#### Stack & Building

Tech stack: .NET 8, WPF, Blazor Hybrid (`BlazorWebView`), Tailwind CSS, Entity Framework Core, SQLite, QuestPDF, and Inno Setup 6. Building and running tests requires Windows and the .NET 8 SDK. From the repository root, execute:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
dotnet build scr/PM2Vault.sln -c Release
dotnet test scr/PM2Vault.sln --configuration Release --no-build --no-restore
```

#### Repository Layout

- `scr\PM2Vault.Domain` — domain model and localization resources.
- `scr\PM2Vault.Application` — application logic and interfaces.
- `scr\PM2Vault.Infrastructure` — SQLite persistence, services, and PDF generators.
- `scr\PM2Vault.Presentation` — WPF host, Blazor components, and UI assets.
- `scr\PM2Vault.Tests` — automated test suite; `tools` — CSS build tooling.
- `docs` — technical documentation; `PM2Vault_Installer.iss` and `build-installer.ps1` — installer configuration and build script.

#### Local UI Styles (v2.0)

Styles in `scr\PM2Vault.Presentation\Styles\app.css` are compiled using Tailwind Standalone CLI for Windows x64, with no Node.js required:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-css.ps1
```

On first run, the script downloads the latest official CLI release from GitHub into the git-ignored `tools\tailwindcss.exe`. Subsequent runs work offline; deleting this file forces a newer release download. The script scans `.razor` and `.html` files in the Presentation project (excluding `bin` and `obj`). After modifying classes or styles, rerun the script and commit the generated minified `scr\PM2Vault.Presentation\wwwroot\css\app.css`. Standard `dotnet build` uses the precompiled CSS and does not download external tools.

The Inter Variable font is bundled locally at `scr\PM2Vault.Presentation\wwwroot\fonts\InterVariable.woff2` under the SIL OFL 1.1 license (`scr\PM2Vault.Presentation\wwwroot\fonts\OFL.txt`); the UI requires no CDN or Google Fonts.

#### Building the Installer

Building the installer additionally requires Inno Setup 6 (`ISCC.exe`):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-installer.ps1
```

The script publishes a self-contained Windows x64 application and outputs `installer_output\StrataPM_Setup_v2.0.exe`. The optional `-Version` parameter sets the application version, installer filename, and metadata; when invoking `ISCC` directly, pass both `MyAppVersion` and the four-part `MyAppVersionInfo`.

</details>
