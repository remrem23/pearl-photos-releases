<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/readme-header-dark.jpg">
    <img src="images/readme-header.jpg" width="100%" alt="Pearl Photos: people, places and duplicates. Free, on your own PC.">
  </picture>
</p>

<h3 align="center">What others charge a subscription for, free and offline on your own PC.</h3>

<p align="center">
  A photo app for Windows. It sorts your photos by the people in them, puts them on a map, finds duplicates
  and keeps a backup, all on your own computer. No account, no cloud, no subscription. Open source.
</p>

<p align="center">
  <a href="https://github.com/remrem23/pearl-photos-releases/releases/latest"><img src="https://img.shields.io/github/v/release/remrem23/pearl-photos-releases?include_prereleases&label=latest%20beta&color=6d5be5" alt="Latest release"></a>
  <a href="https://github.com/remrem23/pearl-photos/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-6d5be5" alt="License: GPL-3.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-6d5be5" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/no%20account%20%C2%B7%20no%20cloud-6d5be5" alt="No account, no cloud">
</p>

<p align="center">
  👉 <a href="https://github.com/remrem23/pearl-photos-releases/releases/latest"><b>Download the latest version</b></a>
  &nbsp;·&nbsp; Windows 10 and 11 &nbsp;·&nbsp; free public beta &nbsp;·&nbsp;
  <a href="https://github.com/remrem23/pearl-photos">source code</a> &nbsp;·&nbsp;
  <a href="#pearl-photos-по-русски">по-русски ↓</a>
</p>

<table>
  <tr>
    <td width="33%" align="center"><img src="images/people.jpg" alt="People: faces grouped into people"><br><sub><b>People</b>: faces found on your PC</sub></td>
    <td width="33%" align="center"><img src="images/viewer-faces.jpg" alt="Viewer with named face frames"><br><sub><b>Viewer</b>: who is on the photo</sub></td>
    <td width="33%" align="center"><img src="images/places.jpg" alt="Places: photos on a world map"><br><sub><b>Places</b>: an offline world map</sub></td>
  </tr>
  <tr>
    <td width="33%" align="center"><img src="images/duplicates.jpg" alt="Duplicates: exact copies"><br><sub><b>Duplicates</b>: you decide what goes</sub></td>
    <td width="33%" align="center"><img src="images/iphone-import.jpg" alt="iPhone import: only what is new"><br><sub><b>iPhone import</b>: only what is new</sub></td>
    <td width="33%" align="center"><img src="images/places-month-dark.jpg" alt="A place by month, dark theme"><br><sub><b>Dark theme</b>: a place by month</sub></td>
  </tr>
</table>

> **Beta.** Pearl Photos is nearly done, but it still has bugs. Your reports help a lot.

---

## What it does

- **People.** Pearl finds faces in your photos and groups them into people, right on your computer. You give the names; when it isn't sure, it asks "Is this Anna?". Type a name in search and see every photo of that person. Faces in the viewer get a frame with the name, and you can mark a face Pearl missed. Off until you turn it on.
- **Places.** Your photos and videos on a world map or a globe, by the place stored in them, with a year scale. Click a spot to see its photos by month. The map is built in and works without the internet.
- **Duplicates and similar shots.** Exact copies across all your folders, and bursts of near-identical shots. You decide what to keep, nothing is chosen for you, and removed photos go to Pearl's own trash first.
- **Backups.** Pearl copies your photos and videos to another drive, a USB disk or a network folder and keeps adding the new ones. The copy is plain folders that open in Explorer, even without Pearl.
- **iPhone import over a cable that doesn't lose photos.** More on that below.

## The iPhone part

Pearl started from one everyday headache: getting photos off an iPhone onto a Windows PC. Windows Photos kept quietly missing photos, and nothing ever said so.

| The headache | What Pearl does |
| --- | --- |
| Right after you plug it in, the iPhone often shows Windows only part of its photos. Windows Photos imports what it got and says nothing. | Pearl **notices when the list looks cut short** and tells you: unplug, wait a few seconds, plug it back in. Nothing is lost. |
| With iCloud "Optimize iPhone Storage", many originals are only in the cloud and never come over the cable. | Pearl **explains what may be missing and why**, and shows which setting to change. |
| The iPhone converts photos for the PC: lower-quality JPEG, and photos you already imported come back as "new". | Pearl **warns you** and shows the "Keep Originals" setting. |
| Every import goes through the whole phone again, and the same photos get copied twice. | Pearl remembers what it already brought over and **imports only what's new**. |
| You never know if everything came over. | Pearl **compares its count with the iPhone's** and shows how it counted. |
| A Live Photo turns into two files. | A Live Photo is **one photo** in Pearl, and its motion plays. |

