1. Аутентификация
  + [Кастомная модель пользователя](#userModel)
  + [DRF JWT AUTH](#api_auth)
2. Манга
  + [Manga Api](#mangaApi)

##### <a name="userModel"></a> Кастомная модель пользователя
Модель пользователя находиться по данному пути root/backend/core, Кастомная модель нужна так как не удается использовать стандартную модель django, так как появляются проблемы с созданием пользователя. В данной модели авторизация происходит по логину и паролю как и в стандартной модели, если очень сильно захочется можно переопределить аутентификацию по почте, заменив ``` USERNAME_FIELD = 'username' ``` на ```USERNAME_FIELD = 'email' ```. Созданием пользователя занимается скрипт managers.py

##### <a name="api_auth"></a> DRF JWT AUTH
Auth api endpoints 

| Meaning| URL | Method |
| ------ | ------ | ------ |
| Создание пользователя| /api/v1/create/ | POST |
| Информация о пользователе| /api/v1/userinfo/ | GET|
| Получение токена | /api/v1/token/ | POST | POST |
| Обновление токена| /api/v1/token/refresh/ | POST |
| Проверка токена| /api/v1/token/check | POST |

###### Создание пользователя
request:
```
{
    "username": "",
    "email": "",
    "password": "",
    "user_image": null
}
```
answer:
```
{
    "id": 2,
    "username": "test",
    "email": "test@test.ru",
    "user_image": null
}
```

###### Информация о пользователе
request:
```
headers:
{
   "Authorization": "Bearer access_token"
}
```
answer:
```
{
    "id": 1,
    "username": "mar4elkin",
    "email": "",
    "user_image": null
}
```

###### Получение токена
request:
```
{
    "username": "",
    "password": ""
}
```
answer:
```
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTU4NDUyNTM0NSwianRpIjoiMDU0YzA5MTcwMGQ5NDRlYTk4MGUzNjE5YWRjNGQyMDAiLCJ1c2VyX2lkIjoxfQ.XRUhQumbUbcyZ-6D1uOGjIvPtCMeo7rhM8sX2b4JrAE",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTg0NDQxNjQ1LCJqdGkiOiI0OWViZWUxNjE4MTk0MWU4Yjg3MjE5MmE5NWRkNTY3NiIsInVzZXJfaWQiOjF9.iMSvnMcUNkfTeygW_sF-XzMTmaf30cSnlYkSR1hR1-s"
}
```

###### Обновление токена
request:
```
{
    "refresh": ""
}
```
answer:
```
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTg0NDQxODM0LCJqdGkiOiI2NmM3MzAxYWIwOGI0NjIxYTY3MTk0MWEyM2IyOGRjZSIsInVzZXJfaWQiOjF9.vc3Wdlcc3ZC_4nsag_IBSUQxwosUVqfoeDh1WbJ45yA"
}
```

###### Проверка токена
request:
```
{
    "token": ""
}
```

Если токен в порядке то ответ должен выглядеть так: 
```
{}
```

Иначе:
```
{
    "detail": "Token is invalid or expired",
    "code": "token_not_valid"
}
```

###### Немного о refresh token'e
Refresh token или токен обновления используется для обеспечения безопасности для данных пользователя срок хранения токенов можно настроить в файле с настройкой django 
```
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': datetime.timedelta(minutes=45),
    'REFRESH_TOKEN_LIFETIME': datetime.timedelta(days=1),
    ...
}
```

##### <a name="mangaApi"></a> Manga Api
Manga api endpoints 

| Meaning| URL | Method |
| ------ | ------ | ------ |
| Манга | /api/v1/manga/ | GET, POST |
| Главы | /api/v1/chapter/ | GET, POST |
| Страницы | /api/v1/page/ | GET, POST |
| Теги | /api/v1/token/tag/ | GET, POST |
| Новости | /api/v1/token/news| GET |
  
###### Манга 
GET request:

answer:
```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "Komi-san wa Komyushou Desu. (У Коми-сан проблемы с общением)",
            "description": "Коми-сан настолько красива и очаровательна, что никто не может отвести от неё взгляд. Почти вся школа считает её холодной красавицей, но Тадано Шигео знает правду: на самом деле Коми-сан испытывает большие неудобства при общении с людьми. Коми-сан желает избавиться от этой плохой привычки, а Тадано-кун поможет ей в этом.",
            "preview_image_url": "http://192.168.88.35:8000/media/manga/1452851523_03_HCK8uHT.jpg",
            "tags": [
                1
            ],
            "year_of_publish": "2020-03-17T02:22:00Z",
            "updated": "2020-03-17T14:22:00Z",
            "chapter_set": [
                {
                    "id": 1,
                    "title": "1-1",
                    "manga": 1,
                    "updated": "2020-03-17T13:25:07.167630Z",
                    "page_set": [
                        {
                            "id": 1,
                            "number": 1,
                            "image": "/media/manga/1452851523_03_Vyka4Ga.jpg",
                            "chapter": 1
                        }
                    ]
                }
            ]
        }
    ]
}
```
POST request:
```
{
    "title": "",
    "description": "",
    "preview_image_url": null,
    "tags": [],
    "year_of_publish": null,
    "updated": null
}
```
###### Главы
GET request:

answer:
```
{
    "id": 1,
    "title": "1-1",
    "manga": 1,
    "updated": "2020-03-17T13:25:07.167630Z",
    "page_set": [
        {
            "id": 1,
            "number": 1,
            "image": "/media/manga/1452851523_03_Vyka4Ga.jpg",
            "chapter": 1
        }
    ]
}
```
POST request:
```
{
    "title": "",
    "manga": null
}
```
###### Страницы
GET request:

answer:
```
{
    "id": 1,
    "number": 1,
    "image": "http://192.168.88.35:8000/media/manga/1452851523_03_Vyka4Ga.jpg",
    "chapter": 1
}
```
POST request:
```
{
    "number": null,
    "image": null,
    "chapter": null
}
```
###### Теги
GET request:

answer:
```
{
    "id": 1,
    "title": "мистика"
}
```
POST request:
```
{
    "title": ""
}
```
###### Новости 
GET request:

answer:
```
{
    "id": 1,
    "title": "test",
    "image": "http://192.168.88.35:8000/media/news/250px-Slavya_math.jpg",
    "body": "<p>sadasdfdgdf</p>\r\n<p>g</p>\r\n<p>df</p>\r\n<p>g</p>\r\n<p>df</p>\r\n<p>g</p>\r\n<p>df</p>\r\n<p>g</p>\r\n<p>d</p>\r\n<p>&nbsp;</p>",
    "updated": "2020-03-17T13:28:56.114178Z"
}
```