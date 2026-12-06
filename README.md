<div align="center">

<img src="docs/assets/thrm-poster-light-ru.jpg" alt="THRM" width="960">

# THRM

**Сторонний центр управления для охлаждающих подставок Flydigi серии BS (с полной поддержкой русского языка)**

*A lightweight, open-source desktop controller for Flydigi BS-series laptop coolers — Russian-localized fork of [TIANLI0/THRM](https://github.com/TIANLI0/THRM).*

[![Release](https://img.shields.io/github/v/release/AceAsket/THRM?include_prereleases&sort=semver&label=release)](https://github.com/AceAsket/THRM/releases)
[![Downloads](https://img.shields.io/github/downloads/AceAsket/THRM/total?label=downloads)](https://github.com/AceAsket/THRM/releases)
[![Build](https://github.com/AceAsket/THRM/actions/workflows/build-and-release.yml/badge.svg)](https://github.com/AceAsket/THRM/actions/workflows/build-and-release.yml)
[![License](https://img.shields.io/github/license/AceAsket/THRM)](LICENSE)
[![Stars](https://img.shields.io/github/stars/AceAsket/THRM?style=flat)](https://github.com/AceAsket/THRM/stargazers)

[Скачать](#скачивание-и-установка) ·
[Возможности](#основные-возможности) ·
[Совместимость](#совместимость-устройств) ·
[Быстрый старт](#быстрый-старт) ·
[Частые вопросы](#частые-вопросы) ·
[Разработка и сборка](#разработка-и-сборка) ·
[Оригинальный проект](https://github.com/TIANLI0/THRM)

</div>

> [!IMPORTANT]
> Обычным пользователям достаточно скачать готовый установщик или портативный архив на странице **[Releases](https://github.com/AceAsket/THRM/releases/latest)** — устанавливать Go, Bun, Wails, Node.js или .NET SDK не нужно.
>
> Это форк оригинального проекта **[TIANLI0/THRM](https://github.com/TIANLI0/THRM)** с добавленной полной локализацией на русский язык (`ru-RU`): интерфейс, системный трей, уведомления, горячие клавиши, автоопределение русской локали и установщик Windows.

> [!WARNING]
> THRM — сторонний проект сообщества с открытым исходным кодом, не связанный с Flydigi. Пользовательские обороты, неофициальные минимальные скорости и экспериментальные функции могут нести дополнительные риски — используйте их с учётом возможностей вашего устройства.

## Что такое THRM

THRM — лёгкий настольный центр управления для охлаждающих подставок Flydigi серии BS.

За связь с устройством, чтение датчиков и регулировку вентилятора отвечает отдельная фоновая служба ядра (`THRM Core`): даже после закрытия главного окна приложение продолжает управлять охлаждением из системного трея.

В отличие от базового переключения фиксированных ступеней, THRM предлагает визуальный редактор кривой вентилятора, адаптивное обучение, упреждающее управление по мощности, расписание профилей, калибровку шума по микрофону, управление RGB-подсветкой, историю температур и экспорт диагностики.

## Совместимость устройств

| Устройство     | Протокол | Поддержка | Как подключить                                         |
| -------------- | -------- | :-------: | ------------------------------------------------------ |
| Flydigi BS1    | BLE      |     ✅     | Подайте питание — THRM найдёт и подключит его сам      |
| Flydigi BS2    | HID      |     ✅     | Сначала выполните сопряжение в настройках Bluetooth ОС |
| Flydigi BS2 Pro| HID      |     ✅     | Сначала выполните сопряжение в настройках Bluetooth ОС |
| Flydigi BS3    | HID      |     ✅     | Сначала выполните сопряжение в настройках Bluetooth ОС |
| Flydigi BS3 Pro| HID      |     ✅     | Сначала выполните сопряжение в настройках Bluetooth ОС |

Модели BS2, BS2 Pro, BS3 и BS3 Pro после сопряжения в системном Bluetooth общаются с THRM как HID-устройства.

Максимальные обороты и набор эффектов подсветки зависят от конкретной ревизии, прошивки и мощности блока питания — THRM автоматически подстраивается под возможности, о которых сообщает устройство.

## Основные возможности

### Управление вентилятором

* Автоматическая регулировка оборотов по температуре CPU, GPU или максимальной из двух
* Визуальное редактирование кривой «температура — обороты»
* Фиксированные обороты и ручные ступени
* Настройка конкретных значений RPM для каждой ступени
* Несколько профилей кривых: создание, переименование и быстрое переключение
* Импорт и экспорт профилей по коду
* Автоматическое переключение профилей по дням недели и времени суток

### SmartControl — адаптивное охлаждение

* Автоматическая подстройка кривой по результатам длительной работы
* Три режима обучения: баланс, приоритет охлаждения и приоритет тишины
* Фильтрация одиночных скачков температуры для плавной работы без дёрганий
* Настройка целевой температуры, гистерезиса, скорости изменения оборотов и отклика
* Сброс обученных поправок в один клик с возвратом к базовой кривой

### Калибровка шума и тест эффективности

* Замер относительного уровня шума на разных оборотах через микрофон
* Автоматическое построение профиля «обороты — шум»
* Поиск порога резкого роста шума и резонансных пиков
* Использование замеров шума при адаптивном обучении
* Тест эффективности охлаждения (Cooling Benefit Test) с оценкой выигрыша в градусах и ваттах

### Мониторинг оборудования

* Температура CPU и GPU в реальном времени
* Энергопотребление CPU и GPU в реальном времени
* Текущие и целевые обороты подставки
* Вывод оборотов подставки в игровой оверлей RTSS (Windows)
* Графики истории температур, мощности и оборотов с масштабированием и статистикой
* Ручной выбор видеокарты и датчиков, усреднение по нескольким ядрам CPU
* Отключение мониторинга GPU на гибридных ноутбуках, чтобы не будить дискретную видеокарту в простое
* Чтение оборотов встроенных вентиляторов ноутбука на ряде моделей ASUS, Lenovo Legion и MECHREVO

> Чтение встроенных вентиляторов ноутбука зависит от интерфейсов производителя; на неподдерживаемых моделях эти поля скрываются автоматически и не влияют на управление подставкой.

### Устройство и подсветка

* Отображение состояния подключения, режима работы и доступного максимума RPM
* Умный старт/стоп
* Автозапуск при подаче питания
* Управление индикатором ступени
* Регулировка яркости и скорости анимации RGB
* Эффекты подсветки: по температуре, статичный цвет, статичный градиент, вращение, волна, дыхание
* Автоматическая остановка вентилятора и выключение подсветки при переходе в сон/гибернацию
* Автоматическое переподключение после обрыва связи

### Удобство работы на ПК

* Фоновая работа в системном трее
* Автозапуск вместе с системой
* Глобальные горячие клавиши для ручных ступеней, умного режима и смены кривых
* Запоминание положения, размера и состояния окна
* Светлая, тёмная, системная и пользовательские темы оформления
* Материалы окна Windows: Acrylic, Mica и Mica Alt
* Языки интерфейса: **Русский**, English, 简体中文, 日本語, 한국어
* Подробные журналы отладки и экспорт ZIP-пакета диагностики в один клик
* Интеграция с режимами производительности `Fn+Q` на ряде ноутбуков Lenovo Legion

## Скачивание и установка

Перейдите на страницу **[GitHub Releases](https://github.com/AceAsket/THRM/releases/latest)** этого форка.

### Windows

Поддерживается Windows 10 / Windows 11 (x64).

| Файл                        | Назначение                                           |
| --------------------------- | ---------------------------------------------------- |
| `THRM-amd64-installer.exe`  | Рекомендуемый вариант — установщик для большинства   |
| `THRM-windows-portable.zip` | Портативная версия — распакуйте и запускайте         |

Рекомендуется использовать установщик. После установки и запуска THRM фоновая служба ядра и мост датчиков запустятся автоматически.

Для портативной версии распакуйте архив целиком и запускайте `THRM.exe`, не перемещая и не удаляя остальные компоненты:

```text
THRM.exe
THRM Core.exe
PawnIO_setup.exe
bridge/
```

Для чтения температур в Windows используются LibreHardwareMonitor и драйвер ядра PawnIO. Установщик ставит PawnIO автоматически; в портативной версии, если температура CPU показывает `0°C`, запустите `PawnIO_setup.exe` из папки вручную.

> [!NOTE]
> Сборки в этом форке собираются через GitHub Actions из открытого исходного кода без коммерческой подписи Certum (Windows SmartScreen может показать предупреждение при первом запуске). Оригинальные сборки с подписью Certum публикуются в [TIANLI0/THRM](https://github.com/TIANLI0/THRM/releases).

### Linux

Поддерживаются десктопные дистрибутивы x86_64 (Debian, Ubuntu, Arch и производные).

В Linux вместо Windows-компонентов PawnIO и TempBridge используются системные датчики (`hwmon`), `gopsutil` и `nvidia-smi` / NVML.

Для чтения мощности CPU (RAPL на Intel), если ядро ограничивает доступ к `energy_uj`, можно выдать минимальные права утилите `thrm-rapl-helper`:

```bash
sudo setcap cap_dac_read_search+ep "$(command -v thrm-rapl-helper)"
```

#### Debian / Ubuntu (`.deb`)

```bash
sudo apt install ./thrm_<version>_amd64.deb
```

Пакет устанавливает приложение, фоновую службу, ярлык меню и udev-правила для HID-устройств Flydigi.

#### Arch Linux / CachyOS / Manjaro (`.pkg.tar.zst`)

```bash
sudo pacman -U ./thrm-bin-<version>-1-x86_64.pkg.tar.zst
```

#### Портативный архив (`.tar.gz`)

```bash
tar -xzf THRM-linux-amd64-portable.tar.gz
cd THRM-linux-amd64

chmod +x install.sh
./install.sh

thrm
```

Требуются GTK 4, WebKitGTK 6.0, `hidapi` и `udev`. Для BS1 также требуется работающий `BlueZ`.

> [!NOTE]
> В Linux недоступны специфичные для Windows функции: PawnIO, материал окна Mica, тихое автообновление и интеграция с фирменными клавишами некоторых ноутбуков.

### macOS (экспериментально)

Universal-сборка (Apple Silicon + Intel) для macOS 13 Ventura и выше. Приложение подписано локально (ad-hoc) без нотаризации Apple, поэтому перед первым запуском снимите карантин:

```bash
xattr -dr com.apple.quarantine /Applications/THRM.app
```

* При первом подключении BS1 потребуется разрешение Bluetooth; для глобальных горячих клавиш — доступ в *Системные настройки → Конфиденциальность и безопасность → Универсальный доступ*.
* В macOS пока не поддерживаются: обновление прошивки, реакция на сон/пробуждение, RTSS, PawnIO и автообновление.

## Быстрый старт

1. Подключите питание к охлаждающей подставке.
2. Подключите устройство:
   * **BS1**: убедитесь, что подставка включена — THRM найдёт и подключит её по BLE автоматически (официальную службу Flydigi Space Station лучше остановить или отключить).
   * **BS2 / BS2 Pro / BS3 / BS3 Pro**: сначала выполните сопряжение в системных настройках Bluetooth.
3. Запустите THRM. На русской Windows русский язык выберется автоматически (также язык всегда можно сменить в *Настройки → Системные настройки → Язык интерфейса*).
4. На вкладке **Статус** убедитесь, что отображаются модель устройства, температуры и обороты.
5. Включите **Умный режим** или настройте собственную кривую на вкладке **Кривая**.
6. При закрытии окна THRM по умолчанию сворачивается в системный трей и продолжает управлять охлаждением.

## Конфигурация и журналы

* **Windows**: конфигурация — `%USERPROFILE%\.thrm\config.json`, журналы — папка `logs` в каталоге установки.
* **Linux**: конфигурация — `$XDG_CONFIG_HOME/thrm/config.json` (по умолчанию `~/.config/thrm/config.json`), история температур — `~/.local/state/thrm/telemetry/history.bin`, журналы — `journalctl --identifier=thrm --identifier=thrm-core`.
* **macOS**: конфигурация и история — `~/Library/Application Support/THRM`, журналы — `~/Library/Logs/THRM`.

## Частые вопросы

### Устройство не подключается

1. Проверьте питание подставки.
2. Убедитесь, что способ подключения соответствует модели (BS1 — BLE напрямую из THRM; BS2/BS3 — сначала сопряжение в Bluetooth ОС).
3. Закройте официальную **Flydigi Space Station** (или включите в настройках THRM пункт «Совместимость с Flydigi Space Station») и другие утилиты управления подставкой.
4. Удалите старое сопряжение подставки в Bluetooth Windows, перезагрузите питание подставки и подключите заново.
5. Если BS1 не находится при сканировании — зажмите кнопку на корпусе подставки для сброса Bluetooth.

### Температура CPU или GPU показывает 0°C

В Windows выполните по порядку:

1. Нажмите «Перезапустить мониторинг температуры» в настройках.
2. Закройте сторонние утилиты мониторинга, если они конфликтуют за датчики.
3. Нажмите «Переустановить PawnIO» в настройках и перезагрузите компьютер.
4. Попробуйте запустить THRM от имени администратора.

На ноутбуках с гибридной графикой при желании можно отключить мониторинг GPU, чтобы не будить дискретную видеокарту в простое.

### Вывод оборотов подставки в оверлей RTSS (Windows)

Требуется установленный [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/).

1. Запустите RTSS и убедитесь, что для игры `Application detection level` не равен `None`.
2. В THRM откройте *Настройки → Системные настройки* и включите **Вывод в оверлей RTSS**.
3. Выберите частоту обновления (по умолчанию 1 с — оптимально).
4. При необходимости настройте позицию строки прямо в THRM или через RTSS OverlayEditor.

### Служба ядра недоступна

Проверьте, что файл `THRM Core.exe` присутствует в папке установки и не помещён антивирусом в карантин. После восстановления перезапустите THRM.

### Нет прав доступа к устройству в Linux

Установите udev-правила и переподключите устройство:

```bash
sudo cp scripts/99-flydigi-fan.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### Приложение продолжает работать после закрытия окна

По умолчанию THRM сворачивается в системный трей, чтобы не прерывать управление вентилятором. Для полного выхода нажмите правой кнопкой по значку в трее → **Выход** (или используйте кнопку «Выйти полностью» в настройках).

<details>
<summary><strong>English overview</strong></summary>

THRM is an open-source, third-party desktop controller for Flydigi BS-series laptop coolers. This repository is a fork of [TIANLI0/THRM](https://github.com/TIANLI0/THRM) adding full **Russian (`ru-RU`)** localization across the UI, system tray, notifications, hotkeys, and Windows installer.

### Supported devices

* Flydigi BS1 — BLE
* Flydigi BS2 — HID
* Flydigi BS2 Pro — HID
* Flydigi BS3 — HID
* Flydigi BS3 Pro — HID

BS2, BS2 Pro, BS3 and BS3 Pro must first be paired through the operating system's Bluetooth settings.

### Highlights

* Automatic temperature-based fan control with editable curves and multiple profiles
* Fixed RPM and manual gear control
* Adaptive curve learning & cooling benefit test
* Temperature, power and fan history + optional GPU monitoring disable switch
* Noise calibration and resonance avoidance
* Scheduled profile switching & RGB lighting controls
* Tray mode, autostart, global hotkeys, and RTSS OSD output (Windows)
* Windows, Linux and (experimental) macOS builds
* Russian, English, Simplified Chinese, Japanese and Korean interfaces

Download the latest installer or portable package from the [Releases page](https://github.com/AceAsket/THRM/releases/latest).

</details>

<details id="разработка-и-сборка">
<summary><strong>Разработка и сборка</strong></summary>

## Архитектура

```text
┌───────────────────────────────────────────────┐
│                  THRM GUI                     │
│       Wails v3 + Next.js + React WebView      │
└──────────────────────┬────────────────────────┘
                       │ IPC
                       ▼
┌───────────────────────────────────────────────┐
│                 THRM Core                     │
│                                               │
│  ├─ HID / BLE связь с подставкой              │
│  ├─ SmartControl адаптивное управление        │
│  ├─ Кривые, расписание, хоткеи и трей         │
│  ├─ Конфигурация, логи и диагностика          │
│  └─ Мониторинг температур и мощности          │
└───────────────┬───────────────────┬───────────┘
                │                   │
                ▼                   ▼
       Windows TempBridge     Нативные датчики Linux
       LibreHardwareMonitor   hwmon / gopsutil
       PawnIO                 nvidia-smi / NVML
```

GUI и Core работают как независимые процессы (Named Pipe в Windows, Unix Domain Socket в Linux/macOS).

## Технологический стек

| Модуль          | Технологии                              |
| --------------- | --------------------------------------- |
| Бэкенд          | Go 1.26+                                |
| Десктоп-оболочка| Wails v3                                |
| Фронтенд        | Next.js 16, React 19, TypeScript        |
| UI              | Tailwind CSS 4, Radix UI, shadcn/ui     |
| Анимация/графики| Framer Motion, Recharts                 |
| Мост (Windows)  | C#, .NET 8, LibreHardwareMonitor, PawnIO|
| HID / BLE       | `go-hid`, `tinygo.org/x/bluetooth`      |
| Трей            | `fyne.io/systray`                       |

## Локальная разработка и сборка

Общие зависимости: Go 1.26+, Bun, Git, Wails v3 CLI (`go install github.com/wailsapp/wails/v3/cmd/wails3@v3.1.0`).

```bash
go mod download
cd frontend && bun install && cd ..
wails3 task dev
```

Сборка в Windows (требуются .NET SDK 8.0+, `go-winres`, [FluentSetup](https://github.com/TIANLI0/FluentSetup/releases)):

```bat
build_bridge.bat
build.bat
```

Сборка в Linux / macOS:

```bash
chmod +x build.sh
./build.sh
```

Проверка и тесты:

```bash
go test -short ./...
cd frontend && bun run typecheck && bun run build
```

</details>

## Автор и благодарности

* Оригинальный автор проекта: **TIANLI0** ([@TIANLI0](https://github.com/TIANLI0), [TIANLI0/THRM](https://github.com/TIANLI0/THRM))
* Русская локализация и сборки в этом форке: [@AceAsket](https://github.com/AceAsket)
* Используемые открытые проекты: [Wails](https://wails.io/), [Next.js](https://nextjs.org/), [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), [PawnIO](https://pawnio.eu/)

## Отказ от ответственности

THRM — независимое стороннее ПО с открытым исходным кодом, не аффилированное с Flydigi. Все риски, связанные с использованием пользовательских оборотов, подсветки, сервисных и экспериментальных функций, пользователь берёт на себя.

## Лицензия и политики

* Проект распространяется под лицензией [MIT License](LICENSE).
* [Политика подписи кода (upstream)](CODE_SIGNING_POLICY.md)
* [Политика конфиденциальности](PRIVACY.md)
