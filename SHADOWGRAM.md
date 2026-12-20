# ShadowGram для iOS

Неофициальный клиент Telegram. Основа этого форка — открытый [Ghostgram](https://github.com/ichmagmaus111/ghostgram), коммит `3d21282cdfde03d8f0abf18cb98a35954b87b256` на базе Telegram iOS 13.5. Исходный код распространяется по GPL-2.0.

## Возможности

В форке сохранены модули Ghostgram, включая режим невидимки, историю удалённых и отредактированных сообщений, управление отправкой и переводом сообщений, защиту отдельных чатов, настройку интерфейса, обработку голоса, маски камеры, функции звонков, экспорт чатов и встроенный VLESS-прокси. Подробный перечень находится в [README Ghostgram](README.ru.md).

В меню настроек и на домашнем экране приложение называется ShadowGram. Начальный идентификатор приложения в шаблоне — `org.shadowgram.app`. Внутренние имена модулей сохраняют совместимость с исходным проектом.

## Сборка через GitHub Actions

Workflow `Build ShadowGram IPA` собирает релиз для устройства на runner `xcode-27`, включая VLESS Core. В Settings → Secrets and variables → Actions добавьте секреты `TELEGRAM_API_ID` и `TELEGRAM_API_HASH` из [my.telegram.org](https://my.telegram.org). Запустите workflow вручную во вкладке Actions.

При необходимости параметр `use_sample_api` позволяет собрать тестовый IPA на опубликованных демонстрационных данных Telegram. Этот режим предназначен только для проверки сборки и запуска, поскольку Telegram ограничивает доступ с демонстрационными данными.

После успешной сборки скачайте артефакт `ShadowGram-IPA` и извлеките `ShadowGram.ipa` из архива. IPA создаётся с тестовой подписью исходного проекта и требует повторной подписи при установке через AltStore, SideStore, Sideloadly или аналогичный инструмент. При переподписывании используйте отдельный идентификатор приложения, чтобы устанавливать ShadowGram рядом с официальным клиентом.

## Сборка

Для сборки нужен Mac с Xcode версии, установленной в `versions.json`, и Python 3. На Windows можно редактировать исходный код.

1. В каталоге проекта загрузите закреплённые версии зависимостей.

   ```sh
   git submodule update --init --recursive -j 8
   ```

2. Создайте конфигурацию.

   ```sh
   cp build-system/ghostgram-configuration.example.json build-system/ghostgram-configuration.json
   ```

3. Укажите собственные `api_id` и `api_hash` из [my.telegram.org](https://my.telegram.org), `team_id` и уникальный `bundle_id` своей учётной записи Apple.
4. Для IPA поместите сертификат `.p12` с пустым паролем и подходящие provisioning profiles приложения и расширений в `build-system/ghostgram-codesigning/certs` и `build-system/ghostgram-codesigning/profiles` соответственно. Эти файлы исключены из Git.
5. Для встроенного VLESS-прокси предварительно соберите Xray Core (потребуются Go 1.26+ и инструменты Xcode).

   ```sh
   Ghostgram/Features/Vless/Core/build-core.sh
   ```

6. Выполните сборку IPA с номером сборки.

   ```sh
   build-system/GGBuildRelease.sh 1
   ```

   Результат исходного скрипта сборки — `build-output/ipa/Ghostgram.ipa`, с названием ShadowGram внутри приложения. Для установочного подписывания сертификат и профиль должны соответствовать способу распространения.

Для сборки под симулятор предусмотрена команда `build-system/GGBuild.sh`. Подробности подписывания и сборки описаны в [документации исходного проекта](README.md#building).

## Проверка

```sh
python3 Ghostgram/Strings/check.py
python3 -m unittest discover -s Ghostgram/Strings/tests -v
```

Полноценная проверка клиента и его функций требует сборки и запуска на iOS.
