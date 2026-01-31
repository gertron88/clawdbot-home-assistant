# Home Assistant Advanced API Reference

## Historical Data

**Get history for time period**
```bash
GET /api/history/period/{timestamp}?filter_entity_id={entity_id}
# timestamp format: 2026-01-31T00:00:00+00:00
```

## Calendars & Events
```bash
GET /api/calendars
GET /api/calendars/{calendar_entity_id}?start={iso_date}&end={iso_date}
```

## Config & System
```bash
GET /api/config          # System configuration
GET /api/services        # All available services
GET /api/events          # Available events
GET /api/error_log       # Recent errors
POST /api/config/core/check_config  # Validate config
```

## Template Rendering
```bash
POST /api/template
{"template": "{{ states('sensor.temperature') }}"}
```

## Firing Events
```bash
POST /api/events/{event_type}
{"key": "value"}
```

## WebSocket API

For real-time updates, use WebSocket at `ws://HA_URL/api/websocket`

**Authentication flow:**
1. Receive `auth_required` message
2. Send `{"type": "auth", "access_token": "TOKEN"}`
3. Receive `auth_ok`
4. Subscribe to state changes: `{"type": "subscribe_events", "event_type": "state_changed"}`

## Batch Operations

To control multiple entities, loop through them or use area/group targeting:

```json
POST /api/services/light/turn_on
{"area_id": "living_room"}  // All lights in area

POST /api/services/light/turn_on
{"entity_id": ["light.one", "light.two", "light.three"]}  // Multiple specific
```

## Device Registry
```bash
GET /api/config/device_registry/list  # All devices
GET /api/config/entity_registry/list  # All entities with metadata
GET /api/config/area_registry/list    # All areas
```

## Long-Running Operations

Some operations return immediately but complete async. Check entity state after a delay for garage doors, covers, etc.
