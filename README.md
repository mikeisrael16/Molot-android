# МОЛОТ — Android-сборка (Capacitor + AdMob)

Игра — это `www/index.html`. Всё остальное — обёртка для Google Play.
Сборка идёт в GitHub Actions: каждый push в ветку `main` собирает подписанный **AAB** (для Google Play) и **APK** (для установки на телефон).

## Секреты репозитория (Settings → Secrets and variables → Actions → New repository secret)
| Имя | Значение |
|---|---|
| `KEYSTORE_BASE64` | содержимое файла `KEYSTORE_BASE64.txt` |
| `KEYSTORE_PASSWORD` | пароль из `password.txt` |
| `KEY_PASSWORD` | тот же пароль из `password.txt` |
| `KEY_ALIAS` | `molot` |

Необязательная переменная (вкладка **Variables**): `ADMOB_APP_ID` — ваш App ID из AdMob (`ca-app-pub-…~…`). Пока её нет, используется тестовый App ID Google.

## Обновить игру
Замените `www/index.html` новым `molot.html` (переименовав в `index.html`) и сделайте commit — через несколько минут во вкладке **Actions** появится новая сборка. Номер версии растёт сам.

## Реклама
Настройки рекламы — в начале блока `ADS` внутри `www/index.html` (поиск по `ADCFG`):
- `interstitial` — ID рекламного блока (сейчас тестовый блок Google);
- `testing: true` — тестовый режим. Для продакшена: свой ID блока и `testing:false`, плюс переменная `ADMOB_APP_ID`.
Реклама показывается после победы на уровне и после проигрыша (после проигрыша — не чаще раза в минуту).

**Не теряйте файл `molot-upload.jks` и пароль** — без них нельзя будет выпускать обновления.
