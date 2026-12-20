# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

Локальная проверка сервера проведена в Linux-окружении на `127.0.0.1:8000` с Python 3.12.16 и зависимостями из `requirements.txt`.

### `initialize`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw5-curl","version":"1.0"}}}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:16:34 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### `notifications/initialized`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ:

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 15:16:34 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### `tools/list`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:16:34 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

### `tools/call`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:16:34 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

Сервер вернул версию `2025-11-25`. Дальше она передается в заголовке `MCP-Protocol-Version`. У уведомления нет `id`, поэтому ответ — HTTP 202 без тела. У `ping` в `inputSchema` пустой `properties`, поэтому аргументы не нужны. Передал пустой объект и получил `pong`.

## 6. Поиск аудитории на localhost

Перебираю клубы в расписании. Если ID совпадает, возвращаю аудиторию, иначе — «Клуб не найден». Регистр учитывается. Зарегистрировал инструмент рядом с `ping`.

Команда запуска тестов из `starter`:

```bash
python -m unittest discover -s tests -v
```

Фактический вывод:

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

После перезапуска сервера повторил инициализацию (HTTP 200 и 202).

### `tools/list`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":12,"method":"tools/list"}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:17:02 GMT
server: uvicorn
content-type: application/json
content-length: 768

{"jsonrpc":"2.0","id":12,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

### `tools/call: orbit`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":13,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:17:02 GMT
server: uvicorn
content-type: application/json
content-length: 136

{"jsonrpc":"2.0","id":13,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

### `tools/call: ORBIT`

```bash
curl -sS -i -X POST http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' --data '{"jsonrpc":"2.0","id":14,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:17:02 GMT
server: uvicorn
content-type: application/json
content-length: 176

{"jsonrpc":"2.0","id":14,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Для `orbit` получил Б-204, для `ORBIT` — «Клуб не найден». В обоих случаях `isError: false`.

## 8. Контейнер на локальном ПК

Dockerfile находится в `starter/Dockerfile`. Запустил Docker Desktop на Windows и выполнил команды из папки `starter`. У вывода сборки оставил итоговые строки:

```text
docker build -t hw5-clubs .
[+] Building 0.9s (10/10) FINISHED
 => => writing image sha256:7af8afb01e3196eedd2e9632ece8ccd5bf8837ff322a9f8dab1352410956ae6a
 => => naming to docker.io/library/hw5-clubs

docker run -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs
6cece8544bdd87198a71e49c1344c36c4b6110dda41db28ff0fa65408d1fd74a

docker ps
CONTAINER ID   IMAGE                           COMMAND                  CREATED         STATUS         PORTS                      NAMES
6cece8544bdd   hw5-clubs                       "python server.py --…"   4 seconds ago   Up 3 seconds   127.0.0.1:8000->8000/tcp   hw5-clubs
e5697d481d9f   moby/buildkit:buildx-stable-1   "buildkitd --allow-i…"   10 months ago   Up 9 minutes                              buildx_buildkit_notegraph_builder0
```

Перешел в CMD (`cmd`, затем `chcp 65001`) и отправил запросы на запущенный в Docker сервер.

```text
curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-11-25\",\"capabilities\":{},\"clientInfo\":{\"name\":\"hw5\",\"version\":\"1.0\"}}}"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:56:33 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"method\":\"notifications/initialized\"}"
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 15:56:37 GMT
server: uvicorn
content-type: application/json
content-length: 0

curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\"}"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:56:41 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

curl.exe -i -X POST http://127.0.0.1:8000/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -d "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"orbit\"}}}"
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 15:56:45 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Оба инструмента есть в списке. Поиск в Docker вернул Б-204, ошибок нет.
