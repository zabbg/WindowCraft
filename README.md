## 🇧🇬 Българско описание

### WindowCraft 2.2.6 – съвместимост с Windows 10/11 и ръчни актуализации

Това е **неофициален форк** на [WindowCraft](https://github.com/nordandev/WindowCraft), който добавя подобрения за работа под Windows 10 и запазва съвместимостта с Windows 11. Промените са налични в [специализирания клон](https://github.com/zabbg/WindowCraft/tree/win10-compat-2.2.6-manual-updates) и в [тестовото издание](https://github.com/zabbg/WindowCraft/releases/tag/win10-2.2.6-manual-updates-test1), **а не в основния код на клона `main`**.

**Изтегляне:** Отворете [Releases](https://github.com/zabbg/WindowCraft/releases) и изтеглете ZIP архива от **Assets**, а не автоматично генерирания архив с изходния код. Приложението е **портативно за Windows x64** и не изисква инсталиране. ARM64 не се предоставя и не е тествана в този форк.

#### Основни подобрения

- **Windows 10:** Поправена е несъвместимостта с DISM AppX, включително грешката за липсваща функция `DismGetProvisionedAppxPackages`, чрез резервен вариант за по-старите DISM функции.
- **Размер на текста и интерфейса:** Мащабиране от **80% до 200% през 5%**, със запазване на настройката. `Ctrl+0` връща 100%, а `Ctrl++` и `Ctrl+-` променят мащаба. При Windows 10 понякога има временно разместване на елементи; превключването между модулите обновява изгледа. При проведените тестове под Windows 11 проблемът не се проявява.
- **Ръчни актуализации на Windows:** В **ISO Studio → Setup** е добавена незадължителна настройка **Disable automatic Windows updates**. Тя изключва автоматичните актуализации в подготвяния Windows образ, без да премахва услугите и компонентите на Windows Update. Ръчната проверка остава възможна, ако други избрани настройки не блокират обслужването на системата.
- **Групова политика:** За чисти изходни образи се подготвят и файлове за локална групова политика с цел настройката `Configure Automatic Updates → Disabled` да се вижда в `gpedit.msc`. Съществуващите непразни файлове за локални политики се запазват; при частично прилагане се показва предупреждение.

**Важно:** Не комбинирайте новата настройка с **Turn off Windows Update** или с групи, които изключват компонентите за обновяване и поправка на Windows. Тя не управлява **Windows Setup Dynamic Update**.

#### Проверки и тестове

- [GitHub Actions – компилация и автоматизирани тестове](https://github.com/zabbg/WindowCraft/actions/runs/52135765547) за Windows x64, DISM съвместимост, мащабиране и политики.
- Успешно създаден модифициран ISO образ на Windows 11 от компютър с Windows 10.
- **28.12.2026 г.:** Успешно инсталиран Windows 11 от модифицирания образ; потвърдени `Configure Automatic Updates → Disabled` и работеща ръчна проверка за актуализации.
- Успешна работа на портативното приложение под Windows 11, без наблюдаваното под Windows 10 временно разместване при промяна на мащаба.

Тези резултати се отнасят до конкретната тествана конфигурация. Други издания на Windows, използването на Windows 11 като хост за създаване на ISO и всички DPI настройки **не са изчерпателно проверени**. Изданието остава **предварителна тестова версия (pre-release)**.

#### Използване

1. Разархивирайте ZIP файла и стартирайте портативното приложение. При необходимост използвайте администраторски права.
2. За новата политика изберете **ISO Studio → Lite или Custom → Disable automatic Windows updates**.
3. Оставете **Turn off Windows Update** и други настройки, нарушаващи обслужването на системата, изключени.
4. Създайте ISO образа. След инсталиране проверете ръчните актуализации и политиката чрез `gpedit.msc` (Windows 11 Pro или по-високо издание).
5. Инсталирайте редовно актуализациите за сигурност **ръчно**.

**Проверка на изтегления файл:** В разархивираната папка изпълнете в PowerShell:

```powershell
Get-FileHash .\WindowCraft-2.2.6-x64-Win10-test-portable.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Сравнете SHA-256 стойностите. Приложението може да проверява за обновления от оригиналния проект; за модифицираните версии използвайте страницата [Releases на този форк](https://github.com/zabbg/WindowCraft/releases).

**Авторство:** [Оригинален проект – Nordan](https://github.com/nordandev/WindowCraft) · [Модифицирана версия – zabbg/WindowCraft](https://github.com/zabbg/WindowCraft). Този форк не е официално издание и не се поддържа от автора на оригиналния проект.

---

---

---

## About this fork – Windows 10/11 compatibility

This is the unofficial compatibility fork maintained at **zabbg/WindowCraft**. The original WindowCraft project and its credits remain below. The default `main` branch tracks the upstream source (with this fork-specific README introduction); use the compatibility branch or release linked here for the modifications.

- **[Download the compatibility build (pre-release)](https://github.com/zabbg/WindowCraft/releases)** – extract the attached ZIP, not the automatically generated source archive.
- [Compatibility source branch](https://github.com/zabbg/WindowCraft/tree/win10-compat-2.2.6-manual-updates) and [tested commit](https://github.com/zabbg/WindowCraft/tree/d3b96ed909700cdeb3a06c926434ef9d857847ad).
- [Fork-specific ISO Studio guide](https://github.com/zabbg/WindowCraft/blob/win10-compat-2.2.6-manual-updates/docs/guide/iso.md).
- [Original upstream project](https://github.com/nordandev/WindowCraft) and [official documentation](https://windowcraft.dev/docs/) (upstream releases and documentation do not contain the fork-specific changes).

### Compatibility release details

Based on WindowCraft 2.2.6 by [Nordan](https://github.com/nordandev/WindowCraft). This fork extends the original project for Windows 10 hosts while retaining intended Windows 11 compatibility. The downloadable build is portable x64 (no installer); ARM64 is not provided or tested by this fork.

#### Changes

- Windows 10 DISM AppX compatibility: prefer the modern DISM exports and fall back to legacy exports when required; this addresses the missing DismGetProvisionedAppxPackages error on Windows 10.
- Settings → General → Text and interface size: 80–200%, in 5% steps. The setting is saved between sessions; Ctrl+0 resets to 100%, Ctrl+- and Ctrl++ change zoom. Known issue observed on Windows 10: text and controls may temporarily be misaligned immediately after a zoom change; switching modules refreshes the layout. On the user's Windows 11 installation, resizing updates the interface immediately without this visual glitch.
- ISO Studio → Setup → Disable automatic Windows updates: optional, not enabled by either preset. Applies NoAutoUpdate=1 inside the target Windows image, keeps update services and packages intact, and keeps the policy after SetupComplete. Manual Windows Update remains available if no other selected group disables servicing.
- For clean source images the new option also stages local machine Group Policy (Registry.pol and gpt.ini), intended to show Configure Automatic Updates → Disabled in gpedit.msc. Existing nonempty local GPO files are preserved; the report warns if only the registry setting was written. Do not select Turn off Windows Update together with this option. Core and other servicing-breaking groups may still prevent updates/repair. The setting does not control Windows Setup Dynamic Update.
- The original ISO Studio Disable only behavior and the Windows 10 compatibility fix are retained.

#### Verification

- [GitHub Actions build and tests](https://github.com/zabbg/WindowCraft/actions/runs/52135765547): Windows x64 build, DISM export fallback, persisted zoom limits and steps, ISO catalog, local policy file and setup script tests passed.
- A modified Windows 11 ISO was created successfully on a Windows 10 host and opened without errors (reported by the fork user).
- **Real-world Windows 11 installation test (28 December 2026):** the fork user confirmed that the modified ISO installs successfully, `Configure Automatic Updates` is set to `Disabled` in `gpedit.msc` after installation, and manual Windows Update checks work.
- **Windows 11 portable app test:** the user confirmed that WindowCraft runs on Windows 11 and that changing the text/interface scale does not reproduce the transient layout issue observed on Windows 10.
- These results apply to the user's tested configuration. Other Windows editions, Windows 11 as the host for ISO creation, and all DPI configurations remain unverified. This is still a pre-release.
- The archive includes the portable EXE, SHA256SUMS.txt, build information and license notices.

#### Usage

Extract the ZIP and run the portable executable. Use administrator privileges when the selected operation requires them. For the new policy, start from Lite or Custom, select Disable automatic Windows updates, leave Turn off Windows Update and servicing-breaking groups unchecked, and build the ISO. After installing, verify Windows Update and the policy in gpedit.msc (Windows 11 Pro or higher). Install security updates regularly by hand.

Source: [tested commit](https://github.com/zabbg/WindowCraft/tree/d3b96ed909700cdeb3a06c926434ef9d857847ad). Previous releases remain available. Upstream is the original WindowCraft project; this release is not affiliated with or supported by its maintainer.

#### Verify the download

After extracting, run PowerShell in the extracted folder:

```powershell
Get-FileHash .\WindowCraft-2.2.6-x64-Win10-test-portable.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
````

Compare the two SHA-256 values. The portable app may still check upstream for updates; use this fork's Releases page for compatibility builds. See the included LICENSE and notice files. Report fork-specific issues at this repository rather than assuming upstream supports the modifications.

---

## Original WindowCraft project (upstream README)

<p align="center">
  <img src="crates/windowcraft-app/assets/logo-256.png" alt="WindowCraft logo" width="128">
</p>

<h1 align="center">WindowCraft</h1>

<p align="center">
  A native Windows 11 tool written in Rust for x64 and ARM64. Install apps, remove preinstalled packages, change Windows settings and build installation media. Time Machine records changes that you can undo.
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-b7410e?style=flat-square&logo=rust&logoColor=white">
  <img alt="Windows 11 x64 | ARM64" src="https://img.shields.io/badge/Windows%2011-x64%20%7C%20ARM64-2f7bf5?style=flat-square">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-3a3a3a?style=flat-square">
  <a href="https://github.com/nordandev/WindowCraft/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/nordandev/WindowCraft?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://windowcraft.dev"><b>windowcraft.dev</b></a> ·
  <a href="https://github.com/nordandev/WindowCraft/releases/latest">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#install">Install</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#build-and-test">Build and test</a> ·
  <a href="#support">Support</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <img src="docs/screenshots/tweaks.png" alt="X-Ray Inspector showing the registry values and service behind Limit Windows telemetry" width="100%">
  <br>
  <sub>In Tweaks &amp; Privacy, use the eye icon to check which settings already match.</sub>
</p>

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>Changes you can roll back</h3>
      Time Machine saves previous settings for tweaks, optional Windows components and update modes. You can roll back a session or restore one value.
    </td>
    <td width="25%" valign="top">
      <h3>The X-Ray Inspector</h3>
      Check which registry values and services a tweak uses. Compare the current value with the requested one. Undo needs a saved snapshot.
    </td>
    <td width="25%" valign="top">
      <h3>No telemetry</h3>
      WindowCraft collects no telemetry and runs no background service. By default, it checks GitHub for new releases at startup. Installed copies also check once a day. You can turn off automatic checks in Settings under New versions.
    </td>
    <td width="25%" valign="top">
      <h3>ISO Studio</h3>
      Open a local Windows 11 ISO or download one from Microsoft. Choose Lite, Core or Custom, review the 56 groups and add updates or drivers. Save a recipe, build a bootable ISO or write to a USB drive.
    </td>
  </tr>
</table>

## What it does

WindowCraft has nine pages in one window. The [user guide](docs/guide/README.md) covers each page and the command line. You can also read it on [windowcraft.dev](https://windowcraft.dev/docs/).

If you close WindowCraft with pending selections, it shows how many tweaks, apps, AppX packages and optional features are still queued. Press Esc to return to the app. Completed items leave the queue, so you can retry failed installations without picking the apps again.

DNS changes, app installs and removals from the AppX tab have no Time Machine session. Write down any custom DNS addresses before you change them.

<details>
  <summary>What happens if I close the window with pending selections?</summary>
  <p>Stay in WindowCraft keeps the selections. Discard and quit closes the window without running them.</p>
  <img src="docs/screenshots/pending.png" alt="The close dialog shows one pending tweak and three selected applications" width="100%">
</details>

| Page | What it covers |
| :--- | :--- |
| [Applications](docs/guide/applications.md) | 239 apps in 10 categories. WinGet has IDs for all 239 and Chocolatey for 220 |
| Tweaks &amp; Privacy | 73 controls, 33 removable AppX packages and three presets. Minimal queues up to 6 tweaks, Standard up to 14 and Advanced up to 22 |
| System Config &amp; Fixes | 32 entries for optional Windows components, repairs, Control Panel applets, a PowerShell profile and OpenSSH Server |
| Windows Updates | Default, Security / Recommended, Stay on this Windows version and Disable ALL Updates |
| ISO Studio | Offline image builder (Lite, Core, Custom), Microsoft download, updates, recipes, native ISO writer and USB export |
| Time Machine | Every session with its changes, rollback of a session or of one change, drift detection |
| System &amp; Gaming Inspector | MSI interrupt mode, display timers, autoruns, a cache cleaner and a DNS benchmark over UDP, TCP and DoH |
| Extensions | Optional extensions from the WindowCraftExtensions repository (a metadata stripper, a file converter and a YouTube downloader), none installed by default |
| Settings | Eight interface languages, the theme, an optional scheduled drift check, the first-start questions and page tips, WindowCraft update checks, support and website links |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/applications.png" alt="7-Zip, AutoHotkey and Bitwarden selected in the Utilities category with WinGet" width="100%">
      <br>
      <sub>Choose a package manager and check the package ID before installing an app.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/system.png" alt="The System Config and Fixes page with system tools and fixes" width="100%">
      <br>
      <sub>Install optional Windows components or run a repair.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/extensions.png" alt="The Extensions page with the Available extensions group and Metadata stripper" width="100%">
      <br>
      <sub>Install individual tools from the WindowCraftExtensions repository.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/settings.png" alt="The Settings page with language, theme, the automatic drift check and the About group" width="100%">
      <br>
      <sub>Choose a language and theme or schedule checks for reverted tweaks.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/iso.png" alt="ISO Studio with a Windows 11 source and the edition picker" width="100%">
      <br>
      <sub>Choose a Windows edition before you build an ISO or prepare a USB drive.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/first-start.png" alt="The plan suggested after four questions on first launch" width="100%">
      <br>
      <sub>Four questions suggest a preset on first launch. You decide when to run it.</sub>
    </td>
  </tr>
</table>

## Install

WindowCraft runs on Windows 11 (build 22000 or later). Download the [latest release](https://github.com/nordandev/WindowCraft/releases/latest) or read [what changed in 2.2.4](docs/RELEASE-NOTES-2.2.4.md).

| File | Use it when |
| :--- | :--- |
| `WindowCraft-<version>-<arch>-setup.exe` | You want a normal installation with a Start menu entry. |
| `WindowCraft-<version>-<arch>.msi` | You deploy with Intune, GPO or `msiexec /qn`. |
| `WindowCraft-<version>-<arch>-portable.exe` | You want to run it without installing. |

Checksums are in `SHA256SUMS.txt`. The builds are unsigned, so SmartScreen may warn on the first run. Every preset starts with a restore point. If Windows cannot create one, the preset stops.

An administrator can preset the interface language for every user with `WCLANGUAGE` (`en`, `pl`, `de`, `fr`, `es`, `it`, `pt-BR` or `uk`). A user's own choice in the app wins.

```powershell
msiexec /i WindowCraft-2.2.4-x64.msi WCLANGUAGE=pl /qn
```

## Update or uninstall

Run a newer Setup or MSI to update WindowCraft and keep your history. To remove an installed copy, open Installed apps in Windows Settings. Uninstalling removes WindowCraft data for every user. Changes you made to Windows stay in place. Before you uninstall, use Time Machine to restore any saved settings you want back. Restore custom DNS addresses separately in Windows Settings.

If removal fails because a file is in use, close the program that holds it and try again. If the cleanup program cannot run, an administrator can use `WCSKIPCLEANUP=1` with `msiexec /x` as a last resort. This skips process shutdown and data removal. Close WindowCraft first and use a working portable copy to clean up afterwards.

For a portable copy, run `.\WindowCraft-2.2.4-x64-portable.exe --purge-data` from an elevated PowerShell window in the download folder, then delete the executable. Use the ARM64 filename if you downloaded that build. Without elevation the command removes only your own data.

## Privacy

WindowCraft collects no telemetry. By default it asks GitHub for the latest release at startup. An installed copy also checks once a day through Task Scheduler. GitHub receives the app version and your IP address. Under New versions in Settings, choose Off to stop automatic checks, Notify for a notice or Install to let an installed copy download, verify and run Setup.

Other network requests follow actions you start. Package managers, Microsoft downloads, extensions, external tools and DNS tests contact their respective providers.

## Build and test

You need the Rust toolchain from `rust-toolchain.toml`, the MSVC build tools and the Windows SDK.

```bash
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --release --locked --workspace
cargo build --release --locked
```

`./packaging/build.ps1` writes installers to `dist/`. Add `-Architecture arm64` for ARM64. Use a disposable VM for [tests that change live settings](docs/VM-TEST-PLAN.md). See [CONTRIBUTING.md](CONTRIBUTING.md) for pull requests.

## Support

See [Accessibility](ACCESSIBILITY.md) for keyboard shortcuts and known limitations.

Write to <support@windowcraft.dev> or open an issue on [GitHub Issues](https://github.com/nordandev/WindowCraft/issues). Security reports go through [SECURITY.md](SECURITY.md).

## License

WindowCraft is under the MIT License, see [LICENSE](LICENSE). [NOTICE.md](NOTICE.md) lists the third-party material in the repository and the installers, and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) the licenses of the Rust crates.
