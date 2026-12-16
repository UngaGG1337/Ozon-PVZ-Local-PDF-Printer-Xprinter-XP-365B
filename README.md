# Ozon-PVZ-Local-PDF-Printer-Xprinter-XP-365B

# Ozon PVZ Local PDF Printer & Xprinter XP-365B (Linux)

![Platform](https://img.shields.io/badge/platform-Linux%20Mint%20%7C%20Ubuntu-blue)
![Architecture](https://img.shields.io/badge/arch-amd64-lightgrey)
![CUPS](https://img.shields.io/badge/CUPS-2.4%2B-green)
![Electron](https://img.shields.io/badge/Electron-44.9.0-47848F?logo=electron&logoColor=white)
![Printer](https://img.shields.io/badge/printer-Xprinter%20XP--365B-orange)
![Protocol](https://img.shields.io/badge/protocol-TSPL-red)
![Port](https://img.shields.io/badge/local%20port-17819-blueviolet)

> [!CAUTION]
> **Неофициальная сборка.** Репозиторий не связан с Ozon и Xprinter. Приложение `local-pdf-printer` является проприетарным ПО Ozon, пересобранным для Linux (amd64) для личного использования. Использование в коммерческих или публичных целях может нарушать лицензию оригинального ПО — проверяйте условия самостоятельно.

> [!WARNING]
> **Работа с принтером.** Драйвер `xprinter-tspl-cups` рассчитан на принтер **Xprinter XP-365B в режиме TSPL** (этикетки), а не на чековый режим ESC/POS. Перед массовой печатью обязательно проверьте:
> - размер вашей этикетки (по умолчанию 58×40 мм);
> - что в свойствах принтера выбран драйвер `Xprinter/XP-365B-TSPL.ppd`;
> - тестовую печать одной этикетки и читаемость штрихкода сканером.
>
> Если принтер печатает пустые этикетки, «мусор» или обрезает края — не запускайте очередь заданий пачкой, сначала выполните диагностику из раздела [Диагностика](#-диагностика-и-полезные-команды).

Инструкция по установке и настройке локального приложения печати PDF для ПВЗ (`local-pdf-printer`) и термопринтера этикеток **Xprinter XP-365B** на Linux (проверено на базе **Linux Mint 22 / Ubuntu 24.04**).

> [!NOTE]
> Приложение `local-pdf-printer` — пересборка проприетарного ПО «Устройства ПВЗ» (Ozon) v0.1.0 под Linux. В оригинальном коде уже заложена ветка CUPS, поэтому пересборка не требует правки JS-логики. Используйте в рамках лицензии. 
> Если вам требуется пересборка файла с Windows На Linux обратитесь на почту: kiryushechkakrasiviy@yandex.ru

---

## 📑 Оглавление

- [Компоненты](#-компоненты)
- [Быстрый старт](#-быстрый-старт)
- [Шаг 1. Установка приложения](#-шаг-1-установка-приложения-устройства-пвз)
- [Шаг 2. Установка драйвера XP-365B](#-шаг-2-установка-драйвера-для-xprinter-xp-365b-tspl)
- [Шаг 3. Проверка печати](#-шаг-3-проверка-печати)
- [Диагностика и полезные команды](#-диагностика-и-полезные-команды)
- [Настройки драйвера и проблемы](#-настройки-драйвера-и-возможные-проблемы)
- [Удаление старого драйвера POS](#-удаление-старого-драйвера-pos-опционально)
- [Примечания](#-примечания)

---

## 📦 Компоненты

| Файл | Описание |
| --- | --- |
| `local-pdf-printer_0.1.0_amd64.deb` | Приложение «Устройства ПВЗ» (Electron 44.9.0, Fastify на `17819`) |
| `xprinter-tspl-cups_1.0.0_amd64.deb` | CUPS-драйвер (`rastertotspl` + PPD) для XP-365B (язык TSPL) |

> [!IMPORTANT]
> Стандартный драйвер **POS (ESC/POS)** для XP-365B не подходит: принтер работает в режиме этикеток **TSPL**. Используйте драйвер `xprinter-tspl-cups`.

---

## ⚡ Быстрый старт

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

---

## 🖥️ Шаг 1. Установка приложения «Устройства ПВЗ»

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

---

## 🖨️ Шаг 2. Установка драйвера для Xprinter XP-365B (TSPL)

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

---

## 🧪 Шаг 3. Проверка печати

```bash
echo "ТЕСТ TEST 12345" | lp -d XP-365B
```

- На этикетке должен появиться чёткий текст, чёрным по белому, в нормальной ориентации.
- Кириллические `ТЕСТ` могут выглядеть как латинские `TECT` — это нормально.
- После проверки откройте **«Устройства ПВЗ»**, выберите `XP-365B` и распечатайте реальную этикетку Ozon.
- Проверьте: штрихкод читается сканером, края не обрезаны, размер совпадает с рулоном (обычно **58×40 мм**).

> [!WARNING]
> Не используйте многократно кнопку «Печать пробной страницы» в GUI при проблемах: задания просто копятся в очереди.

---

## 🛠️ Диагностика и полезные команды

### Очистка очереди печати
```bash
cancel -a XP-365B
sudo systemctl restart cups
sudo cupsenable XP-365B
sudo cupsaccept XP-365B
```

### Проверка состояния
```bash
lpstat -p -d
lpstat -v
lpstat -o
```

### Логи CUPS
```bash
sudo tail -40 /var/log/cups/error_log
```

> [!NOTE]
> Строки `Bad driver information file ... Utax` и `Printer drivers are deprecated` в логе — безобидные системные предупреждения, к XP-365B они не относятся.

### Проверка фильтра драйвера
```bash
ls -l /usr/lib/cups/filter/rastertotspl
ldd /usr/lib/cups/filter/rastertotspl | grep "not found"
```

Если `grep "not found"` ничего не вывел — библиотеки на месте.

### Ручные тесты протоколов (для диагностики)
**ESC/POS (чек-режим):**
```bash
printf '\x1b@TEST ESC/POS\n\n\n\n' | lp -d XP-365B -o raw
```
**TSPL (этикетки):**
```bash
printf 'SIZE 58 mm,40 mm\r\nGAP 2 mm,0 mm\r\nCLS\r\nTEXT 30,30,"3",0,1,1,"TEST TSPL"\r\nPRINT 1\r\n' | lp -d XP-365B -o raw
```
На XP-365B должен сработать именно **TSPL**.

### Самотест принтера
Выключите принтер, зажмите кнопку **Feed**, включите и отпустите при начале печати. На странице будет указан текущий режим команд (TSPL / ESC/POS), ширина и версия.

---

## ⚙️ Настройки драйвера и возможные проблемы

Открыть: **Параметры → Принтеры → XP-365B → Свойства → Параметры принтера**.

| Проблема | Решение |
| --- | --- |
| Белый текст на чёрном фоне | `Image Polarity: Inverted` |
| Текст перевёрнут на 180° | `Page Orientation: Rotated 180 degrees` |
| Края обрезаются | Проверьте ширину рулона (58 или 80 мм), выберите формат в драйвере |
| Пустая этикетка / мусор | Проверьте режим TSPL (самотест принтера) и что выбран драйвер TSPL, а не POS |
| Задания застревают | `sudo cancel -a`, `sudo systemctl restart cups`, `sudo cupsenable XP-365B` |

**Размеры этикеток по умолчанию:** `58×40 мм`. Дополнительно: `58×30`, `58×60`, `40×30`, `60×40`, `70×50` и произвольный размер.

---

## 🧹 Удаление старого драйвера POS (опционально)

```bash
sudo apt remove pos-cups-driver
```

Старый драйвер не мешает работе, так что удаление — по желанию.

---

## 📌 Примечания

- Приложение `local-pdf-printer` — проприетарное ПО Ozon, пересобранное для Linux x64. В коде уже есть поддержка CUPS/Linux, заменены только нативные модули (`koffi`, `@napi-rs/canvas`).
- Убедитесь, что служба CUPS активна:
  ```bash
  sudo systemctl status cups
  ```
- Если после установки драйвера производитель **POS** или **Xprinter** не появился в списке, перезапустите CUPS:
  ```bash
  sudo systemctl restart cups
  ```
