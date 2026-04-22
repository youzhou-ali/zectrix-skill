---
name: zectrix-device
description: >
  Manage Zectrix IoT devices via the Zectrix Cloud API. Use when the user mentions
  Zectrix devices, e-ink displays, IoT device management, pushing content to devices,
  device todos, or keywords like 极趣, zectrix, 设备管理, 推送到设备, 墨水屏,
  待办事项推送, display push. Capabilities: device listing, todo CRUD, display push
  (image/text/structured-text), page management.
---

# Zectrix Device Management

Manage Zectrix Cloud IoT devices through the Open API. Full API reference: [references/api-docs.md](references/api-docs.md).

## Prerequisites: API Key

All API calls require `ZECTRIX_API_KEY` environment variable. Check before any operation:

```bash
echo "${ZECTRIX_API_KEY:-NOT_SET}"
```

If not set, guide the user:

1. Get API Key from https://cloud.zectrix.com/home/api-keys
2. Set via one of:
   - `export ZECTRIX_API_KEY=zt_xxx` (session)
   - Add to `~/.zshrc` or `~/.bashrc` (persistent)
   - Add to `.claude/settings.json` env block (Claude Code)

**Do NOT proceed without a valid API Key. Do NOT hardcode keys in commands shown to the user — always use `$ZECTRIX_API_KEY`.**

## API Quick Reference

Base URL: `https://cloud.zectrix.com/open/v1`

All requests use header: `-H "X-API-Key: $ZECTRIX_API_KEY"`

### Device Management

```bash
# List devices
curl -s "$BASE/devices" -H "X-API-Key: $ZECTRIX_API_KEY" | jq
```

### Todo CRUD

```bash
BASE="https://cloud.zectrix.com/open/v1"

# List todos (optional: ?status=0&deviceId=XX:XX:XX:XX:XX:XX)
curl -s "$BASE/todos" -H "X-API-Key: $ZECTRIX_API_KEY" | jq

# Create todo
curl -s -X POST "$BASE/todos" \
  -H "X-API-Key: $ZECTRIX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"TITLE","priority":0,"deviceId":"DEVICE_ID"}' | jq

# Update todo
curl -s -X PUT "$BASE/todos/TODO_ID" \
  -H "X-API-Key: $ZECTRIX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"NEW_TITLE"}' | jq

# Toggle complete
curl -s -X PUT "$BASE/todos/TODO_ID/complete" \
  -H "X-API-Key: $ZECTRIX_API_KEY" | jq

# Delete todo
curl -s -X DELETE "$BASE/todos/TODO_ID" \
  -H "X-API-Key: $ZECTRIX_API_KEY" | jq
```

### Display Push

```bash
BASE="https://cloud.zectrix.com/open/v1"
DID="DEVICE_ID"  # MAC address like AA:BB:CC:DD:EE:FF

# Push image (multipart/form-data, max 5 images, each <2MB)
curl -s -X POST "$BASE/devices/$DID/display/image" \
  -H "X-API-Key: $ZECTRIX_API_KEY" \
  -F "images=@/path/to/image.png" \
  -F "dither=true" -F "pageId=1" | jq

# Push text
curl -s -X POST "$BASE/devices/$DID/display/text" \
  -H "X-API-Key: $ZECTRIX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text":"CONTENT","fontSize":20,"pageId":"1"}' | jq

# Push structured text (title + body)
curl -s -X POST "$BASE/devices/$DID/display/structured-text" \
  -H "X-API-Key: $ZECTRIX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"TITLE","body":"BODY","pageId":"1"}' | jq

# Delete page (omit pageId to clear all)
curl -s -X DELETE "$BASE/devices/$DID/display/pages/PAGE_ID" \
  -H "X-API-Key: $ZECTRIX_API_KEY" | jq
```

## Workflow

1. **Check API Key** — verify `$ZECTRIX_API_KEY` is set
2. **List devices** — get available device IDs
3. **Execute operation** — use the appropriate API call
4. **Verify response** — check `code == 0` for success

## Common Patterns

- When the user says "推送到设备" without specifying a device, list devices first and let them choose
- For todo operations, if no device is specified, create as personal todo (omit `deviceId`)
- Priority values: 0=普通, 1=重要, 2=紧急
- Page IDs range 1-5 for display push; pages persist on the device
- Use `dither=true` (default) for photos, `dither=false` for sharp line art/text images
- For detailed parameter documentation, read [references/api-docs.md](references/api-docs.md)
