<div align="center">

# Приборная панель (Dashboard)

**Мощный нативный системный монитор и виджет для рабочего стола macOS - аналог Conky из Linux**

![macOS](https://img.shields.io/badge/macOS-13_Ventura%2B-334155?style=flat-square&logo=apple&logoColor=white)
![Universal Binary](https://img.shields.io/badge/Universal_Binary-Apple_Silicon_%7C_Intel-1d4ed8?style=flat-square&logo=apple&logoColor=white)
![Version](https://img.shields.io/badge/Версия-1.0-475569?style=flat-square)
![Size](https://img.shields.io/badge/Размер-0.75_MB-0f766e?style=flat-square)
![License](https://img.shields.io/badge/Лицензия-Freeware-1f2937?style=flat-square)

[**Скачать Dashboard-1.0.dmg**](https://github.com/iceumbra-pro/Dashboard/releases/download/v1.0/Dashboard-1.0.dmg) | [**Страница на сайте**](https://iceumbra-pro.github.io/dashboard/) | [**YouTube**](https://www.youtube.com/@iceumbra-pro)

</div>

---

## О приложении

**Приборная панель (Dashboard)** - это лёгкий и быстрый **аналог Conky для macOS**: стильный системный виджет на рабочий стол, который показывает всю важную информацию о состоянии MacBook или iMac в реальном времени.

Программа написана на чистом нативном **Swift, SwiftUI, AppKit, IOKit, Network и CoreWLAN** - без Electron, браузерных движков, рекламы, подписок и скрытой телеметрии. Установщик весит всего **0.75 МБ** и работает в формате **Universal Binary** (Apple Silicon (серия M): macOS 13 Ventura - 27 Golden Gate и выше; Intel: macOS 13 Ventura - 26 Tahoe).

## Скриншоты

| Виджет на рабочем столе | Окно настроек |
| :---: | :---: |
| <img src="dashboard-widget.png" alt="Приборная панель (Dashboard) - системный монитор и виджет для macOS, аналог Conky" width="270"> | <img src="dashboard-settings.png" alt="Настройки виджета Приборная панель (Dashboard) для macOS" width="360"> |

## Что показывает виджет

- **Часы и индикаторы системы** - точное время с секундами, живые значки Wi-Fi, Bluetooth, AirDrop и режима «Не беспокоить».
- **Процессор (CPU) и охлаждение** - общая загрузка в процентах, шкала температуры (°C, датчики SMC / Apple Silicon), столбцы по ядрам, обороты вентилятора (об/мин) и топ-5 самых прожорливых процессов.
- **Оперативная память (RAM)** - топ-5 процессов по потреблению памяти, шкала занятой/общей памяти, реальное давление памяти ядра macOS и объём swap на диске.
- **Сеть и трафик** - скорость загрузки и отдачи в реальном времени, тонкий график в стиле Conky и постоянный счётчик всего полученного трафика с кнопкой сброса.
- **Диск (SSD / HDD)** - живая скорость чтения и записи, график дисковой активности и полоса занятого/свободного места.
- **Батарея и энергопотребление** - процент заряда, точный статус (от сети / зарядка / от батареи) и топ-3 приложений с высоким расходом энергии.
- **Время работы (Uptime)** - сколько Mac работает без перезагрузки.

## Гибкая настройка и удобство

- **3 языка интерфейса** (переключение без перезапуска): русский, украинский, английский.
- **3 цветовые темы:** синяя, белая, чёрная.
- **Прозрачность фона от 0% до 100%** (с шагом 10%) - от плотной карточки до невидимого стекла прямо поверх обоев.
- **Свободный размер и позиция** - тяните за любое место, меняйте масштаб за любой край или угол, фиксируйте позицию (`Cmd + L`).
- **Память для нескольких мониторов** - запоминает отдельное расположение для встроенного экрана MacBook и внешних дисплеев.
- **Интервал обновления 1-4 секунды** - выберите баланс между плавностью графиков и минимальной нагрузкой.
- **Строка меню macOS и контекстное меню** - показ/скрытие виджета, сброс счётчика сети, настройки (`Cmd + ,`), опциональный автозапуск при входе (по умолчанию выключен) и автопроверка обновлений через GitHub Releases.

## Установка на macOS

1. Скачайте **`Dashboard-1.0.dmg`** в разделе [**Releases**](https://github.com/iceumbra-pro/Dashboard/releases/latest).
2. Откройте образ и перетащите **`Приборная панель.app`** в папку **Программы (Applications)**.
3. **Первый запуск (Gatekeeper):** приложение бесплатное и не использует платную подписку Apple Developer ID. Попытайтесь открыть приложение, нажмите **Готово**, затем откройте *Системные настройки -> Конфиденциальность и безопасность -> Всё равно открыть* (на macOS 13-14 также работает правый клик -> *Открыть*).

**Проверка целостности (SHA-256):** выполните в Терминале `shasum -a 256 ~/Downloads/Dashboard-1.0.dmg` и сравните результат со значением SHA-256 справа от файла в разделе Releases.

---

## English Overview - Conky Alternative for macOS

**Dashboard (Приборная панель)** is a lightweight, native macOS desktop system monitor widget inspired by **Conky for Linux**. Built purely with **Swift, SwiftUI, AppKit, IOKit, CoreWLAN, and Network** (no Electron, no ads, no trackers, no telemetry), packed into a **0.75 MB Universal Binary** (Apple Silicon (M-series): macOS 13 Ventura - 27 Golden Gate and later; Intel: macOS 13 Ventura - 26 Tahoe).

- **Monitors in real time:** live clock, Wi-Fi / Bluetooth / AirDrop / DND indicators, CPU load, CPU temperature (°C), per-core bars, fan speed (RPM), top 5 CPU processes, top 5 RAM processes, kernel memory pressure, swap, network download/upload speed with persistent total counter, disk read/write speed and storage usage, battery status with top 3 energy impact apps, and system uptime.
- **Customizable desktop widget:** 3 live languages (EN/UK/RU), 3 themes (Blue, White, Black), adjustable opacity (0%-100%), refresh interval (1-4 s), lock position (`Cmd+L`), smooth resize from any edge or corner, multi-display position memory, optional Launch at Login (off by default), and optional GitHub Releases update checks.

---

## Поддержка и обратная связь

- Страница на сайте: [iceumbra-pro.github.io/dashboard/](https://iceumbra-pro.github.io/dashboard/)
- YouTube (обзоры и обновления): [@iceumbra-pro](https://www.youtube.com/@iceumbra-pro)
- Почта (обратная связь и PayPal): `infiniti.enterprise@outlook.com` (копируется в один клик в окне настроек)
- Сообщить об ошибке или предложить идею: [GitHub Issues](https://github.com/iceumbra-pro/Dashboard/issues)

> Все приложения IceUmbra полностью бесплатны и не содержат рекламы. Если наши приложения оказались для вас полезными и вам нравится то, что мы делаем, вы можете добровольно поддержать развитие проекта и выпуск новых версий через PayPal. Спасибо за вашу поддержку!

## Лицензия

**Freeware - Закрытый исходный код - Все права защищены © 2026 IceUmbra.**

Приложение бесплатно для скачивания и личного использования. Исходный код является закрытым. Модификация, распространение изменённых копий и коммерческая перепродажа без разрешения автора запрещены.
