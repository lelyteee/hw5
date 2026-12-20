# ДЗ 5 MCP

Артюхов Игорь Сергеевич | 6 баллов

### 4 localhost

```bash
url=http://127.0.0.1:8000/mcp
headers=(-H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream')
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}' "$url"
headers+=(-H 'MCP-Protocol-Version: 2025-11-25')
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' "$url"
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"tools/list","id":2}' "$url"
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}' "$url"
```

- `initialize` → `200 OK`, версия `2025-11-25`
- `notifications/initialized` → `202 Accepted`, тело пустое
- `tools/list` → `ping` и `lookup_club_room`
- `ping` → `pong`
- У `ping` пустой `inputSchema.properties`, поэтому передал `{}`

### 6 поиск аудитории

```bash
.venv/bin/python -m unittest discover -s tests -v
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' "$url"
curl -si "${headers[@]}" -d '{"jsonrpc":"2.0","method":"tools/call","id":5,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' "$url"
```

- `Ran 4 tests in 0.000s`, `OK`
- В списке выше есть `lookup_club_room`, в схеме обязательный `club_id`
- `orbit` → `Б-204`
- `ORBIT` → `Клуб не найден`
- В обоих вызовах `isError: false`
