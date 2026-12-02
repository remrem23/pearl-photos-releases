# Pearl Photos

**A replacement for the Windows Photos app, made for big photo libraries and iPhones.**
Plug in your iPhone and get only the new photos. Open a folder of 100,000 pictures and scroll it at once. Find duplicates and bursts, back everything up to another drive. No account, no cloud — everything stays on your computer.

👉 **[Download the latest version](https://github.com/remrem23/pearl-photos-releases/releases/latest)** · Windows 10 and 11 · free public beta · open source (GPL-3.0): [source code](https://github.com/remrem23/pearl-photos) · [по-русски ↓](#pearl-photos-по-русски)

---

## Why Pearl exists

Pearl started from one everyday annoyance: **getting photos off an iPhone onto a Windows PC.** Every time you plug the phone in, Windows reads the whole phone again, folders show up half-empty, imports stall, Live Photos fall apart into a picture and a separate video, and you never know whether everything actually came over. Then the Photos app itself slows to a crawl on a large library.

Pearl fixes exactly that:

| The headache | What Pearl does |
| --- | --- |
| Every import goes through the whole phone again, and you copy the same photos twice. | Pearl remembers what it already brought over and **imports only what's new**. Exact copies are skipped. |
| Windows shows only part of the iPhone, and you can't tell why. | Pearl **tells you what may be missing, why, and what to do** — iCloud-only photos, "Optimize storage", a phone that listed only part of its folders, the wrong transfer setting. |
| You don't know if everything came over. | Pearl **compares its count with the iPhone's** and shows how it counted. |
| A Live Photo becomes two files. | A Live Photo is **one photo** in Pearl, and its motion plays. |
| The Photos app crawls on tens of thousands of pictures. | Pearl is **built and tested for 100,000-photo libraries**: the grid shows up at once, while Pearl is still reading the folder, and the date scrubber moves through years without freezing. |
| The same pictures sit in five folders and in twenty near-identical shots. | **Duplicates** finds exact copies and explains which one to keep. **Similar photos** groups bursts and copies of the same shot — you pick the keepers, nothing is chosen for you. |
| Old family videos on DVDs and in AVI/MPG don't play. | A DVD folder (`VIDEO_TS`) plays **as one movie**; old AVI and MPG files play too. |
| One dead drive and the photos are gone. | **Backups** copy your photos and videos to another drive, a USB disk or a network folder, and keep adding the new ones. The copy opens in Explorer, even without Pearl. |

## What else it does

- **Your folders stay as they are.** Add a folder and Pearl shows it where it is — it never moves, renames or changes your files. New and deleted files are picked up by themselves.
- **Opens photos instead of the Photos app** with a double click, if you want it to.
- **HEIC, RAW, JPEG, PNG, animated GIF, videos.**
- **Search** by file name and camera, in any language. **Favorites**, **albums**, filters.
- **Trash** — nothing is deleted for good until you say so, and the last clean-up can be undone.
- **Library health**: catalog backups, restore, and a clear report if something goes wrong.
- **Updates** inside the app, only if you allow it — with Cancel, the time left, and a download that resumes where it stopped.
- English and Russian, light and dark theme.

**Coming later:** people (faces) and places (map).

## Download and install

1. Open the **[latest release](https://github.com/remrem23/pearl-photos-releases/releases/latest)** and download `PearlPhotos-…-setup.exe` (recommended) or the portable `…-win-x64.zip`.
2. Windows 10 or 11, 64-bit. No administrator rights, nothing else to install.
3. The beta is not code-signed yet: if Windows says "Windows protected your PC", choose **More info → Run anyway**.
4. A new version installs over the old one and keeps your library and settings.

For iPhone videos (HEVC), Windows needs the free **HEVC Video Extensions** from the Microsoft Store — many PCs already have them. Pearl tells you if they're missing.

## Privacy

No account, no telemetry, no cloud. Pearl goes online only to check for a new version, and only if you allowed it — it asks GitHub for the latest version number and sends nothing about you. Your photos, file names and logs never leave your computer unless you send a report yourself.

## Support the author

Pearl has no ads and no tracking. If it helps you, you can **[support the author on Ko-fi ☕](https://ko-fi.com/remrem23)** — [more about support](DONATE.md).

## Found a bug?

In Pearl, press **Report a problem** at the top of the window → **Send to the developer** → drag the report file into **[@PearlPhotosBot](https://t.me/PearlPhotosBot)** on Telegram. Pearl never sends anything by itself — you send the file.

> **Beta.** Pearl Photos is nearly done, but it still has bugs. Your reports help a lot.

---

# Pearl Photos (по-русски)

**Замена приложению «Фотографии» в Windows — для больших медиатек и iPhone.**
Подключите iPhone и получите только новые снимки. Откройте папку на 100 000 фото и сразу листайте. Найдите дубликаты и серии, сделайте копию на другой диск. Без аккаунта и облака: всё остаётся на вашем компьютере.

👉 **[Скачать последнюю версию](https://github.com/remrem23/pearl-photos-releases/releases/latest)** · Windows 10 и 11 · бесплатная открытая бета · открытый код (GPL-3.0): [исходники](https://github.com/remrem23/pearl-photos)

## Зачем нужен Pearl

Pearl появился из-за одной ежедневной головной боли: **перенести фото с iPhone на компьютер с Windows.** При каждом подключении Windows заново читает весь телефон, папки видны наполовину, импорт подвисает, Live Photo распадается на фото и отдельный ролик, и непонятно, всё ли перенеслось. А потом само приложение «Фотографии» начинает тормозить на большой медиатеке.

Pearl решает именно это:

| Головная боль | Что делает Pearl |
| --- | --- |
| Каждый импорт заново проходит весь телефон, одни и те же фото копируются дважды. | Pearl помнит, что уже перенёс, и **берёт только новое**. Точные копии пропускаются. |
| Windows видит только часть iPhone, и непонятно почему. | Pearl **объясняет, чего может не хватать, почему и что сделать**: снимки только в iCloud, «Оптимизация хранилища», телефон показал список не полностью, не та настройка переноса. |
| Непонятно, всё ли перенеслось. | Pearl **сверяет своё число с числом на iPhone** и показывает, как считал. |
| Live Photo превращается в два файла. | В Pearl Live Photo — **один снимок**, и его движение воспроизводится. |
| «Фотографии» тормозят на десятках тысяч снимков. | Pearl **сделан и проверен на медиатеках в 100 000 фото**: сетка видна сразу, пока Pearl ещё читает папку, а ползунок дат листает годы без зависаний. |
| Одни и те же фото лежат в пяти папках, а похожих кадров — двадцать. | **Дубликаты** находят точные копии и объясняют, какую оставить. **Похожие снимки** собирают серии и копии одного кадра — что оставить, решаете вы, заранее ничего не отмечено. |
| Старые семейные видео на DVD, в AVI и MPG не открываются. | Папка DVD (`VIDEO_TS`) играет **одним фильмом**, старые AVI и MPG тоже открываются. |
| Сломался один диск — и фото пропали. | **Резервные копии** переносят фото и видео на другой диск, USB-диск или в сетевую папку и сами докопируют новое. Копия открывается в Проводнике и без Pearl. |

## Что ещё умеет

- **Ваши папки остаются как есть.** Добавьте папку — Pearl покажет её на месте и никогда не переносит, не переименовывает и не меняет файлы. Новые и удалённые файлы замечает сам.
- **Открывает фото вместо «Фотографий»** двойным щелчком, если вы этого хотите.
- **HEIC, RAW, JPEG, PNG, анимированные GIF, видео.**
- **Поиск** по имени файла и камере на любом языке. **Избранное**, **альбомы**, фильтры.
- **Корзина** — ничего не удаляется навсегда без вашего решения, последнюю уборку можно отменить.
- **Состояние медиатеки**: копии каталога, восстановление и понятный отчёт, если что-то пошло не так.
- **Обновления** внутри программы, только с вашего разрешения: с отменой, временем до конца и докачкой с того же места.
- Русский и английский, светлая и тёмная тема.

**Позже:** люди (лица) и места (карта).

## Скачать и установить

1. Откройте **[последнюю версию](https://github.com/remrem23/pearl-photos-releases/releases/latest)** и скачайте `PearlPhotos-…-setup.exe` (рекомендуем) или архив без установки `…-win-x64.zip`.
2. Windows 10 или 11, 64 бит. Права администратора не нужны, ставить ничего не нужно.
3. Бета пока без цифровой подписи: если Windows скажет «Windows защитила ваш компьютер», нажмите **Подробнее → Выполнить в любом случае**.
4. Новая версия ставится поверх старой — медиатека и настройки сохраняются.

Для видео с iPhone (HEVC) Windows нужно бесплатное расширение **«Расширения для видео HEVC»** из Microsoft Store — на многих компьютерах оно уже стоит. Если его нет, Pearl подскажет.

## Приватность

Нет аккаунта, телеметрии и облака. Pearl выходит в интернет только для проверки новой версии, и только если вы это разрешили: узнаёт у GitHub номер последней версии и ничего о вас не отправляет. Ваши фото, имена файлов и журналы не покидают компьютер, если вы сами не отправите отчёт.

## Поддержать автора

В Pearl нет рекламы и слежки. Если программа вам помогает, можно **[поддержать автора на Ko-fi ☕](https://ko-fi.com/remrem23)** — [подробнее](DONATE.md#поддержать-pearl-photos).

## Нашли ошибку?

В Pearl нажмите **«Сообщить о проблеме»** вверху окна → **«Отправить разработчику»** → перетащите файл отчёта в **[@PearlPhotosBot](https://t.me/PearlPhotosBot)** в Telegram. Pearl сама ничего не отправляет — файл отправляете вы.

> **Бета.** Pearl Photos почти готов, но ошибки ещё будут. Ваши отчёты очень помогают.
