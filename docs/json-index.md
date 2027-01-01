# Свой источник: JSON-индекс

Один файл по HTTPS. Подключается в «Настройки → Каталог → Добавить источник», тип «JSON-индекс». Если задан ключ, он уходит в заголовке `Authorization: Bearer <ключ>`.

```json
{
  "format": 1,
  "name": "Моды нашего сервера",
  "projects": [
    {
      "id": "server-tweaks",
      "title": "Server Tweaks",
      "type": "mod",
      "summary": "Настройки для нашего сервера",
      "author": "admin",
      "page": "https://example.org/server-tweaks",
      "icon": "images/server-tweaks.png",
      "description": "## Что внутри\n\nТекст в **Markdown**, картинки тоже можно.",
      "gallery": ["images/screen-1.png"],
      "categories": ["utility"],
      "versions": [
        {
          "id": "1.2.0-fabric",
          "number": "1.2.0",
          "name": "1.2.0 для Fabric",
          "channel": "release",
          "date": "2026-12-01",
          "game_versions": ["1.21.1"],
          "loaders": ["fabric"],
          "changelog": "Исправлен вход на сервер",
          "file": {
            "url": "files/server-tweaks-1.2.0.jar",
            "name": "server-tweaks-1.2.0.jar",
            "size": 48211,
            "sha512": "…"
          },
          "dependencies": [
            { "project": "server-lib", "kind": "required" }
          ]
        }
      ]
    }
  ]
}
```

| Поле | Обязательно | Значение |
| --- | --- | --- |
| `format` | да | `1` |
| `projects[].type` | да | `mod`, `modpack`, `resourcepack`, `shader`, `datapack` |
| `projects[].icon` | нет | PNG, JPEG, WebP или GIF, полный адрес или путь относительно индекса |
| `projects[].description` | нет | полное описание, Markdown или простой HTML |
| `projects[].gallery` | нет | список картинок для вкладки «Галерея» |
| `versions[].channel` | нет | `release` (по умолчанию), `beta`, `alpha` |
| `versions[].date` | нет | `ГГГГ-ММ-ДД`, по нему сортируются версии |
| `versions[].loaders` | для модов и сборок | `fabric`, `neoforge`, `forge` |
| `file.url` | да | полный адрес или путь относительно индекса |
| `file.sha1`, `sha256`, `sha512` | хотя бы одно | без суммы файл не установится |
| `dependencies[].kind` | да | `required`, `optional`, `incompatible`, `embedded` |

Индекс сам задаёт и файлы, и суммы, поэтому сумма защищает от ошибок загрузки, но не от владельца источника. Подключайте только те источники, которым доверяете.
