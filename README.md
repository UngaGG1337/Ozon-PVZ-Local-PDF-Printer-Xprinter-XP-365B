# Ozon PVZ Local PDF Printer & Xprinter XP-365B (Linux)

![Platform](https://img.shields.io/badge/platform-Linux%20Mint%20%7C%20Ubuntu-blue)
![Architecture](https://img.shields.io/badge/arch-amd64-lightgrey)
![CUPS](https://img.shields.io/badge/CUPS-2.4%2B-green)
![Electron](https://img.shields.io/badge/Electron-44.9.0-47848F?logo=electron&logoColor=white)
![Printer](https://img.shields.io/badge/printer-Xprinter%20XP--365B-orange)
![Protocol](https://img.shields.io/badge/protocol-TSPL-red)
![Port](https://img.shields.io/badge/local%20port-17819-blueviolet)
[![VirusTotal Check](https://img.shields.io/badge/VirusTotal-Check%20report-blueviolet?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/34a68163cf946a12145922f9c04ad665fbc6b99ee8472914619d868ae9ef3015)

**Язык / Language:** [Русский](#-русский) | [English](#-english)

---

## 🇷🇺 Русский

> [!CAUTION]
> **Неофициальная сборка.** Репозиторий не связан с Ozon и Xprinter. Приложение `local-pdf-printer` является проприетарным ПО Ozon, пересобранным для Linux (amd64) для личного использования. Использование в коммерческих или публичных целях может нарушать лицензию оригинального ПО — проверяйте условия самостоятельно.

> [!WARNING]
> **Работа с принтером.** Драйвер `xprinter-tspl-cups` рассчитан на принтер **Xprinter XP-365B в режиме TSPL** (этикетки), а не на чековый режим ESC/POS. Перед массовой печатью обязательно проверьте:
> - размер вашей этикетки (по умолчанию 58×40 мм);
> - что в свойствах принтера выбран драйвер `Xprinter/XP-365B-TSPL.ppd`;
> - тестовую печать одной этикетки и читаемость штрихкода сканером.
>
> Если принтер печатает пустые этикетки, «мусор» или обрезает края — не запускайте очередь заданий пачкой, сначала выполните диагностику из раздела [Диагностика](#-диагностика-и-полезные-команды).

> [!IMPORTANT]
> **Что это за драйвер.** `xprinter-tspl-cups` — это не официальный драйвер Xprinter и не «переключатель POS → TSPL». Это собственный CUPS-фильтр `rastertotspl` + PPD, который принимает растровый поток CUPS и сам формирует команды **TSPL** (`SIZE`, `GAP`, `CLS`, растровый блок, `PRINT`).
>
> **Поддерживается:**
> - печать PDF (включая этикетки Ozon);
> - текст, в том числе кириллица (рендерится в растр);
> - несколько копий задания;
> - готовые размеры этикеток (`58×40`, `58×30`, `58×60`, `40×30`, `60×40`, `70×50`) и произвольный размер;
> - настройки плотности, скорости, поворота, `Image Polarity: Inverted`, `Page Orientation: Rotated 180°`.
>
> **Не поддерживается (в отличие от официального драйвера):**
> - нативные TSPL-шрифты и команды `BARCODE` (штрихкод печатается как часть растра);
> - калибровка ленты и автоопределение датчиков;
> - обратная связь с принтером (статус, ошибки ленты, счётчики);
> - расширенные функции вроде RFID и веб-настроек принтера.
>
> Для задачи «печатать PDF-этикетки Ozon на XP-365B» этого достаточно. Если понадобится нативный штрихкод или калибровка — фильтр можно доработать.

Инструкция по установке и настройке локального приложения печати PDF для ПВЗ (`local-pdf-printer`) и термопринтера этикеток **Xprinter XP-365B** на Linux (проверено на базе **Linux Mint 22 / Ubuntu 24.04**).

> [!NOTE]
> Приложение `local-pdf-printer` — пересборка проприетарного ПО «Устройства ПВЗ» (Ozon) v0.1.0 под Linux. В оригинальном коде уже заложена ветка CUPS, поэтому пересборка не требует правки JS-логики. Используйте в рамках лицензии.
> Если вам требуется пересборка файла с Windows на Linux — обратитесь на почту: kiryushechkakrasiviy@yandex.ru

### 📑 Оглавление

- [Компоненты](#-компоненты)
- [Быстрый старт](#-быстрый-старт)
- [Шаг 1. Установка приложения](#-шаг-1-установка-приложения-устройства-пвз)
- [Шаг 2. Установка драйвера XP-365B](#-шаг-2-установка-драйвера-для-xprinter-xp-365b-tspl)
- [Шаг 3. Проверка печати](#-шаг-3-проверка-печати)
- [Диагностика и полезные команды](#-диагностика-и-полезные-команды)
- [Настройки драйвера и проблемы](#-настройки-драйвера-и-возможные-проблемы)
- [Удаление старого драйвера POS](#-удаление-старого-драйвера-pos-опционально)
- [Примечания](#-примечания)

### 📦 Компоненты

| Файл | Описание |
| --- | --- |
| `local-pdf-printer_0.1.0_amd64.deb` | Приложение «Устройства ПВЗ» (Electron 44.9.0, Fastify на `17819`) |
| `xprinter-tspl-cups_1.0.0_amd64.deb` | CUPS-драйвер (`rastertotspl` + PPD) для XP-365B (язык TSPL) |

> [!IMPORTANT]
> Стандартный драйвер **POS (ESC/POS)** для XP-365B не подходит: принтер работает в режиме этикеток **TSPL**. Используйте драйвер `xprinter-tspl-cups`.

### ⚡ Быстрый старт

```bash
cd ~/Загрузки

# 1. Приложение
sudo apt install ./local-pdf-printer_0.1.0_amd64.deb

# 2. Драйвер TSPL и привязка к очереди XP-365B
sudo apt install ./xprinter-tspl-cups_1.0.0_amd64.deb
sudo lpadmin -p XP-365B -m Xprinter/XP-365B-TSPL.ppd
sudo cancel -a && sudo cupsenable XP-365B
lpoptions -d XP-365B

# 3. Тест
echo "ТЕСТ TEST 12345" | lp -d XP-365B
```

### 🖥️ Шаг 1. Установка приложения «Устройства ПВЗ»

```bash
cd ~/Загрузки
sudo apt install ./local-pdf-printer_0.1.0_amd64.deb
```

**Что делает установщик:**
- ставит приложение в `/opt/local-pdf-printer`;
- добавляет автозапуск при входе в систему (`/etc/xdg/autostart`);
- настраивает права на `chrome-sandbox` (требуется на Mint 22 / Electron 44);
- хранит данные и логи в `~/.config/local-pdf-printer`.

**Запуск:**
- из меню: **Утилиты → Устройства ПВЗ**;
- из терминала: `local-pdf-printer`.

**Требования и нюансы:**
- порт `17819` должен быть свободен;
- иконка в трее Cinnamon: при необходимости `sudo apt install libayatana-appindicator3-1`;
- если Electron не стартует, попробуйте разово: `local-pdf-printer --no-sandbox`.

### 🖨️ Шаг 2. Установка драйвера для Xprinter XP-365B (TSPL)

1. Подключите принтер по USB и включите его.
2. Установите пакет:

```bash
cd ~/Загрузки
sudo apt install ./xprinter-tspl-cups_1.0.0_amd64.deb
```

3. Привяжите драйвер к очереди `XP-365B`:

```bash
sudo lpadmin -p XP-365B -m Xprinter/XP-365B-TSPL.ppd
sudo cancel -a
sudo cupsenable XP-365B
```

> [!TIP]
> Если очереди `XP-365B` ещё нет, добавьте принтер через **Параметры → Принтеры → Добавить**, выбрав производителя **Xprinter** и модель **XP-365B-TSPL**.

4. Сделайте принтер принтером по умолчанию (рекомендуется):

```bash
lpoptions -d XP-365B
```

### 🧪 Шаг 3. Проверка печати

```bash
echo "ТЕСТ TEST 12345" | lp -d XP-365B
```

- На этикетке должен появиться чёткий текст, чёрным по белому, в нормальной ориентации.
- Кириллические `ТЕСТ` могут выглядеть как латинские `TECT` — это нормально.
- После проверки откройте **«Устройства ПВЗ»**, выберите `XP-365B` и распечатайте реальную этикетку Ozon.
- Проверьте: штрихкод читается сканером, края не обрезаны, размер совпадает с рулоном (обычно **58×40 мм**).

> [!WARNING]
> Не используйте многократно кнопку «Печать пробной страницы» в GUI при проблемах: задания просто копятся в очереди.

### 🛠️ Диагностика и полезные команды

**Очистка очереди печати:**
```bash
cancel -a XP-365B
sudo systemctl restart cups
sudo cupsenable XP-365B
sudo cupsaccept XP-365B
```

**Проверка состояния:**
```bash
lpstat -p -d
lpstat -v
lpstat -o
```

**Логи CUPS:**
```bash
sudo tail -40 /var/log/cups/error_log
```

> [!NOTE]
> Строки `Bad driver information file ... Utax` и `Printer drivers are deprecated` в логе — безобидные системные предупреждения, к XP-365B они не относятся.

**Проверка фильтра драйвера:**
```bash
ls -l /usr/lib/cups/filter/rastertotspl
ldd /usr/lib/cups/filter/rastertotspl | grep "not found"
```
Если `grep "not found"` ничего не вывел — библиотеки на месте.

**Ручные тесты протоколов (для диагностики):**

ESC/POS (чек-режим):
```bash
printf '\x1b@TEST ESC/POS\n\n\n\n' | lp -d XP-365B -o raw
```
TSPL (этикетки):
```bash
printf 'SIZE 58 mm,40 mm\r\nGAP 2 mm,0 mm\r\nCLS\r\nTEXT 30,30,"3",0,1,1,"TEST TSPL"\r\nPRINT 1\r\n' | lp -d XP-365B -o raw
```
На XP-365B должен сработать именно **TSPL**.

**Самотест принтера:** выключите принтер, зажмите кнопку **Feed**, включите и отпустите при начале печати. На странице будет указан текущий режим команд (TSPL / ESC/POS), ширина и версия.

### ⚙️ Настройки драйвера и возможные проблемы

Открыть: **Параметры → Принтеры → XP-365B → Свойства → Параметры принтера**.

| Проблема | Решение |
| --- | --- |
| Белый текст на чёрном фоне | `Image Polarity: Inverted` |
| Текст перевёрнут на 180° | `Page Orientation: Rotated 180 degrees` |
| Края обрезаются | Проверьте ширину рулона (58 или 80 мм), выберите формат в драйвере |
| Пустая этикетка / мусор | Проверьте режим TSPL (самотест принтера) и что выбран драйвер TSPL, а не POS |
| Задания застревают | `sudo cancel -a`, `sudo systemctl restart cups`, `sudo cupsenable XP-365B` |

**Размеры этикеток по умолчанию:** `58×40 мм`. Дополнительно: `58×30`, `58×60`, `40×30`, `60×40`, `70×50` и произвольный размер.

### 🧹 Удаление старого драйвера POS (опционально)

```bash
sudo apt remove pos-cups-driver
```

### 📌 Примечания

- Приложение `local-pdf-printer` — проприетарное ПО Ozon, пересобранное для Linux x64. В коде уже есть поддержка CUPS/Linux, заменены только нативные модули (`koffi`, `@napi-rs/canvas`).
- Убедитесь, что служба CUPS активна:
  ```bash
  sudo systemctl status cups
  ```
- Если после установки драйвера производитель **POS** или **Xprinter** не появился в списке, перезапустите CUPS:
  ```bash
  sudo systemctl restart cups
  ```

---

## 🇬🇧 English

> [!CAUTION]
> **Unofficial build.** This repository is not affiliated with Ozon or Xprinter. `local-pdf-printer` is proprietary Ozon software rebuilt for Linux (amd64) for personal use. Commercial or public use may violate the original software license — verify the terms yourself.

> [!WARNING]
> **Printer notice.** The `xprinter-tspl-cups` driver is designed for the **Xprinter XP-365B in TSPL mode** (labels), not for ESC/POS receipt mode. Before batch printing, make sure to verify:
> - your label size (default 58×40 mm);
> - that the printer properties use the `Xprinter/XP-365B-TSPL.ppd` driver;
> - a single test label and barcode readability with a scanner.
>
> If the printer outputs blank labels, garbage, or crops the edges — do not queue a batch of jobs; run diagnostics from [Diagnostics](#-diagnostics--useful-commands) first.

> [!IMPORTANT]
> **About this driver.** `xprinter-tspl-cups` is not an official Xprinter driver and not just a "POS → TSPL switch". It is a custom CUPS filter `rastertotspl` + PPD that accepts the CUPS raster stream and generates **TSPL** commands itself (`SIZE`, `GAP`, `CLS`, raster block, `PRINT`).
>
> **Supported:**
> - PDF printing (including Ozon labels);
> - text, including Cyrillic (rendered into raster);
> - multiple copies;
> - standard label sizes (`58×40`, `58×30`, `58×60`, `40×30`, `60×40`, `70×50`) and custom size;
> - density, speed, rotation, `Image Polarity: Inverted`, `Page Orientation: Rotated 180°`.
>
> **Not supported (compared to an official vendor driver):**
> - native TSPL fonts and `BARCODE` commands (barcodes are printed as part of the raster image);
> - ribbon calibration and automatic sensor detection;
> - printer feedback (status, ribbon errors, counters);
> - advanced features like RFID and printer web settings.
>
> This is sufficient for printing Ozon PDF labels on the XP-365B. If native barcodes or calibration are required, the filter can be extended.

Installation and configuration guide for the local PDF printing app (`local-pdf-printer`) and the **Xprinter XP-365B** thermal label printer on Linux (tested on **Linux Mint 22 / Ubuntu 24.04**).

> [!NOTE]
> `local-pdf-printer` is a Linux rebuild of the proprietary Ozon "PVZ Devices" app v0.1.0. The original code already includes a CUPS branch, so no JS logic changes were needed. Use within the license terms.
> If you need a Windows-to-Linux rebuild of the file, contact: kiryushechkakrasiviy@yandex.ru

### 📑 Table of Contents

- [Components](#-components)
- [Quick Start](#-quick-start)
- [Step 1. Install the App](#-step-1-install-the-ozon-pvz-app)
- [Step 2. Install the XP-365B Driver](#-step-2-install-the-xprinter-xp-365b-driver-tspl)
- [Step 3. Test Print](#-step-3-test-print)
- [Diagnostics & Useful Commands](#-diagnostics--useful-commands)
- [Driver Settings & Troubleshooting](#-driver-settings--troubleshooting)
- [Removing the Old POS Driver](#-removing-the-old-pos-driver-optional)
- [Notes](#-notes)

### 📦 Components

| File | Description |
| --- | --- |
| `local-pdf-printer_0.1.0_amd64.deb` | "PVZ Devices" app (Electron 44.9.0, Fastify on `17819`) |
| `xprinter-tspl-cups_1.0.0_amd64.deb` | CUPS driver (`rastertotspl` + PPD) for XP-365B (TSPL language) |

> [!IMPORTANT]
> The standard **POS (ESC/POS)** driver does not work with the XP-365B: the printer operates in label **TSPL** mode. Use `xprinter-tspl-cups`.

### ⚡ Quick Start

```bash
cd ~/Downloads

# 1. App
sudo apt install ./local-pdf-printer_0.1.0_amd64.deb

# 2. TSPL driver and queue binding for XP-365B
sudo apt install ./xprinter-tspl-cups_1.0.0_amd64.deb
sudo lpadmin -p XP-365B -m Xprinter/XP-365B-TSPL.ppd
sudo cancel -a && sudo cupsenable XP-365B
lpoptions -d XP-365B

# 3. Test
echo "TEST 12345" | lp -d XP-365B
```

### 🖥️ Step 1. Install the Ozon PVZ App

```bash
cd ~/Downloads
sudo apt install ./local-pdf-printer_0.1.0_amd64.deb
```

**What the installer does:**
- installs the app to `/opt/local-pdf-printer`;
- adds autostart on login (`/etc/xdg/autostart`);
- sets permissions for `chrome-sandbox` (required on Mint 22 / Electron 44);
- stores data and logs in `~/.config/local-pdf-printer`.

**Launch:**
- from the menu: **Accessories → PVZ Devices** (or similar);
- from terminal: `local-pdf-printer`.

**Requirements & notes:**
- port `17819` must be free;
- Cinnamon tray icon: if needed, `sudo apt install libayatana-appindicator3-1`;
- if Electron fails to start, try once: `local-pdf-printer --no-sandbox`.

### 🖨️ Step 2. Install the Xprinter XP-365B Driver (TSPL)

1. Connect the printer via USB and power it on.
2. Install the package:

```bash
cd ~/Downloads
sudo apt install ./xprinter-tspl-cups_1.0.0_amd64.deb
```

3. Bind the driver to the `XP-365B` queue:

```bash
sudo lpadmin -p XP-365B -m Xprinter/XP-365B-TSPL.ppd
sudo cancel -a
sudo cupsenable XP-365B
```

> [!TIP]
> If the `XP-365B` queue does not exist yet, add the printer via **Settings → Printers → Add**, selecting vendor **Xprinter** and model **XP-365B-TSPL**.

4. Set the printer as default (recommended):

```bash
lpoptions -d XP-365B
```

### 🧪 Step 3. Test Print

```bash
echo "TEST 12345" | lp -d XP-365B
```

- The label should show clear black-on-white text in the correct orientation.
- Cyrillic `ТЕСТ` may look like Latin `TECT` — that is normal.
- Then open **PVZ Devices**, select `XP-365B`, and print a real Ozon label.
- Verify: barcode reads with a scanner, edges are not cropped, size matches the roll (usually **58×40 mm**).

> [!WARNING]
> Avoid repeatedly clicking "Print Test Page" in GUI when troubleshooting: jobs will just pile up in the queue.

### 🛠️ Diagnostics & Useful Commands

**Clear the print queue:**
```bash
cancel -a XP-365B
sudo systemctl restart cups
sudo cupsenable XP-365B
sudo cupsaccept XP-365B
```

**Check status:**
```bash
lpstat -p -d
lpstat -v
lpstat -o
```

**CUPS logs:**
```bash
sudo tail -40 /var/log/cups/error_log
```

> [!NOTE]
> Lines like `Bad driver information file ... Utax` and `Printer drivers are deprecated` are harmless system warnings unrelated to XP-365B.

**Check the driver filter:**
```bash
ls -l /usr/lib/cups/filter/rastertotspl
ldd /usr/lib/cups/filter/rastertotspl | grep "not found"
```
If `grep "not found"` outputs nothing, the libraries are present.

**Manual protocol tests (for diagnostics):**

ESC/POS (receipt mode):
```bash
printf '\x1b@TEST ESC/POS\n\n\n\n' | lp -d XP-365B -o raw
```
TSPL (labels):
```bash
printf 'SIZE 58 mm,40 mm\r\nGAP 2 mm,0 mm\r\nCLS\r\nTEXT 30,30,"3",0,1,1,"TEST TSPL"\r\nPRINT 1\r\n' | lp -d XP-365B -o raw
```
On XP-365B, **TSPL** is the one that should work.

**Printer self-test:** turn the printer off, hold the **Feed** button, power on and release when printing starts. The page will show the current command mode (TSPL / ESC/POS), width, and version.

### ⚙️ Driver Settings & Troubleshooting

Open: **Settings → Printers → XP-365B → Properties → Printer Options**.

| Problem | Solution |
| --- | --- |
| White text on black background | `Image Polarity: Inverted` |
| Text upside down (180°) | `Page Orientation: Rotated 180 degrees` |
| Edges are cropped | Check roll width (58 or 80 mm), choose the right format in the driver |
| Blank label / garbage | Verify TSPL mode (printer self-test) and that the TSPL driver is selected, not POS |
| Jobs get stuck | `sudo cancel -a`, `sudo systemctl restart cups`, `sudo cupsenable XP-365B` |

**Default label sizes:** `58×40 mm`. Additional: `58×30`, `58×60`, `40×30`, `60×40`, `70×50`, and custom size.

### 🧹 Removing the Old POS Driver (Optional)

```bash
sudo apt remove pos-cups-driver
```

### 📌 Notes

- `local-pdf-printer` is proprietary Ozon software rebuilt for Linux x64. CUPS/Linux support is already present in the code; only native modules (`koffi`, `@napi-rs/canvas`) were replaced.
- Make sure the CUPS service is active:
  ```bash
  sudo systemctl status cups
  ```
- If **POS** or **Xprinter** does not appear in the list after installing the driver, restart CUPS:
  ```bash
  sudo systemctl restart cups
  ```
