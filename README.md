# Yatube API

Учебный API для публикаций, групп, комментариев и подписок на авторов. Гости могут читать публикации и комментарии. Вошедшие пользователи создают записи, управляют своим контентом и подписываются на авторов.

## Локальный запуск

Проект проверен на Python 3.10, Django 3.2.16 и Django REST Framework 3.12.4. Для локального запуска используется SQLite, для JWT — Djoser и Simple JWT.

Выполняйте команды PowerShell из корня проекта, где лежат `requirements.txt` и `pytest.ini`. [Репозиторий проекта](https://github.com/TheDeffect69/prakback) · [Исходная учебная заготовка](https://github.com/yandex-praktikum/api-final-yatube-ad)

```powershell
git clone https://github.com/TheDeffect69/prakback.git
Set-Location prakback
py -3.10 -m venv .venv
$python = (Resolve-Path '.\.venv\Scripts\python.exe').Path
& $python -m pip install -r requirements.txt
& $python yatube_api/manage.py migrate
& $python yatube_api/manage.py createsuperuser
& $python yatube_api/manage.py runserver 127.0.0.1:8000
```

Если Python 3.10 установлен отдельно от Windows Launcher, вызовите его по полному пути с аргументами `-m venv .venv`. В новом окне PowerShell заново задайте `$python`.

Создайте обычных пользователей, например `anna` и `boris`, и добавьте группу. Полный контракт запросов описан в Redoc и в исходном YAML. [Админка Django](http://127.0.0.1:8000/admin/) · [Redoc](http://127.0.0.1:8000/redoc/) · [Спецификация](yatube_api/static/redoc.yaml)

## Вход через JWT

Отправьте `username` и `password` в `POST /api/v1/jwt/create/`. Ответ со статусом `200` содержит `access` и `refresh`. Передавайте `Authorization: Bearer <access>` при записи и при обращении к подпискам.

Чтобы получить новый `access`, отправьте `{"refresh":"<refresh>"}` в `POST /api/v1/jwt/refresh/`. Чтобы проверить токен, отправьте `{"token":"<access или refresh>"}` в `POST /api/v1/jwt/verify/`. Успешная проверка возвращает `200` и `{}`.

## Примеры запросов

| Запрос | Результат |
|---|---|
| `GET /api/v1/groups/` | `200`, список групп |
| `GET /api/v1/posts/` | `200`, массив постов от новых к старым |
| `GET /api/v1/posts/?limit=1&offset=1` | `200`, объект с `count`, `next`, `previous` и `results` |
| `POST /api/v1/posts/` с `{"text":"Мой первый пост"}` | `201`, пост с логином автора и датой публикации |
| `POST /api/v1/posts/{post_id}/comments/` с `{"text":"Спасибо за пост!"}` | `201`, комментарий с логином автора и ID поста |
| `POST /api/v1/follow/` с `{"following":"boris"}` от имени Анны | `201`, `{"user":"anna","following":"boris"}` |
| `GET /api/v1/follow/?search=bor` | `200`, подписки владельца токена на авторов с подходящим логином |
| `POST /api/v1/follow/` с `{"following":"anna"}` от имени Анны | `400`, ошибка самоподписки в поле `following` |
| `GET /api/v1/follow/` без JWT | `401`, требуются учётные данные |

Пример чтения без токена, входа и создания записи через PowerShell.

```powershell
$api = 'http://127.0.0.1:8000/api/v1'
Invoke-RestMethod -Uri "$api/posts/"
$credentials = Get-Credential -UserName 'anna' -Message 'Введите пароль Yatube'
$body = @{
    username = $credentials.UserName
    password = $credentials.GetNetworkCredential().Password
}
$tokens = Invoke-RestMethod -Method Post -Uri "$api/jwt/create/" -Body $body
$auth = @{Authorization = "Bearer $($tokens.access)"}
$post = Invoke-RestMethod -Method Post -Uri "$api/posts/" -Headers $auth -Body @{text='Мой первый пост'}
$comments = "$api/posts/$($post.id)/comments/"
Invoke-RestMethod -Method Post -Uri $comments -Headers $auth -Body @{text='Спасибо за пост!'}
```

Группа задаётся числовым ID. Изображение передаётся как файл в поле `image` запроса `multipart/form-data`. Оба поля необязательны.

## Тесты

Из корня проекта запустите `& $python -m pytest`. Pytest создаст отдельную тестовую базу.

Коллекцию запросов можно импортировать в Postman или запустить через Newman. Скрипт `set_up_data.sh` очищает базу, поэтому запустите его через Git Bash в каталоге `postman_collection` **временной копии приложения** с собственной SQLite. Поднимите сервер копии на `127.0.0.1:8000` и выполните все запросы подряд. [Коллекция Postman](postman_collection/API_for_yatube.postman_collection.json) · [Подготовка данных](postman_collection/README.md)
