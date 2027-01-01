# Шаблоны входа

Каждый способ входа это файл `auth-templates/<id>.json` в папке данных. Их можно править в «Настройки → Вход». Готовый пример: [ely-by.json](../crates/core/src/assets/ely-by.json).

| Поле | Значение |
| --- | --- |
| `id` | имя файла, латиница |
| `name` | название в интерфейсе |
| `kind` | `yggdrasil` или `oauth` |
| `api_url` | адрес Yggdrasil API. Без протокола подставляется `https://`. Для `oauth` тоже обязателен: по нему игра проверяет сессию |
| `register_url` | страница регистрации, необязательно |
| `otp` | двухфакторный вход, необязательно |
| `oauth` | вход через браузер. Для `yggdrasil` необязателен: тогда лаунчер откроет браузер, а пароль оставит запасным |

## Двухфакторный вход

```json
"otp": { "mode": "password_suffix", "separator": ":", "error_contains": ["two factor auth"] }
```

- `mode`: `none`, `password_suffix` (код дописывается к паролю) или `field` (код уходит отдельным полем, имя задаёт `field`).
- `error_contains`: текст ошибки сервера, по которому понятно, что нужен код.

## OAuth 2.0

```json
{
  "id": "my-oauth", "name": "Мой сервер", "kind": "oauth",
  "api_url": "https://example.org/api/yggdrasil",
  "oauth": {
    "authorize_url": "https://example.org/oauth/authorize",
    "token_url": "https://example.org/oauth/token",
    "client_id": "…", "scope": "…",
    "profile_url": "https://example.org/oauth/profile",
    "uuid_field": "uuid", "name_field": "username",
    "pkce": "s256", "redirect_port": 0, "redirect_path": "/callback"
  }
}
```

- Ответ браузера принимается на `http://127.0.0.1:<порт><redirect_path>`. `redirect_port: 0` берёт свободный порт. Если провайдер требует точный адрес, задайте порт.
- `state` проверяется всегда. `pkce: "none"` ставьте, только если провайдер PKCE не поддерживает.
- `prompt` необязателен. `select_account` просит показать выбор аккаунта.
- `uuid_field` и `name_field` могут быть вложенными: `data.uuid`.
- `client_secret` в шаблоне запрещён, такой файл не загрузится. Если провайдер требует секрет, укажите в `token_url` свой backend.

### Backend для client_secret

Принимает `POST application/x-www-form-urlencoded` с полями `grant_type`, `client_id`, `code`, `redirect_uri`, `code_verifier` или `refresh_token`, `scope`. Добавляет `client_secret`, пересылает провайдеру и возвращает его JSON без изменений. Проверяйте на backend, что `client_id` и `redirect_uri` ваши.

## Ely.by

У шаблона `ely-by` браузерный вход встроен, блок `oauth` писать не нужно. Достаточно Client ID приложения типа Desktop application с https://account.ely.by/dev. Для такого приложения Ely.by требует PKCE, секрет не выдаёт и принимает `http://127.0.0.1` с любым портом. Приложение типа Website не подойдёт: оно требует секрет.
