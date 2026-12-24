# HTTP-запросы

`http` — это `client.http()`, запросы GET, POST, PUT, PATCH и DELETE; `send` возвращается сразу, а колбэк позже выполняется в клиентском потоке. Скрипт может обращаться только к адресам из `@file:AllowHttp` и не загрузится, пока пользователь их не разрешит. Всё на этой странице — API 11.

```kotlin
@file:AllowHttp("https://api.example.com/v1/")

name("Score uploader")

on<AttackEvent> { e ->
    http.post("https://api.example.com/v1/hits")
        .header("Authorization", "Bearer " + storage.get("token", ""))
        .body(json {
            put("player", user.username())
            put("target", e.target().name())
            put("tags", listOf("pvp", "test"))
        })
        .send { r ->
            if (r.ok()) log.info("сохранено как " + r.json().asObject().getString("id", "?"))
            else log.warn(r.error() ?: "статус " + r.status())
        }
}
```

## Объявление адресов

| Метод | Тип | Описание |
|---|---|---|
| `@file:AllowHttp(vararg urls)` | annotation | адреса, к которым скрипт может обращаться, выше всего кода (API 11) |

Каждый адрес — обычный строковый литерал из печатного ASCII: `http://` или `https://`, хост, порт и путь по желанию, без query, фрагмента и имени пользователя.
Запрос подходит под адрес, когда схема, хост и порт совпадают, а его путь начинается с пути адреса на границе `/`: `https://a.com/v1` пускает `/v1` и `/v1/x`, но не `/v1x`.
Путь с сегментом `.` или `..` (в том числе закодированным, с пробелами вокруг или с `;` после), пустым сегментом (`//`), закодированным `/` или `\` или управляющим символом не подходит ни под один адрес.

| Правило | Значение |
|---|---|
| адресов на скрипт | 16 |
| символов в адресе | 512 |
| несколько строк `@file:AllowHttp` | можно, списки объединяются |
| константа, шаблон или raw-строка вместо литерала | скрипт не загрузится, ошибка с номером строки |
| не-ASCII или невидимые символы в адресе | скрипт не загрузится |
| псевдоним через `import … as` или `@file:AllowHttp`, который клиент не смог прочитать | скрипт не загрузится, ошибка с подсказкой |

## Разрешение

| Момент | Что происходит |
|---|---|
| первая загрузка со списком адресов | скрипт не запускается, на карточке «Ждёт разрешения на HTTP», уведомление просит открыть меню |
| следующее открытие меню | окно со списком адресов и кнопками «Разрешить» и «Отклонить» |
| «Разрешить» | скрипт загружается, ответ запоминается |
| «Отклонить» или крестик окна | скрипт остаётся незагруженным со статусом «HTTP отклонён» и кнопкой «Спросить снова» |
| список адресов изменился | запомненный ответ больше не действует, окно появляется снова |

Скрипт без `@file:AllowHttp` загружается как раньше, а любой вызов `http` бросает исключение.

## Отправка запроса

| Метод | Тип | Описание |
|---|---|---|
| `http.get(url)` | `HttpRequest` | новый GET-запрос (API 11) (бросает `ScriptException`, если адрес не объявлен) |
| `http.post(url)` | `HttpRequest` | новый POST-запрос (API 11) (бросает `ScriptException`, если адрес не объявлен) |
| `http.put(url)` | `HttpRequest` | новый PUT-запрос (API 11) (бросает `ScriptException`, если адрес не объявлен) |
| `http.patch(url)` | `HttpRequest` | новый PATCH-запрос (API 11) (бросает `ScriptException`, если адрес не объявлен) |
| `http.delete(url)` | `HttpRequest` | новый DELETE-запрос (API 11) (бросает `ScriptException`, если адрес не объявлен) |
| `request.header(name, value)` | `HttpRequest` | задаёт заголовок, заменяя одноимённый (API 11) (бросает `ScriptException` для запрещённого заголовка, null или не-ASCII значения) |
| `request.body(text)` | `HttpRequest` | тело в UTF-8 с типом `application/json` (API 11) (бросает `ScriptException` на GET или больше 256 КиБ) |
| `request.body(text, contentType)` | `HttpRequest` | тело в UTF-8 с твоим типом (API 11) (бросает `ScriptException` на GET или больше 256 КиБ) |
| `request.body(bytes)` | `HttpRequest` | байты с типом `application/json` (API 11) (бросает `ScriptException` на GET или больше 256 КиБ) |
| `request.body(bytes, contentType)` | `HttpRequest` | байты с твоим типом (API 11) (бросает `ScriptException` на GET или больше 256 КиБ) |
| `request.body(json)` | `HttpRequest` | `JsonValue` компактным JSON (API 11) (бросает `ScriptException` на GET или больше 256 КиБ) |
| `request.send(callback)` | `Task` | запускает запрос, колбэк получает `HttpResponse` (API 11) (бросает `ScriptStateException`, пока скрипт выключен) (бросает `ScriptException`, когда в пути уже 4 или больше 20 в секунду) |

`send` можно вызвать на том же билдере ещё раз — уйдёт такой же запрос. `Content-Type` из `header` или `body` заменяет `application/json` по умолчанию; уходит последний заданный.
`task.cancel()` отменяет запрос и его колбэк; выключение или выгрузка скрипта отменяют все его запросы в пути.
301 или 302 превращает POST в GET, 303 превращает любой метод в GET, 307 и 308 сохраняют метод и тело. `Authorization` сбрасывается, когда перенаправление меняет схему, хост или порт; `Location` с именем пользователя отклоняется.

| Запрещённый заголовок | Почему |
|---|---|
| `Cookie` | без cookie-сессий |
| `Host` | увёл бы на другой сайт по тому же адресу |
| `Proxy-*` | учётные данные прокси |
| `Content-Length`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `Upgrade`, `Expect`, `TE`, `Trailer` | их ставит сам клиент |

## Ответ

| Метод | Тип | Описание |
|---|---|---|
| `response.ok()` | `boolean` | true для статуса `200..299` без ошибки (API 11) |
| `response.status()` | `int` | HTTP-статус, 0 если ответа не было (API 11) |
| `response.error()` | `String?` | почему запрос не удался, null если ответ пришёл (API 11) |
| `response.url()` | `String` | итоговый адрес после перенаправлений (API 11) |
| `response.text()` | `String` | тело в кодировке из `charset` у `Content-Type`, иначе UTF-8 (API 11) |
| `response.bytes()` | `byte[]` | тело как есть, пустое при ошибке (API 11) |
| `response.json()` | `JsonValue` | `text()`, разобранный как JSON (API 11) (бросает `ScriptException`, если это не JSON) |
| `response.header(name)` | `String?` | первое значение заголовка, без учёта регистра (API 11) |
| `response.headers()` | `Map<String, List<String>>` | все заголовки, ключи без учёта регистра (API 11) |

404 или 500 — не ошибка: `error()` равен null, `ok()` — false, тело на месте. `error()` заполняется при таймауте, отказе в соединении, неизвестном хосте, запрещённом адресе, перенаправлении на необъявленный адрес, больше 5 перенаправлений или теле больше 10 МиБ.

## JSON

| Метод | Тип | Описание |
|---|---|---|
| `json.parse(text)` | `JsonValue` | строгий разбор JSON (API 11) (бросает `ScriptException` на невалидном JSON) |
| `json.of(value)` | `JsonValue` | строка, число, boolean, null, map, list, массив или `JsonValue` (API 11) (бросает `ScriptException` для других типов) |
| `json.newObject()` | `JsonObject` | пустой объект (API 11) |
| `json.newArray()` | `JsonArray` | пустой массив (API 11) |
| `json { put("key", value) }` | `JsonObject` | собирает объект, `this` — новый `JsonObject` (API 11) |
| `value.isNull()` / `isObject()` / `isArray()` / `isString()` / `isNumber()` / `isBoolean()` | `boolean` | вид значения (API 11) |
| `value.asObject()` / `asArray()` | `JsonObject` / `JsonArray` | то же значение как контейнер (API 11) (бросает `ScriptException` для другого вида) |
| `value.asString()` / `asInt()` / `asLong()` / `asDouble()` / `asBoolean()` | `String` / `int` / `long` / `double` / `boolean` | примитив (API 11) (бросает `ScriptException` для другого вида) |
| `value.toString()` | `String` | компактный JSON-текст (API 11) |
| `obj.size()` | `int` | число ключей (API 11) |
| `obj.has(key)` | `boolean` | true, если ключ есть, и для JSON null тоже (API 11) |
| `obj.keys()` | `Set<String>` | ключи в порядке добавления, копия (API 11) |
| `obj.get(key)` | `JsonValue?` | значение, null если ключа нет (API 11) |
| `obj.getString(key, fallback)` | `String` | строка, `fallback` если ключа нет или вид другой (API 11) |
| `obj.getInt(key, fallback)` | `int` | число без дробной части, зажатое в `int` (API 11) |
| `obj.getLong(key, fallback)` | `long` | число без дробной части (API 11) |
| `obj.getDouble(key, fallback)` | `double` | число (API 11) |
| `obj.getBoolean(key, fallback)` | `boolean` | boolean, `fallback` если ключа нет или вид другой (API 11) |
| `obj.getObject(key)` | `JsonObject?` | вложенный объект, null если ключа нет или вид другой (API 11) |
| `obj.getArray(key)` | `JsonArray?` | вложенный массив, null если ключа нет или вид другой (API 11) |
| `obj.put(key, value)` | `JsonObject` | задаёт ключ, значения как у `json.of`, возвращает объект (API 11) |
| `obj.remove(key)` | `JsonObject` | удаляет ключ, возвращает объект (API 11) |
| `array.size()` | `int` | число элементов (API 11) |
| `array.get(index)` | `JsonValue` | элемент (API 11) (бросает `ScriptException` вне `0..size-1`) |
| `array.getString(index, fallback)` … `getBoolean(index, fallback)` | как у `obj` | те же типизированные чтения по индексу, `fallback` вне диапазона (API 11) |
| `array.getObject(index)` / `getArray(index)` | `JsonObject?` / `JsonArray?` | вложенный контейнер, null вне диапазона или для другого вида (API 11) |
| `array.add(value)` | `JsonArray` | добавляет в конец, значения как у `json.of`, возвращает массив (API 11) |
| `array.remove(index)` | `JsonArray` | удаляет элемент (API 11) (бросает `ScriptException` вне `0..size-1`) |

`JsonArray` — это `Iterable<JsonValue>`, так что `for (v in array)` работает. Объекты и массивы, прочитанные из разобранного значения, — живые: `put` и `add` меняют дерево, из которого они взяты.
`put` и `add` сохраняют копию `JsonValue`, поэтому положить объект в самого себя безопасно; одна копия — не больше 1 000 000 значений. `NaN` и бесконечности отклоняются, а объект или массив не может лежать глубже 255 уровней: такой JSON не разбирается, не конвертируется, не копируется и не собирается через `getObject`/`getArray`.

## Лимиты

| Лимит | Значение |
|---|---|
| запросов в пути на скрипт | 4 |
| запусков запросов в секунду на скрипт | 20 |
| весь запрос вместе с перенаправлениями и телом | 30 с |
| тело запроса | 256 КиБ |
| тело ответа | 10 МиБ |
| перенаправлений | 5, каждое на объявленный адрес |

## Адреса, до которых запрос не дойдёт

| Адрес | Описание |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | локальная сеть |
| `100.64.0.0/10` | NAT провайдера, Tailscale |
| `198.18.0.0/15`, `0.0.0.0/8` | тестовые сети и «эта сеть» |
| `169.254.0.0/16`, `fe80::/10` | link-local |
| `fc00::/7` | частный IPv6 |
| `64:ff9b::/96`, `2002::/16`, `::ffff:0:0:0/96`, `::/96` | IPv6 с одним из адресов выше внутри |
| `127.0.0.0/8`, `::1` | этот компьютер, только если хост в адресе буквально `localhost`, `127.x.x.x` или `[::1]` |

Проверка идёт по каждому адресу, в который резолвится хост, и перед каждым перенаправлением тоже, поэтому публичное имя, указывающее в локальную сеть, отклоняется с заполненным `error()`.
