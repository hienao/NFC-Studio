<p align="center"><img src="assets/readme/icon-v2.png" width="88" height="88" alt="NFC Studio"></p>

<h1 align="center">NFC Studio</h1>

<p align="center"><strong>Читайте. Разбирайтесь. Записывайте.</strong></p>
<p align="center">Практичные инструменты NFC для Android.</p>

<p align="center"><a href="https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=read_write_ru">Установить из Google Play</a> · <a href="https://apps.51cloud.de/nfc-studio/">Сайт</a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.ar.md">العربية</a> · Русский</p>

<p align="center">
  <a href="assets/readme/en-US/read.png"><img src="assets/readme/en-US/read.png" width="31%" alt="NFC Studio — read tags on phone"></a>
  <a href="assets/readme/en-US/write.png"><img src="assets/readme/en-US/write.png" width="31%" alt="NFC Studio — write tags on phone"></a>
  <a href="assets/readme/en-US/tools.png"><img src="assets/readme/en-US/tools.png" width="31%" alt="NFC Studio — tools on phone"></a>
</p>

<p align="center"><a href="assets/readme/en-US/tablet.png"><img src="assets/readme/en-US/tablet.png" width="72%" alt="NFC Studio — write tags on tablet"></a></p>

<p align="center"><sub>Предпросмотр приложения на телефоне и планшете. Нажмите для увеличения; внешний вид и доступность зависят от версии.</sub></p>

## Работайте со своими метками

NFC Studio показывает технологии, ёмкость, доступность записи и записи NDEF. Записывайте текст, ссылки, Wi-Fi и контакты на совместимые метки с последующей проверкой чтением. История, шаблоны и именованные метки хранятся на устройстве без регистрации. Можно импортировать поддерживаемое содержимое QR и переносить локальные данные через JSON.

> **Только с разрешения**
>
> Чтение памяти не обходит защиту. Диагностический JSON может содержать исходные данные NDEF и по выбору полный UID. Читайте разрешённые секторы MIFARE Classic (Pro) и страницы NTAG213/215/216 со своими ключами или паролем. Сравнивайте два чтения и проверяйте данные перед экспортом без шифрования. Просматривайте блоки NFC-V и страницы Ultralight EV1. Подтверждайте каждую APDU ISO-DEP только на разрешённых тестовых картах. Команды могут изменить или заблокировать карту.
>
> Для разрешённого чтения страниц NTAG не нужен Pro. Для записи с аутентификацией нужны Pro, действительные учётные данные и совместимая метка.

**EN** · [Гостевой Wi-Fi](https://apps.51cloud.de/nfc-studio/#section-2-en) · [Ссылка на меню](https://apps.51cloud.de/nfc-studio/#section-3-en) · [Визитка](https://apps.51cloud.de/nfc-studio/#section-4-en) · [Ошибки записи](https://apps.51cloud.de/nfc-studio/#section-5-en)

[Пакетная запись с Pro · Google Play](https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=batch_ru)

## Начало работы

1. Установите приложение на устройство с NFC и Android 7.0 или новее.
2. Включите NFC, откройте приложение на переднем плане и поднесите метку к антенне.
3. Проверьте результат. Для записи используйте совместимую доступную для записи метку и держите её неподвижно до конца проверки.

Возможности зависят от версии, оборудования, ёмкости и ограничений доступа. Приложение не клонирует UID, не извлекает ключи и не обходит аутентификацию. Копирование поддерживаемых данных не воспроизводит защищённый пропуск или платёжную карту.

## Бесплатно и Pro

Чтение, обычная запись NDEF, проверка, история, шаблоны и резервные копии JSON бесплатны. Pro добавляет пакетную запись, сравнение, отчёты CSV/PDF, поддерживаемую запись с аутентификацией и инструменты NTAG21x/MIFARE Classic. Пока Pro активен, рекламные баннеры скрыты.

В основном приложении можно самостоятельно запустить пробный период на семь дней или купить бессрочный доступ одним платежом. Пробный период не требует оплаты и не приводит к автоматическому списанию по окончании. Годовая подписка продлевается автоматически, если её не отменить в Google Play. Доступные планы и местные цены отображаются до покупки. Для восстановления используйте исходный аккаунт Play.

## Данные и помощь

Содержимое NFC обрабатывается локально. Полный UID и сохранение полного содержимого по умолчанию отключены. История чтения и записи хранится 30 дней, старые записи удаляются при запуске; шаблоны и сохранённые метки остаются до удаления. Аналитика использования и отчёты о сбоях необязательны и изначально отключены. Реклама, платежи и диагностика ML Kit могут использовать сервисы Google; Pro не удаляет все SDK.

Интерфейс и описания доступны на английском, китайском, японском, немецком, испанском, португальском, индонезийском, арабском и русском. Руководства: [английский](docs/getting-started.md), [упрощённый китайский](docs/zh-CN/getting-started.md). FAQ: [английский](docs/faq.md), [упрощённый китайский](docs/zh-CN/faq.md).

[Сообщите об ошибке](https://github.com/hienao/NFC-Studio/issues/new?template=bug_report.yml) или [предложите функцию](https://github.com/hienao/NFC-Studio/issues/new?template=feature_request.yml) на английском или китайском. Не публикуйте UID, личные данные, пароли, ключи и настоящие резервные копии. [Участие (EN/ZH)](CONTRIBUTING.md) · [Изменения (EN/ZH)](CHANGELOG.md).

Репозиторий содержит описание, документацию и обратную связь. Исходный код приложения закрыт; лицензия с открытым исходным кодом на приложение или материалы здесь не предоставляется.

[Сайт (EN/ZH/JA/DE)](https://apps.51cloud.de/nfc-studio/) · [Конфиденциальность (EN/ZH/JA/DE)](https://hienao-apps.pages.dev/nfc-studio/privacy/) · [Поддержка](mailto:shiwentao666@gmail.com)
