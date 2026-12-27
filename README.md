![CICADAMATA — чёрная бабочка между крыльями цикады и дорожками платы](.github/cover.webp)

<a name="cicadamata-на-русском"></a>**Русская локализация** · Фанатский перевод команды NOTFOUNDVPN

[Скачать для Windows и Linux](https://github.com/Gedrain/CICADAMATA-RU/releases/latest)  ·  [Глоссарий](translations_src/GLOSSARY.md)  ·  [Что нового](RELEASE_NOTES.md)

Переведены меню, диалоги, субтитры, названия глав, позывные и записи терминалов. Имена персонажей сохранены. Кириллица добавлена в оригинальные шрифты игры.

### Установка

1. Закрой игру и скачай установщик для своей системы.
   - **Windows**  Распакуй ZIP и запусти `CICADAMATA_RU_Installer_Windows.exe`.
   - **Linux и Steam Deck**  Разреши выполнение файла `.AppImage` и запусти его.
2. Проверь найденную папку Steam. Если путь неверный, нажми **Изменить**. Выбери **Установить**.
3. Открой **Настройки → Игра → Язык**, выбери русский язык и перезапусти игру.

После обновления игры или проверки файлов Steam запусти установщик снова. Если версия несовместима, дождись нового релиза перевода.

<details>
<summary>Скриншоты и возврат к оригиналу</summary>

![Окно установщика](docs/screenshots/installer.jpg)

[Загрузка](docs/screenshots/intro_boot.jpg) · [Логотип](docs/screenshots/intro_logo.jpg) · [Заставка](docs/screenshots/intro_seal.jpg)

Чтобы сменить язык, выбери **English** и перезапусти игру. Чтобы убрать перевод, нажми **Вернуть оригинал** в установщике. Он использует резервную копию `CICADAMATA.pck.orig`. Если копии нет, проверь целостность файлов игры в Steam.

</details>

<a name="что-переведено"></a><a name="как-это-устроено"></a>
<details>
<summary>Перевод и устройство проекта</summary>

В [исходниках локализации](translations_src/) хранятся тексты, глоссарий и переключатель языка. В [payload](payload/) находятся готовые файлы и контрольная сумма исходного пакета. В [installer_src](installer_src/) расположен проект установщика.

Установщик добавляет в `CICADAMATA.pck` каталог `ru.translation`, копии скриптов с переведёнными строками, шрифты `bitpop` и `N4NOOSE` и настройки локали. Английская версия использует исходные ресурсы.

</details>

<a name="сборка-из-исходников"></a>
<details>
<summary>Сборка из исходников и установка из терминала</summary>

Для сборки нужны купленная копия игры, Python 3.14 или новее с `fonttools` и `pillow`, Godot 4.7.2 (`godot` в `PATH`). Для создания установщиков нужны шаблоны экспорта Godot.

```sh
python3 tools/build_all.py --pck /путь/к/чистому/CICADAMATA.pck --installers
```

Скрипт распакует игру и декомпилирует её через [GDRE Tools](https://github.com/GDRETools/gdsdecomp) в `work/`,
соберёт данные перевода, пропатчит скрипты, сконвертирует шрифты, соберёт `payload/`,
а с `--installers` — ещё и установщики в `dist/`.

Установка без графического интерфейса — `python3 install.py [папка_игры]`, откат — `./restore.sh [папка_игры]`.

</details>

<a name="отказ-от-ответственности"></a>
<sub>Некоммерческий проект, не связанный с FLOWERGARDEN. Игра и материалы принадлежат правообладателям. Нужна купленная копия <a href="https://store.steampowered.com/app/3817250/">игры в Steam</a>.</sub>

---

<a name="the-terminal-glossary"></a>
<details>
<summary>SQL · The terminal glossary</summary>

A terminal requests a callsign in Russian but accepts only the first word of the English original. The entries below come from the [translation glossary](translations_src/GLOSSARY.md).

```sql
WITH glossary(source, translation) AS (
  VALUES ('MESSENGER',    'ВЕСТНИК'),
         ('WHITE RABBIT', 'БЕЛЫЙ КРОЛИК'),
         ('SILICA',       'КРЕМНЕЗЁМ')
)
SELECT 3 AS fragment,
       lower(substr(source, 1, instr(source || ' ', ' ') - 1)) AS word
FROM glossary
WHERE translation = 'БЕЛЫЙ КРОЛИК';
```

This standalone SQLite query returns one of five fragments. The [visitor register](https://github.com/Gedrain/GedRain#the-visitor-register) explains how to assemble them.

</details>
