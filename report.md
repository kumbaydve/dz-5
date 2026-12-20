# Отчет по ДЗ 5

Я нарешал на **4**

## 4. Готовый инструмент на localhost

- `initialize`: curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "me",
        "version": "1.0"
      }
    }
  }'
- Ответ: HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:29:40 GMT
server: uvicorn
content-type: application/json
content-length: 275
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
- `notifications/initialized`: curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
- Ответ: HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 20:33:48 GMT
server: uvicorn
content-type: application/json
content-length: 0
- Статус: 202
- `tools/list`: curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'
- Ответ: HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:36:25 GMT
server: uvicorn
content-type: application/json
content-length: 334
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
- `tools/call`: curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
- Ответ: HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:39:52 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: на то, что в ответе на запрос `tools/list` у `ping` нету поля `required`, а в поле `properties` пусто. Поэтому я передал `"arguments": {}`