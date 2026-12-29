<p align="center">
  <img src="./assets/libregate-logo.png" alt="LibreGate" width="144">
</p>

<h1 align="center">LibreGate Connect для компьютера</h1>

<p align="center">
  Приложение LibreGate для Windows, macOS и Linux.
  <br>
  Вставьте ссылку на подписку, нажмите одну кнопку — и компьютер подключён.
</p>

<p align="center">
  <a href="https://github.com/LibreGate/releases/releases"><b>Скачать</b></a>
  ·
  <a href="https://t.me/LibreGate_App">Telegram-бот</a>
  ·
  <a href="https://web.libregate.xyz">Личный кабинет</a>
</p>

> [!WARNING]
> **Сейчас доступны только бета-версии.** В них возможны ошибки. Стабильной версии пока нет.

<p align="center">
  <img src="./assets/home-simple.png" alt="Главный экран" width="260">
  <img src="./assets/servers.png" alt="Выбор сервера" width="260">
  <img src="./assets/home-dark.png" alt="Тёмная тема" width="260">
</p>

## Какой файл скачать

Откройте [страницу загрузки](https://github.com/LibreGate/releases/releases), выберите самую новую версию
и разверните список «Assets».

| Система | Окончание имени файла |
| --- | --- |
| Windows x64 | `_x64-setup.exe` |
| Windows x64, без установки | `_x64_portable.zip` |
| macOS 11 и новее, Apple Silicon (M1 и новее) | `_aarch64.dmg` |
| macOS 11 и новее, Intel | `_x64.dmg` |
| Debian, Ubuntu и производные, x86_64 | `_amd64.deb` |
| Fedora и другие системы с RPM, x86_64 | `.x86_64.rpm` |

Остальные файлы (`.sig`, `.app.tar.gz`, `latest.json`) и выпуски `updater` и `updater-prerelease` нужны
для автоматического обновления, скачивать их не надо.

## Установка

### Windows

Запустите скачанный файл. У бета-версий нет цифровой подписи Windows, поэтому SmartScreen может показать
предупреждение: нажмите «Подробнее», затем «Выполнить в любом случае».

### macOS

1. Откройте `.dmg` и перетащите LibreGate Connect в «Программы».
2. Запустите приложение. Бета-версии не заверены Apple, поэтому macOS заблокирует первый запуск.
3. Откройте «Системные настройки» → «Конфиденциальность и безопасность» и нажмите «Всё равно открыть».

### Linux

Выполните команду в папке со скачанным файлом:

```bash
# Debian, Ubuntu
sudo apt install ./LibreGate.Connect_*_amd64.deb

# Fedora
sudo dnf install ./LibreGate.Connect-*.x86_64.rpm
```

> [!IMPORTANT]
> Скачивайте приложение только с этой страницы. Обходите предупреждения системы, только если файл получен отсюда.

## Обновления

Приложение само находит новые версии и предлагает их установить. В бета-версиях по умолчанию приходят и
следующие бета-версии. Отключить их можно в настройках: «Предварительные сборки».

Портативная версия для Windows сама не обновляется — скачивайте новую с этой страницы.

## Нашли ошибку?

[Создайте обращение](https://github.com/LibreGate/releases/issues/new). Укажите версию приложения, систему
и что нужно сделать, чтобы ошибка повторилась.

Обращения видны всем. Не публикуйте в них ссылку на подписку.

## Лицензия

LibreGate Connect распространяется по лицензии [GPL-3.0](./LICENSE). Приложение основано на
[Clod Clash](https://github.com/Mrvibecodic/clod-clash) и
[Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev), подключение обеспечивают ядра
[Clod Core](https://github.com/Mrvibecodic/clod-core) и [Mihomo](https://github.com/MetaCubeX/mihomo).

Исходный код каждой версии приложен к её выпуску: файл с окончанием `_source.tar.gz`.
