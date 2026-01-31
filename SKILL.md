---
name: home-assistant
description: Control Home Assistant smart home devices via REST API. Use when the user wants to control lights, switches, thermostats, locks, sensors, or run automations. Triggers on requests like "turn on the lights", "set thermostat to 72", "lock the front door", "check temperature", "run bedtime routine", or any smart home control request.
---

# Home Assistant Integration

Control smart home devices through Home Assistant's REST API.

## Configuration

User must provide in TOOLS.md or environment:
- `HA_URL`: Home Assistant base URL (e.g., `http://192.168.1.100:8123`)
- `HA_TOKEN`: Long-lived access token (generate at HA → Profile → Long-Lived Access Tokens)

## Quick Reference

### Get Entity State
```bash
curl -s -H "Authorization: Bearer $HA_TOKEN" "$HA_URL/api/states/{entity_id}"
```

### Control Devices (Service Calls)
```bash
curl -s -X POST -H "Authorization: Bearer $HA_TOKEN" -H "Content-Type: application/json" \
  "$HA_URL/api/services/{domain}/{service}" \
  -d '{"entity_id": "{entity_id}", ...params}'
```

### Common Domains & Services

| Domain | Services | Example Entity |
|--------|----------|----------------|
| `light` | turn_on, turn_off, toggle | light.living_room |
| `switch` | turn_on, turn_off, toggle | switch.bedroom_fan |
| `climate` | set_temperature, set_hvac_mode | climate.thermostat |
| `lock` | lock, unlock | lock.front_door |
| `cover` | open_cover, close_cover | cover.garage_door |
| `automation` | trigger, turn_on, turn_off | automation.morning |
| `script` | (script_name) | script.bedtime |

### Service Call Examples

**Lights** (brightness: 1-255, color_temp: Kelvin)
```json
POST /api/services/light/turn_on
{"entity_id": "light.living_room", "brightness": 200}
{"entity_id": "light.bedroom", "brightness": 128, "rgb_color": [255, 180, 100]}
```

**Climate**
```json
POST /api/services/climate/set_temperature
{"entity_id": "climate.main", "temperature": 72, "hvac_mode": "heat"}
```

**Locks** (⚠️ security sensitive - confirm with user before unlocking)
```json
POST /api/services/lock/lock
{"entity_id": "lock.front_door"}
```

### List All Entities
```bash
curl -s -H "Authorization: Bearer $HA_TOKEN" "$HA_URL/api/states" | jq '.[].entity_id'
```

### Entity Response Format
```json
{
  "entity_id": "light.living_room",
  "state": "on",
  "attributes": {"friendly_name": "Living Room", "brightness": 180},
  "last_changed": "2026-01-31T10:30:00+00:00"
}
```

## Workflow

1. **First use**: Ask user for HA_URL and HA_TOKEN, test connection with `GET /api/`
2. **Discovery**: List entities with `GET /api/states` to learn available devices
3. **Control**: Use service calls to control devices
4. **Confirm**: Read back state after control to confirm success

## Error Handling

- **401**: Token invalid/expired → ask user to regenerate
- **404**: Entity not found → list similar entities, ask user to clarify
- **Connection refused**: HA not reachable → check URL, ensure HA is running

## Security Notes

- Never log or display the full token
- Confirm before unlocking doors or disabling security
- Treat automation triggers with appropriate caution

## Advanced

For WebSocket API, historical data, or complex queries, see [references/api-advanced.md](references/api-advanced.md).
