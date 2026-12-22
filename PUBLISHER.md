# Инструкция издателя

## Что публикуется

В публичный репозиторий `Mogeosh/intelligence-releases` попадают только:

- `apk/intelligence-<versionName>-<versionCode>.apk` (подписанный release APK);
- `channels/stable.json`, `channels/beta.json`, `channels/dev.json` (подписанные манифесты schema 2);
- `releases/v<versionName>.md` (заметки о версии);
- `README.md`, `index.html`, `USER_GUIDE.md`, `SECURITY.md`, `PUBLISHER.md`.

Исходники основного проекта, ключи, пароли, keystore, внутренняя документация и отчёты не публикуются.

## Секреты издателя (вне git)

`~/.hermes/secrets/intelligence/`:

- `intelligence-release.p12` — keystore подписи APK;
- `signing-env.sh` — `INTELLIGENCE_KEYSTORE`, `INTELLIGENCE_KEYSTORE_PASSWORD`,
  `INTELLIGENCE_KEY_ALIAS`, `INTELLIGENCE_KEY_PASSWORD`;
- `update-signing-key.pem` — приватный ключ издателя манифестов (ECDSA P-256);
- `update-signing-public.der`, `release-signing-cert.pem` — публичные части.

Скрипты не печатают значения секретов и не сохраняют их в репозиторий. В CI допускается хранение
этих же значений только в защищённых secrets окружения `release`.

## Одна команда

```bash
export JAVA_HOME=<JDK 17>
export ANDROID_HOME=<Android SDK 35>
tools/release/release.sh --channel dev --allow-dirty          # локальный staging и проверки
tools/release/release.sh --channel stable --publish --confirm-publication
```

Пайплайн: проверка git-состояния → lint и unit-тесты (Gradle, host, provenance, server, manifest,
pairing) → `assembleRelease` → `apksigner`/`aapt2` (package, version, minSdk, сертификат) →
changelog (первый раздел `CHANGELOG.md` нужной версии или `--changelog-file`) → подписанный манифест
schema 2 → проверка staged-комплекта → при `--publish --confirm-publication`: публикация APK/заметок
и документации первым коммитом, GitHub Release, затем коммит манифеста канала последним → проверка
опубликованных файлов по HTTPS → отчёт `reports/release-<version>-<code>.md`.

### Первая публикация и Pages

Публичный репозиторий `Mogeosh/intelligence-releases` и GitHub Pages (ветка `main`, каталог `/`)
созданы после подтверждения владельца. При создании нового репозитория с нуля достаточно повторить:

1. `gh auth login` с правом создания репозиториев (аккаунт издателя, не пользователя).
2. Убедитесь, что ключи и сертификат совпадают с `UpdateKeys.java` (пайплайн проверяет сертификат APK).
3. `tools/release/release.sh --channel <beta|dev|stable> --publish --confirm-publication` создаст
   публичный репозиторий (если его ещё нет), запушит `main`, создаст GitHub Release и манифест.
4. В настройках репозитория включите GitHub Pages: ветка `main`, каталог `/ (root)`.
   Файл `.nojekyll` уже входит в публичный комплект.
   После этого проверьте Pages и raw:
   `https://mogeosh.github.io/intelligence-releases/channels/<канал>.json`
   и `https://raw.githubusercontent.com/Mogeosh/intelligence-releases/main/channels/<канал>.json`.

Канал без манифеста (`channels/stable.json` до первой проверенной стабильной публикации) —
нормальное информационное состояние: приложение показывает «Канал не опубликован», а не ошибку.

## Каналы

- `stable` — только стабильные версии; `--publish` требует `--confirm-publication`.
- `beta` — предварительно проверенные версии.
- `dev` — экспериментальные сборки.
- Повторная публикация того же или меньшего `versionCode` в канал запрещена (проверяется до записи).
- Пользователь сохраняет выбранный канал; новые установки начинают со `stable`.

## Откат

Манифест назад не откатывается (запрет downgrade). Чтобы исправить релиз, выпустите версию с
большим `versionCode`. Если APK повреждён, замените его файл и перепубликуйте манифест с новым
`versionCode`; не редактируйте подписанный JSON вручную.