## What else it does

<p align="center"><img src="images/all-photos-dark.jpg" width="100%" alt="All photos in the dark theme"></p>

- **Your folders stay as they are.** Add a folder and Pearl shows it where it is. It never moves, renames or changes your files, and it notices new and deleted files by itself.
- **Old family videos:** a DVD folder (`VIDEO_TS`) plays as one movie; old AVI and MPG files play too.
- **HEIC, JPEG, PNG, animated GIF and videos.** Opens photos instead of the Photos app with a double click, if you want it to.
- **Search** by file name, camera or person. **Favorites**, **albums**, filters.
- **Trash:** nothing is deleted for good until you say so.
- **Library health:** catalog backups, restore, and a clear report if something goes wrong.
- **Updates** inside the app, only if you allow it.
- English and Russian, light and dark theme.

## Download and install

1. Open the **[latest release](https://github.com/remrem23/pearl-photos-releases/releases/latest)** and download `PearlPhotos-…-setup.exe` (recommended) or the portable `…-win-x64.zip`.
2. Windows 10 or 11, 64-bit. No administrator rights, nothing else to install.
3. A new version installs over the old one and keeps your library and settings.

For iPhone videos (HEVC), Windows needs the free **HEVC Video Extensions** from the Microsoft Store. Many PCs already have them, and Pearl tells you if they're missing.

## Privacy

No account, no telemetry, no cloud. Faces are found on your computer, and "Turn off and erase face data" in Settings removes them. Pearl goes online only to check for a new version, and only if you allowed it: it asks GitHub for the latest version number and sends nothing about you. Your photos, file names and logs never leave your computer unless you send a report yourself.

## Open source

The source code is at **[github.com/remrem23/pearl-photos](https://github.com/remrem23/pearl-photos)** under the GPL-3.0 license, so anyone can check exactly what Pearl does with their photos, build it themselves or help make it better.

## Support the author

Pearl has no ads and no tracking. If it helps you, you can **[support the author on Ko-fi ☕](https://ko-fi.com/remrem23)**: [more about support](DONATE.md).

## Found a bug?

In Pearl, press **Report a problem** at the top of the window → **Send to the developer** → drag the report file into **[@PearlPhotosBot](https://t.me/PearlPhotosBot)** on Telegram. Pearl never sends anything by itself: you send the file. You can also [open an issue](https://github.com/remrem23/pearl-photos/issues).

<sub>The screenshots show a demo library of drawn pictures, not real photos.</sub>

---

# Pearl Photos (по-русски)

**Бесплатное приложение для фото на Windows, которое делает то, за что обычно платят по подписке.**
Оно раскладывает фото по людям, показывает их на карте, находит дубликаты и делает резервную копию, и всё это на вашем компьютере. Без аккаунта, без облака, без подписки. Открытый код.

👉 **[Скачать последнюю версию](https://github.com/remrem23/pearl-photos-releases/releases/latest)** · Windows 10 и 11 · бесплатная открытая бета · открытый код (GPL-3.0): [исходники](https://github.com/remrem23/pearl-photos)

> **Бета.** Pearl Photos почти готов, но ошибки ещё будут. Ваши отчёты очень помогают.

## Что умеет

- **Люди.** Pearl находит лица на снимках и собирает их в людей прямо на вашем компьютере. Имена даёте вы, а когда Pearl не уверен, он спрашивает «Это Аня?». Введите имя в поиске, и увидите все снимки этого человека. В просмотре лица обведены рамкой с именем, а пропущенное лицо можно отметить самому. Раздел выключен, пока вы его не включите.
- **Места.** Ваши фото и видео на карте мира или глобусе, по месту, записанному в них, со шкалой лет. Щелчок по точке покажет её снимки по месяцам. Карта встроена и работает без интернета.
- **Дубликаты и похожие снимки.** Точные копии во всех ваших папках и серии почти одинаковых кадров. Что оставить, решаете вы, заранее ничего не отмечено, а убранные снимки сначала попадают в корзину Pearl.
- **Резервные копии.** Pearl копирует фото и видео на другой диск, USB-диск или в сетевую папку и сам докопирует новое. Копия — это обычные папки, они открываются в Проводнике и без Pearl.
- **Импорт с iPhone по кабелю, который не теряет снимки.** Подробнее ниже.

## Про iPhone

Pearl появился из-за одной ежедневной головной боли: перенести фото с iPhone на компьютер с Windows. «Фотографии» Windows тихо теряли снимки и ничего об этом не говорили.

| Головная боль | Что делает Pearl |
| --- | --- |
| Сразу после подключения iPhone часто показывает Windows только часть своих фото. «Фотографии» импортируют то, что получили, и молчат. | Pearl **замечает, когда список выглядит обрезанным**, и говорит: отключите кабель, подождите несколько секунд, подключите снова. Ничего не теряется. |
| При «Оптимизации хранилища» в iCloud многие оригиналы лежат только в облаке и по кабелю не приходят. | Pearl **объясняет, чего может не хватать и почему**, и показывает, какую настройку поменять. |
| iPhone переводит фото в формат для ПК: JPEG похуже качеством, а уже перенесённые снимки возвращаются как «новые». | Pearl **предупреждает** и показывает настройку «Переносить оригиналы». |
| Каждый импорт заново проходит весь телефон, одни и те же фото копируются дважды. | Pearl помнит, что уже перенёс, и **берёт только новое**. |
| Непонятно, всё ли перенеслось. | Pearl **сверяет своё число с числом на iPhone** и показывает, как считал. |
| Live Photo превращается в два файла. | В Pearl Live Photo — **один снимок**, и его движение воспроизводится. |

## Что ещё умеет

- **Ваши папки остаются как есть.** Добавьте папку, и Pearl покажет её на месте. Он никогда не переносит, не переименовывает и не меняет файлы, а новые и удалённые файлы замечает сам.
- **Старые семейные видео:** папка DVD (`VIDEO_TS`) играет одним фильмом, старые AVI и MPG тоже открываются.
- **HEIC, JPEG, PNG, анимированные GIF и видео.** Если хотите, фото открываются двойным щелчком в Pearl вместо «Фотографий».
- **Поиск** по имени файла, камере или человеку. **Избранное**, **альбомы**, фильтры.
- **Корзина:** ничего не удаляется навсегда без вашего решения.
- **Состояние медиатеки:** копии каталога, восстановление и понятный отчёт, если что-то пошло не так.
- **Обновления** внутри программы, только с вашего разрешения.
- Русский и английский, светлая и тёмная тема.

## Скачать и установить

1. Откройте **[последнюю версию](https://github.com/remrem23/pearl-photos-releases/releases/latest)** и скачайте `PearlPhotos-…-setup.exe` (рекомендуем) или архив без установки `…-win-x64.zip`.
2. Windows 10 или 11, 64 бит. Права администратора не нужны, ставить ничего не нужно.
3. Новая версия ставится поверх старой, медиатека и настройки сохраняются.

Для видео с iPhone (HEVC) Windows нужно бесплатное расширение **«Расширения для видео HEVC»** из Microsoft Store. На многих компьютерах оно уже стоит, а если его нет, Pearl подскажет.

## Приватность

Нет аккаунта, телеметрии и облака. Лица ищутся на вашем компьютере, а «Выключить и стереть данные о лицах» в настройках убирает их. Pearl выходит в интернет только для проверки новой версии, и только если вы это разрешили: узнаёт у GitHub номер последней версии и ничего о вас не отправляет. Ваши фото, имена файлов и журналы не покидают компьютер, если вы сами не отправите отчёт.

## Открытый код

Исходный код лежит на **[github.com/remrem23/pearl-photos](https://github.com/remrem23/pearl-photos)** под лицензией GPL-3.0. Любой может сам проверить, что Pearl делает с его фото, собрать программу сам или помочь её улучшить.

## Поддержать автора

В Pearl нет рекламы и слежки. Если программа вам помогает, можно **[поддержать автора на Ko-fi ☕](https://ko-fi.com/remrem23)**: [подробнее](DONATE.md#поддержать-pearl-photos).

## Нашли ошибку?

В Pearl нажмите **«Сообщить о проблеме»** вверху окна → **«Отправить разработчику»** → перетащите файл отчёта в **[@PearlPhotosBot](https://t.me/PearlPhotosBot)** в Telegram. Pearl сама ничего не отправляет, файл отправляете вы. Можно также [открыть issue](https://github.com/remrem23/pearl-photos/issues).
