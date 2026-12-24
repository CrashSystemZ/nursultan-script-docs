# HTTP requests

`http` is `client.http()` and sends GET, POST, PUT, PATCH and DELETE requests; `send` returns at once and the callback runs later on the client thread. A script may only reach the addresses it lists in `@file:AllowHttp`, and it does not load until the user allows them. Everything on this page is API 11.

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
            if (r.ok()) log.info("saved as " + r.json().asObject().getString("id", "?"))
            else log.warn(r.error() ?: "status " + r.status())
        }
}
```

## Declaring addresses

| Method | Type | Description |
|---|---|---|
| `@file:AllowHttp(vararg urls)` | annotation | addresses the script may reach, above all other code (API 11) |

Each url is a plain string literal of printable ASCII: `http://` or `https://`, a host, an optional port and path, no query, no fragment, no user name.
A request matches a url when scheme, host and port are equal and its path starts with the url's path at a `/` boundary: `https://a.com/v1` allows `/v1` and `/v1/x`, not `/v1x`.
A path with a `.` or `..` segment (also percent-encoded, padded with spaces or followed by `;`), an empty segment (`//`), an encoded `/` or `\` or a control character matches no url.

| Rule | Value |
|---|---|
| urls per script | 16 |
| characters per url | 512 |
| several `@file:AllowHttp` lines | allowed, the lists are joined |
| a constant, template or raw string instead of a literal | the script fails to load with the line |
| non-ASCII or invisible characters in a url | the script fails to load |
| an `import … as` alias, or an `@file:AllowHttp` the client cannot read | the script fails to load with a hint |

## Permission

| Moment | What happens |
|---|---|
| first load with a url list | the script does not run, its card shows "Waiting for HTTP permission" and a notification asks to open the menu |
| next time the menu opens | a window lists the urls with Allow and Decline |
| Allow | the script loads; the answer is remembered |
| Decline or the window's cross | the script stays unloaded with "HTTP declined" and an "Ask again" button |
| the url list changes | the remembered answer no longer applies and the window comes back |

A script without `@file:AllowHttp` loads as before and every `http` call throws.

## Sending a request

| Method | Type | Description |
|---|---|---|
| `http.get(url)` | `HttpRequest` | new GET request (API 11) (throws `ScriptException` when the url is not declared) |
| `http.post(url)` | `HttpRequest` | new POST request (API 11) (throws `ScriptException` when the url is not declared) |
| `http.put(url)` | `HttpRequest` | new PUT request (API 11) (throws `ScriptException` when the url is not declared) |
| `http.patch(url)` | `HttpRequest` | new PATCH request (API 11) (throws `ScriptException` when the url is not declared) |
| `http.delete(url)` | `HttpRequest` | new DELETE request (API 11) (throws `ScriptException` when the url is not declared) |
| `request.header(name, value)` | `HttpRequest` | sets a header, replacing one of the same name (API 11) (throws `ScriptException` for a blocked header, a null or non-ASCII value) |
| `request.body(text)` | `HttpRequest` | UTF-8 body sent as `application/json` (API 11) (throws `ScriptException` on GET or over 256 KiB) |
| `request.body(text, contentType)` | `HttpRequest` | UTF-8 body with your content type (API 11) (throws `ScriptException` on GET or over 256 KiB) |
| `request.body(bytes)` | `HttpRequest` | raw body sent as `application/json` (API 11) (throws `ScriptException` on GET or over 256 KiB) |
| `request.body(bytes, contentType)` | `HttpRequest` | raw body with your content type (API 11) (throws `ScriptException` on GET or over 256 KiB) |
| `request.body(json)` | `HttpRequest` | a `JsonValue` written as compact JSON (API 11) (throws `ScriptException` on GET or over 256 KiB) |
| `request.send(callback)` | `Task` | starts the request, the callback gets an `HttpResponse` (API 11) (throws `ScriptStateException` while the script is off) (throws `ScriptException` with 4 in flight or over 20 a second) |

`send` can be called again on the same builder for another identical request. A `Content-Type` given to `header` or `body` replaces the `application/json` default; the last one set is sent.
`task.cancel()` drops the request and its callback; switching the script off or unloading it cancels every request it has in flight.
A 301 or 302 turns POST into GET, a 303 turns any method into GET, 307 and 308 keep method and body. `Authorization` is dropped when a redirect leaves the scheme, host and port; a `Location` with a user name is refused.

| Blocked header | Why |
|---|---|
| `Cookie` | no cookie sessions |
| `Host` | would reach another site on the same address |
| `Proxy-*` | proxy credentials |
| `Content-Length`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `Upgrade`, `Expect`, `TE`, `Trailer` | set by the client itself |

## The response

| Method | Type | Description |
|---|---|---|
| `response.ok()` | `boolean` | true for status `200..299` with no error (API 11) |
| `response.status()` | `int` | HTTP status, 0 when no response arrived (API 11) |
| `response.error()` | `String?` | why the request failed, null when a response arrived (API 11) |
| `response.url()` | `String` | final address after redirects (API 11) |
| `response.text()` | `String` | body decoded by the `charset` of `Content-Type`, UTF-8 otherwise (API 11) |
| `response.bytes()` | `byte[]` | raw body, empty on error (API 11) |
| `response.json()` | `JsonValue` | `text()` parsed as JSON (API 11) (throws `ScriptException` when it is not valid JSON) |
| `response.header(name)` | `String?` | first value of a header, case-insensitive (API 11) |
| `response.headers()` | `Map<String, List<String>>` | every header, case-insensitive keys (API 11) |

A 404 or 500 is not an error: `error()` is null, `ok()` is false and the body is there. `error()` is set for a timeout, a refused connection, an unknown host, a blocked address, a redirect to an undeclared url, more than 5 redirects or a body over 10 MiB.

## JSON

| Method | Type | Description |
|---|---|---|
| `json.parse(text)` | `JsonValue` | strict JSON parser (API 11) (throws `ScriptException` on invalid JSON) |
| `json.of(value)` | `JsonValue` | converts a string, number, boolean, null, map, list, array or `JsonValue` (API 11) (throws `ScriptException` for other types) |
| `json.newObject()` | `JsonObject` | empty object (API 11) |
| `json.newArray()` | `JsonArray` | empty array (API 11) |
| `json { put("key", value) }` | `JsonObject` | builds an object, `this` is the new `JsonObject` (API 11) |
| `value.isNull()` / `isObject()` / `isArray()` / `isString()` / `isNumber()` / `isBoolean()` | `boolean` | the kind of the value (API 11) |
| `value.asObject()` / `asArray()` | `JsonObject` / `JsonArray` | the same value as a container (API 11) (throws `ScriptException` for another kind) |
| `value.asString()` / `asInt()` / `asLong()` / `asDouble()` / `asBoolean()` | `String` / `int` / `long` / `double` / `boolean` | the primitive (API 11) (throws `ScriptException` for another kind) |
| `value.toString()` | `String` | compact JSON text (API 11) |
| `obj.size()` | `int` | number of keys (API 11) |
| `obj.has(key)` | `boolean` | true when the key exists, also for a JSON null (API 11) |
| `obj.keys()` | `Set<String>` | keys in insertion order, a copy (API 11) |
| `obj.get(key)` | `JsonValue?` | the value, null when the key is missing (API 11) |
| `obj.getString(key, fallback)` | `String` | the string, `fallback` when missing or another kind (API 11) |
| `obj.getInt(key, fallback)` | `int` | the number, fraction dropped, clamped to `int` (API 11) |
| `obj.getLong(key, fallback)` | `long` | the number, fraction dropped (API 11) |
| `obj.getDouble(key, fallback)` | `double` | the number (API 11) |
| `obj.getBoolean(key, fallback)` | `boolean` | the boolean, `fallback` when missing or another kind (API 11) |
| `obj.getObject(key)` | `JsonObject?` | the nested object, null when missing or another kind (API 11) |
| `obj.getArray(key)` | `JsonArray?` | the nested array, null when missing or another kind (API 11) |
| `obj.put(key, value)` | `JsonObject` | sets a key, values as in `json.of`, returns the object (API 11) |
| `obj.remove(key)` | `JsonObject` | removes a key, returns the object (API 11) |
| `array.size()` | `int` | number of elements (API 11) |
| `array.get(index)` | `JsonValue` | the element (API 11) (throws `ScriptException` outside `0..size-1`) |
| `array.getString(index, fallback)` … `getBoolean(index, fallback)` | as on `obj` | the same typed reads by index, `fallback` outside the range (API 11) |
| `array.getObject(index)` / `getArray(index)` | `JsonObject?` / `JsonArray?` | nested container, null outside the range or another kind (API 11) |
| `array.add(value)` | `JsonArray` | appends, values as in `json.of`, returns the array (API 11) |
| `array.remove(index)` | `JsonArray` | removes an element (API 11) (throws `ScriptException` outside `0..size-1`) |

`JsonArray` is `Iterable<JsonValue>`, so `for (v in array)` works. Objects and arrays read from a parsed value are live views: `put` and `add` change the tree they came from.
`put` and `add` store a copy of a `JsonValue`, so putting an object into itself is safe; one copy holds at most 1 000 000 values. `NaN` and infinities are rejected, and no object or array can sit deeper than 255 levels: such JSON neither parses, converts, copies nor gets built through `getObject`/`getArray`.

## Limits

| Limit | Value |
|---|---|
| requests in flight per script | 4 |
| requests started per second per script | 20 |
| whole request, redirects and body included | 30 s |
| request body | 256 KiB |
| response body | 10 MiB |
| redirects | 5, each to a declared url |

## Addresses that are never reached

| Address | Description |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | local network |
| `100.64.0.0/10` | carrier NAT, Tailscale |
| `198.18.0.0/15`, `0.0.0.0/8` | benchmark and "this network" |
| `169.254.0.0/16`, `fe80::/10` | link-local |
| `fc00::/7` | private IPv6 |
| `64:ff9b::/96`, `2002::/16`, `::ffff:0:0:0/96`, `::/96` | IPv6 carrying one of the addresses above |
| `127.0.0.0/8`, `::1` | this computer, reached only when the url's host is literally `localhost`, `127.x.x.x` or `[::1]` |

The check runs on every address the host name resolves to, before each redirect too, so a public name pointing into the local network is refused with `error()` set.
