<p align="center">
  <img src="docs/logo.svg" alt="Taskbar location per monitor logo" width="160">
</p>

# Taskbar location per monitor

**Windhawk mod for Windows 11: put the taskbar on a different edge of each monitor.**
**Mod do Windhawka dla Windows 11: pasek zadań z innej strony na każdym monitorze.**

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white)
![Windhawk](https://img.shields.io/badge/Windhawk-mod-1f6feb)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)

[🇵🇱 Polski](#-polski) · [🇬🇧 English](#-english)

<!-- Add a screenshot of your setup here, e.g. docs/screenshot.png -->

---

## 🇵🇱 Polski

Windows 11 pozwala ustawić pasek zadań tylko w jednym miejscu, wspólnym dla wszystkich ekranów. Ten mod to zmienia: każdy monitor może mieć pasek u góry, na dole, z lewej albo z prawej, niezależnie od pozostałych.

### Funkcje

- **Osobne położenie dla każdego monitora** (góra, dół, lewo, prawo)
- **Wszystko się wyklikuje:** monitor i położenie wybierasz z rozwijanych list
- **Identyfikacja monitorów:** na kilka sekund pokazuje na każdym ekranie jego nazwę i położenie paska
- **Lekki:** w nowym Windows 11 korzysta z wbudowanego położenia paska i nie zmienia działania samego paska
- **Polski i angielski:** opisy w obu językach, napisy identyfikacji w wybranym języku

### Wymagania

- Windows 11 (x64)
- [Windhawk](https://windhawk.net/)
- Lewa i prawa strona działają tylko w wersjach Windows 11, które mają wbudowaną opcję **Taskbar position**. W starszych wersjach taki pasek zostaje na dole.

### Instalacja

1. Zainstaluj [Windhawk](https://windhawk.net/).
2. W Windhawku kliknij **Create a new mod**.
3. Usuń przykładowy kod, wklej zawartość pliku [`taskbar-location-per-monitor.wh.cpp`](taskbar-location-per-monitor.wh.cpp) i kliknij **Compile Mod**.
4. Jeśli używasz moda „Taskbar on top for Windows 11” albo jego przeróbki, wyłącz go, żeby się nie gryzły.

### Konfiguracja

1. W Windowsie włącz **Show my taskbar on all displays** (Settings → Personalization → Taskbar → Taskbar behaviors).
2. W zakładce **Settings** moda wybierz **Default location**, czyli położenie paska na monitorach spoza listy.
3. W **Monitors** kliknij **Add new item** dla każdego monitora, który ma mieć pasek gdzie indziej, i wybierz monitor oraz położenie.
4. Nie wiesz, który monitor to który? Zaznacz **Identify monitors** i zapisz ustawienia.

Przykład dla 4 monitorów:

| Monitor | Położenie |
|---|---|
| Główny monitor | Dół |
| Monitor 2 | Góra |
| Monitor 3 | Lewo |
| Monitor 4 | Prawo |

Monitory są numerowane od lewej do prawej, tak jak stoją w ustawieniach ekranu Windowsa. Numery nie zmieniają się po uśpieniu ani przepięciu kabla, tylko gdy przestawisz monitory. Po każdej zmianie monitorów (wybudzenie, podłączenie, przestawienie) mod sam ustawia paski na nowo.

### Znane ograniczenia

- Po zmianie ustawień paski na pozostałych monitorach tworzą się od nowa, co trwa chwilę.
- Część animacji Windowsa (np. podgląd okien) może wysuwać się w złą stronę, bo Windows ma dla nich jeden wspólny kierunek. Najprościej wyłączyć **Animation effects** (Settings → Accessibility → Visual effects).

---

## 🇬🇧 English

Windows 11 lets you choose only one taskbar position, shared by every display. This mod changes that: each monitor can have its taskbar at the top, bottom, left or right, independently of the others.

### Features

- **A separate location for each monitor** (top, bottom, left, right)
- **Fully clickable setup:** pick the monitor and the location from dropdown lists
- **Identify monitors:** briefly shows each screen's name and taskbar location on it
- **Lightweight:** on recent Windows 11 builds it uses the built-in taskbar position and leaves the taskbar's own behavior alone
- **Polish and English:** bilingual descriptions, identify labels in the language you choose

### Requirements

- Windows 11 (x64)
- [Windhawk](https://windhawk.net/)
- Left and right only work on Windows 11 builds that have the built-in **Taskbar position** setting. On older builds such a taskbar stays on the bottom.

### Installation

1. Install [Windhawk](https://windhawk.net/).
2. In Windhawk, click **Create a new mod**.
3. Replace the sample code with the contents of [`taskbar-location-per-monitor.wh.cpp`](taskbar-location-per-monitor.wh.cpp) and click **Compile Mod**.
4. If you use "Taskbar on top for Windows 11" or a fork of it, disable it so the two don't conflict.

### Configuration

1. In Windows, turn on **Show my taskbar on all displays** (Settings → Personalization → Taskbar → Taskbar behaviors).
2. On the mod's **Settings** tab, choose the **Default location**, used by every monitor that isn't listed.
3. Under **Monitors**, click **Add new item** for each monitor that should be different, then pick the monitor and the location.
4. Not sure which monitor is which? Tick **Identify monitors** and save.

Example for 4 monitors:

| Monitor | Location |
|---|---|
| Primary monitor | Bottom |
| Monitor 2 | Top |
| Monitor 3 | Left |
| Monitor 4 | Right |

Monitors are numbered from left to right, as arranged in Windows' Display settings. The numbers stay the same after sleep or reconnecting a cable, and only change when you rearrange the monitors. Whenever the monitors change (waking up, connecting, rearranging), the mod puts the taskbars back on its own.

### Known limitations

- When the settings change, the taskbars on the other monitors are recreated, which takes a moment.
- Some Windows animations, such as thumbnail previews, may slide in from the wrong side, because Windows uses one direction for all of them. The simplest fix is to turn off **Animation effects** (Settings → Accessibility → Visual effects).

---

## Credits

Made by **Grayekk**. Based on [Taskbar on top for Windows 11](https://windhawk.net/mods/taskbar-on-top) by [m417z](https://github.com/m417z), the author of Windhawk.

## License

[GNU General Public License v3.0](LICENSE), the same license as the original mod.
