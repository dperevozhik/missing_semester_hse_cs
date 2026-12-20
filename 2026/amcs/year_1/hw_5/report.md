# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

**initialize:**
Команда:
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "clientInfo": {"name": "curl-client", "version": "1.0.0"},
      "capabilities": {}
    }
  }'
Ответ:
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

**notifications/initialized**
Команда:
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
Ответ:
HTTP/1.1 202 Accepted
(пустое тело)

**tools/list**
Команда:
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc": "2.0", "id": 2, "method": "tools/list"}'
Ответ:
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

**tools/call**
Команда:
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "ping", "arguments": {}}}'
Ответ:
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}

**В tools/list у ping поле inputSchema имеет пустой properties, то есть аргументы не требуются, поэтому в tools/call передаем "arguments": {}**

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
