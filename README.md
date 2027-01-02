# qttc.github.io — Coolray X50 Wiki

Вики для владельцев Geely Coolray / Belgee X50: прошивки Community и откат,
приложения для головного устройства, CarPlay/Carlinkit, ТО, масла и жидкости,
предохранители, аккумулятор, лампы, шины и диски, ключ, коробка 7DCT, гарантия, ТО рестайлинга
(Coolray 2023+, X50+), Coolray зимой, версии машины, коды краски и решения частых проблем.

🔗 https://qttc.github.io/

## Разделы
Порядок — как на главной (`index.md`).
- [Сообщество и прошивки](https://qttc.github.io/pages/community/)
  - [Вернуть заводскую прошивку](https://qttc.github.io/pages/rollback/) — откат, Last Chance при бутлупе
  - [Флешка для ГУ](https://qttc.github.io/pages/usb/) — FAT32, MBR, до 8 ГБ
- [Приложения для ГУ](https://qttc.github.io/pages/apps/)
  - [Coolray Panel](https://qttc.github.io/pages/panel/) — своя панель и шторка для старого ГУ
  - [Стрелки навигации на приборке](https://qttc.github.io/pages/cluster-navigation/)
  - [Беспроводной Android Auto (OH Coolray, 5 ГГц)](https://qttc.github.io/pages/wireless-android-auto/)
- [CarPlay / Carlinkit](https://qttc.github.io/pages/carlinkit/)
  - [CarPlay без донгла (coorlay)](https://qttc.github.io/pages/carplay-no-dongle/)
- [Версии машины](https://qttc.github.io/pages/versions/)
  - [Coolray 2023–2025 (рестайлинг)](https://qttc.github.io/pages/restyle/)
- [Техничка](https://qttc.github.io/pages/parts/) — каталоги и PDF
  - [ТО и расходники](https://qttc.github.io/pages/to/)
  - [Ремень ГРМ](https://qttc.github.io/pages/timing-belt/)
  - [ТО рестайлинга](https://qttc.github.io/pages/to-restyle/) — Coolray 2023+, X50+, Coolray 2026
  - [Гарантия](https://qttc.github.io/pages/warranty/)
  - [Шины и диски](https://qttc.github.io/pages/tires/)
  - [Аккумулятор](https://qttc.github.io/pages/battery/)
  - [Лампы](https://qttc.github.io/pages/lamps/)
  - [Ключ](https://qttc.github.io/pages/key/)
  - [Коробка 7DCT](https://qttc.github.io/pages/dct/)
  - [Предохранители](https://qttc.github.io/pages/fuses/)
  - [Схемы и руководства](https://qttc.github.io/pages/manuals/)
  - [Масло и жидкости](https://qttc.github.io/pages/oil/)
  - [Коды краски](https://qttc.github.io/pages/paint-codes/)
- [Coolray зимой](https://qttc.github.io/pages/winter/)
- [Сигнализация и автозапуск](https://qttc.github.io/pages/alarm/)
- [Проблемы и решения](https://qttc.github.io/pages/problems/)
  - [Значки на приборной панели](https://qttc.github.io/pages/warning-lights/)
  - [Стуки, скрипы и свист](https://qttc.github.io/pages/noise/)
- [Поддержать проект](https://qttc.github.io/pages/support/) — ЮMoney и Telegram @walt
- В подвале: [О сайте](https://qttc.github.io/pages/about/) (источники фактов и как они проверяются),
  [Политика конфиденциальности](https://qttc.github.io/pages/privacy/)

## Стек
Сайт собран на Jekyll и хостится на GitHub Pages. SEO-теги генерирует
`jekyll-seo-tag`, карта сайта — `jekyll-sitemap`, хлебные крошки и FAQ-разметка —
`_includes/breadcrumbs.html` и `_includes/faq-jsonld.html`, разметка Article — `_includes/article-jsonld.html`
(автор — Organization со ссылкой на `/pages/about/`). Кнопки пожертвований — `_includes/support-buttons.html`,
баннер согласия на статистику — `_includes/consent.html`.

Кроме `sitemap.xml` есть `sitemap.txt` и `sitemap-pages.xml` (тот же список под новым URL — GSC
месяцами держал старую карту в «Не получено»); обе указаны в `robots.txt`. `assets/pdf` из sitemap исключены
(`defaults` в `_config.yml`). Старый адрес `/community/` — `community.html`: переадресация meta refresh +
canonical на `/pages/community/`, `sitemap: false` (GitHub Pages не умеет 301). Так же `parts.html`:
`/parts/` → `/pages/parts/` (Яндекс получал 404 на `/parts`); так же `carlinkit.html`: `/carlinkit/` → `/pages/carlinkit/` (404 в Яндексе 25.12.2026).

Настройки в `_config.yml`:
- `support:` — ссылки для кнопок «Поддержать» (`yoomoney`, `tbank`, `wallet`, `wallet_qr`, `wallet_coin`).
  Пустая строка скрывает кнопку: в шаблоне проверка `.size > 0`, потому что `""` в Liquid истинна.
- `winter: true` — зимнее оформление (`assets/css/winter.css`, снег и снежинки над логотипом); выключить — `false`.
- `metrika_id`, `webmaster_verifications` — счётчик Метрики и мета-теги подтверждения прав.

У страницы-подраздела в front matter задаются `parent` (URL раздела) и `crumb`
(короткое имя для хлебных крошек). `faq: true` включает FAQ-разметку из
подзаголовков `###` со знаком «?»; ответ — текст до «К оглавлению», `------` или следующего `##`.
`car:` — для какой версии машины страница (`дорестайлинг`, `рестайлинг`, `служебная`; без поля — «все версии»):
уходит в Метрику параметром визита «Страница для версии». Выбор машины на главной — `_includes/car-pick.html`,
подборки ссылок — `_data/cars.yml`; выбор в localStorage `my-car`, в Метрику (userParams «Машина») — только при согласии.

## Статистика
Яндекс Метрика, счётчик `metrika_id` в `_config.yml`; Вебвизор, карта кликов и переходы по ссылкам
выключены (`webvisor`, `clickmap`, `trackLinks` = `false`). Код грузится
только после «Разрешить» в баннере (`_includes/consent.html`, стили `.consent` в `main.css`);
выбор хранится в localStorage `metrika-consent` (`yes` / `no`, крестик = `no`). Сменить выбор —
кнопки с `data-consent-reset` на `/pages/privacy/`; «Отключить статистику» заодно стирает cookie
`_ym*`/`mdd` и записи `_ym*` в local/sessionStorage. `tag.js` подключать с `?id=<номер>`: без него
скрипт грузится, но счётчик молча не стартует. Проверка на живом сайте — запрос
`mc.yandex.ru/watch/<номер>` после «Разрешить».

До согласия в sessionStorage вкладки (не cookie, никуда не уходят) хранятся источник входа без query
(`entry-referrer`), utm-метки первой страницы (`entry-utm`) и число страниц до согласия
(`pages-before-consent`). Если «Разрешить» нажали не на первой странице, первый хит идёт с `defer`
и `referer` = источник входа, а к адресу добавляются utm-метки — иначе визит попадает во «Внутренние
переходы». При согласии уходит параметр «Согласие» (страница по счёту, секунд на странице); прочитавшим
страницу дольше 15 с до клика — `notBounce`. В наших внешних ссылках (закрепы TG, GitHub, Drive2) —
`?utm_source=…&utm_medium=…`, в `robots.txt` для них `Clean-param`.

`last_modified_at: ГГГГ-ММ-ДД` даёт `<lastmod>` в `sitemap.xml` и `dateModified` в разметке —
обновлять при каждой содержательной правке страницы.

## Локальная сборка
Нужен Ruby (на Windows — MSYS2 UCRT64: `pacman -S mingw-w64-ucrt-x86_64-ruby`).
Версии Jekyll и плагинов в `Gemfile` совпадают с GitHub Pages; гем `github-pages`
не используется, т.к. не ставится на Ruby 4.

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Сайт откроется на http://localhost:4000. Гемы ставятся в `vendor/` внутри проекта.

Перед пушем — сборка и проверка: ссылки и якоря, валидность JSON-LD, чистота ответов FAQ,
у `faq: true` есть вопросы, `<lastmod>` в sitemap (404 и страницы-переадресации пропускаются).
Код выхода 1 — есть проблемы. Проверять после `jekyll build`, а не после `jekyll serve`: у serve
в `_site/sitemap.xml` адреса localhost, и проверка даёт ложные «NO SITEMAP».
В Bash MSYS2 `bundle` не в PATH — `/ucrt64/bin/bundle`.

```bash
bundle exec jekyll build
python _scripts/check_site.py
```

## Правила контента
- Ссылки на APK и архивы прошивок/откатов — только на посты в Telegram-чате; новые файлы
  в репозиторий не заливать. Уже лежащие `assets/files/coolray_5ghz_fix_v1.1.zip` (беспроводной
  Android Auto) и `assets/files/rollback/*.zip` (частичный откат: ES, ViperFX, AutoKit, IPKServer;
  Last Chance) оставлены; при новой версии в чате — заменить ссылкой на пост.
- С фото убирать специфичную информацию: госномера, VIN, серийники, адреса, ФИО.
- Не больше одного эмодзи в строке; эмодзи не ставить в заголовки (ломают якоря). Исключение —
  вопросы FAQ: `### <span class="faq-ico" aria-hidden="true">🛢️</span> Вопрос?` (в разметку не попадает).
  На главной эмодзи только у разделов верхнего уровня, один на всех — 🔹.
- Общие инструкции (подготовка флешки и т.п.) — отдельной страницей со ссылками на неё, не копией.
- Факты — из руководства по эксплуатации и Service Manual (`assets/pdf/`), сверка по 2+ источникам;
  данные из чата помечать «по опыту владельцев», неподтверждённое не публиковать.
  Марки (АКБ, масла и т.п.) — только как «что ставят владельцы» с числом отчётов и ссылками на посты,
  без призывов купить.
- Пруф в тексте коротко («РЭ, стр. N», «SM, стр. 2-148», ссылка на пост); полные ссылки на документы —
  списком «Источники» внизу страницы после `------`.
- Чужие фото (чат, Drive2) — с подписью и ссылкой на источник; ссылки на внешние сайты в подписях — с `{:rel="nofollow noopener"}` (кроме нашего Telegram-чата).
- `main.css` и `winter.css` подключаются с `?v=<время сборки>`, чтобы после деплоя браузеры не брали старый CSS из кэша (GitHub Pages отдаёт `max-age=600`).
- `<title>` страниц выводится без приписки сайта (`_includes/head-custom.html`, `{% seo title=false %}`).
