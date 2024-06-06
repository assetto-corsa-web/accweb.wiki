## Configuration

```yaml
callback:
  enabled: false
  urls: 
    - "http://localhost:3000/callback"
  headers:
    "auth-token": "aabbcc"
  all_events: false
  events:
    - "instance_started"
    - "instance_stopped"
    - "instance_live_new_driver"
    - "instance_live_remove_connection"
    - "instance_live_new_lap"
    - "instance_live_session_phase_changed"
    - "instance_live_new_damage_zone"
```

## Events
- instance_started
- instance_stopped
- instance_live_new_driver
- instance_live_remove_connection
- instance_live_new_lap
- instance_live_session_phase_changed
- instance_live_new_damage_zone
