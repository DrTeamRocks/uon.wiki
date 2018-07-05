Несколько слов о миграции с 1.7 (и ниже) на 1.8 (и выше) версии библиотеки PHP U-On.

В версии 1.8 был произведён рефакторинг кода, добавленно множество разных полезный функций, а так же выполнена миграция на концепцию Dependency Injection.

* Добавлен класс `Config` (от него зависит класс `API` и все endpoint'ы) через который можно указывать параметры:
  * _token_ - Ваш персональный токен для работы с API U-On
  * _timeout_ - Время ожидание ответа от сервера
  * _allow_redirects_ - Разрешить переадресацию запроса
  * _http_errors_ - false - отображать коды ошибок, true - тригерить эксшепшены
  * _decode_content_ - Декодировать контент
  * _verify_ - Проивзодить верификацию данных
  * _cookies_ - Принимать кукисы
  * _tries_ - Максимальное количество попыток, которое необходимо предпринять чтобы избежать ошибки 429
  * _seconds_ - Количестве секунд (может быть float или intefer) которое нужно ожидать между попытками для 429й
* Теперь не нужно нужно указывать глобальную переменную `UON_TOKEN`, поддержка данной глобальной переменной была полностью удалена из библиотеки, поэтому теперь необходимо указывать ваш `token` через соотвествующий параметер класса `Config`.
```php
$config = new Config();
$config->set('token', 'your-oun-token');
```
* Добавлен класс `API` через который динамически инициализируются необходимые классы и работают методы
```php
$config = new Config();
$config->set('token', 'your-oun-token');
$uon = new API(config);
```

## Неймспэйсы классов

Было:

```
\UON\Classname
```

Стало:

```
\UON\Endpoint\Classname
```

**Что делать:**

В верхней чести скрипта, где подключаются классы заменить `\UON` на `\UON\Endpoint`, но лучше всего использовать класс `API`, вызывая соотвествующие методы.

```php
$config = new Config();
$config->set('token', 'your-oun-token');
$uon = new API(config);
// Для работы с пользователями
$uon->users->get(1);
$uon->users->search('some keys');
$uon->users->getEmail('user@mail.com');
// Для работы с лидами
$uon->leads->get(1);
$uon->leads->getDate('2000-01-01', '2000-01-02');
// Для работы с заявками
$uon->requests->get(1);
$uon->requests->create($request_details);
$uon->requests->createTourist($tourist_details);
$uon->requests->getDate('2000-01-01', '2000-01-02');
// и так далее, полный список классов и их методов, а так же описание каждого метода тут:
// https://github.com/DrTeamRocks/uon/blob/master/README.API.md
```

## Возвращаемый массив

Было:

```php
array(
   'status' => 'status-code',
   'message' => array(
      'some', 'data', 'from', 'uon'
   )
)
```

Стало:

```php
array(
   'code' => 'status-code',
   'reason' => 'description-of-status-code'
   'message' => array(
      'some', 'data', 'from', 'uon'
   )
)
```

**Что делать:**

Заменить `status` на `code` в обработчике ответа.