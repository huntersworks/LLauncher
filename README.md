# L

> L - лаунчер для Steam и Minecraft

[![Версия](https://img.shields.io/badge/version-1.0.1-ffd400)](https://github.com/huntersworks/LLauncher)
[![Платформа](https://img.shields.io/badge/platform-Windows%207%2F8%2F10%2F11-0078d4)](https://github.com/huntersworks/LLauncher)
[![Лицензия](https://img.shields.io/badge/license-MIT-green)](LICENSE)

L - оффлайн лаунчер для Steam и Minecraft. Находит установленные игры и сборки, показывает иконки и версии, запускает в один клик. Ничего не качает, не собирает данные и не требует интернета. Приветствие по времени суток, переключатель RU/EN, портативный режим. Ставится в Program Files или работает без установки.

**Сайт проекта:** https://github.com/huntersworks/LLauncher

## Возможности

- **Steam** - находит установленные игры по `steamapps/common/<папка>`, название берёт из `appmanifest_*.acf`, иконку - из самого `.exe`. Запуск через `steam://rungameid/<appid>`. Есть поиск и повторное сканирование.
- **Minecraft** - выбор лаунчера: **Prism Launcher** или **TLauncher**.
  - Prism: читает `instance.cfg` и `mmc-pack.json`, показывает загрузчик и версию Minecraft, запускает `prismlauncher.exe --launch <id>`.
  - TLauncher: показывает найденные версии и открывает сам лаунчер.
- **Шаг с версией Windows** - для Windows 7/8 и 10/11 отличаются пути к папкам и к `prismlauncher.exe`, поэтому лаунчер спрашивает версию и показывает ожидаемые пути.
- **Переключатель языка** RU / EN, выбор запоминается.
- **Приветствие по времени суток** - утром, днём, вечером и ночью разные фразы, с шутками и шансом 20% на `GOOOOD MORNING VIETNAM`.
- **Первый запуск** - просит никнейм (можно пропустить), дальше приветствует по имени.

## Скриншоты

<img width="1179" height="814" alt="image" src="https://github.com/user-attachments/assets/6bf75105-e387-4475-a8fc-6283fd09622b" />
<img width="1183" height="811" alt="image" src="https://github.com/user-attachments/assets/5f96c458-91d9-4c51-ad45-4b783ff2b259" />
<img width="1173" height="776" alt="image" src="https://github.com/user-attachments/assets/2cde66ff-fc1c-47aa-916a-6822dd8d8c12" />


## Установка

**Вариант 1 - установщик.** Запусти `L-Setup-1.0.1.exe`. Windows спросит разрешение администратора: это нужно, чтобы положить файлы в `C:\Program Files\L-Launcher` и создать ярлыки.

Установщик создаёт:
- `C:\Program Files\L-Launcher\` - L.exe, icon.ico, README.md, LICENSE, Uninstall.exe
- ярлык `L` на рабочем столе и в меню Пуск
- запись в «Установку и удаление программ»
- лог: `%ProgramData%\L-Launcher\install.log` (пути, размеры и SHA-256 каждого файла)

Удаление: «Установка и удаление программ» → L → Удалить, либо `Uninstall.exe` в папке установки.

**Вариант 2 - портативно.** Скачай `L.exe`, положи в любую папку и запусти. Настройки сохранятся в `config.ini` рядом с файлом.

Требования: Windows 7 / 8 / 8.1 / 10 / 11, .NET Framework 4.5+ (входит в Windows).

## Антивирус и SmartScreen

Файлы не подписаны, поэтому Windows может ругаться. Это про отсутствие подписи, а не про вирусы.

- **SmartScreen**: «Подробнее» → «Выполнить в любом случае».
- **Defender**: иногда помечает `L.exe` как `Trojan:Win32/Bearfoos.A!ml`. Суффикс `!ml` - машинная эвристика, она часто ложно срабатывает на маленькие неподписанные .NET-программы. Если доверяешь - добавь папку лаунчера в исключения Defender.
- Проверить файл можно на [VirusTotal](https://www.virustotal.com/), хеш (SHA-256) указан рядом с релизом.
- Если хочешь помочь проекту - отправь файл на [Microsoft WDSI](https://www.microsoft.com/en-us/wdsi/filesubmission) как false positive.

## Сборка из исходников

Нужен компилятор C# из состава Windows (.NET Framework 4.x):

```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /out:L.exe ^
  /win32icon:icon.ico /reference:System.Windows.Forms.dll /reference:System.Drawing.dll ^
  /reference:System.Web.Extensions.dll /optimize+ src\Program.cs src\MainForm.cs
```

## Конфиденциальность

- Лаунчер **не собирает** никакие данные.
- Нет аналитики, нет телеметрии, нет сетевых запросов.
- Все функции работают исключительно на стороне клиента.
- Лаунчер не требует интернета и полностью работает автономно.
- В `config.ini` хранятся только ник и язык.

## Лицензия

MIT. Подробнее - в файле [LICENSE](LICENSE).

## Поддержать проект

**Если лаунчер оказался полезен - можно поддержать проект. Реквизиты и ссылка появятся здесь позже.**
