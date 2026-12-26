# kerneliols-updates — канал обновлений KernelOS

Этот репозиторий — сервер обновлений для **KernelOS** (Kernelli OS), пока у
проекта нет собственного сайта. Установленная система проверяет файл
`manifest.json` в корне ветки `main`:

```
https://raw.githubusercontent.com/lakky-os/kerneliols-updates/main/manifest.json
```

## Как это работает

1. «Обновление KernelOS» в Настройках (или `kos-updater --check` в фоне) читает `manifest.json`.
2. Сравнивает `version` манифеста с версией системы (`/etc/kernelli/version`).
3. Если есть новая версия — показывает заметки (`notes`) и скачивает пакет
   `tar.zst` по ссылке `url` (GitHub Releases).
4. Проверяет SHA-256 и распаковывает пакет в корень ФС. ISO-образ скачивать не нужно.

## Формат манифеста

```json
{
  "channel": "stable",
  "version": "1.6.2",
  "date": "2026-12-26",
  "notes": "Что нового...",
  "min_version": "",
  "url": "https://github.com/lakky-os/kerneliols-updates/releases/download/v1.6.2/kerneliols-update-1.6.2.tar.zst",
  "sha256": "..."
}
```

## Содержимое репозитория

| Файл | Назначение |
|---|---|
| `manifest.json` | текущее обновление для kos-updater |
| Releases → тег `v1.6.2` | пакет обновления + полный ISO-образ + исходники |

## Ссылки

- Исходники KernelOS: https://github.com/lakky-os/kerneliols
- Ошибки/предложения: https://github.com/lakky-os/kerneliols-updates/issues
