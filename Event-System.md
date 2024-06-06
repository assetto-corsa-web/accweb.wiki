If enabled, make a `POST` HTTP request to the configured urls when the configured events happend.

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

### instance_started
Dedicated Server has been started

```json
{
    "eventName": "instance_started",
    "timestamp": "2024-06-06T16:08:03.056223682Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "barcelona",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 0
}
```

### instance_stopped

```json
{
    "eventName": "instance_stopped",
    "timestamp": "2024-06-06T16:08:03.056223682Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "barcelona",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 0
}
```

### instance_live_new_driver
```json
{
    "eventName": "instance_live_new_driver",
    "timestamp": "2024-06-06T16:07:46.077205887Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "spa",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 5,
    "data": {
        "playerName": "m suneo",
        "playerID": "S99999999999999999",
        "carID": 1005,
        "raceNumber": 82,
        "carModel": 30
    }
}
```

### instance_live_remove_connection

```json
{
    "eventName": "instance_live_remove_connection",
    "timestamp": "2024-06-06T15:43:52.128381051Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "spa",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 5,
    "data": {
        "playerName": "m suneo",
        "playerID": "S99999999999999999"
    }
}
```
### instance_live_new_lap

```json
{
    "eventName": "instance_live_new_lap",
    "timestamp": "2024-06-06T15:43:53.838493715Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "spa",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 4,
    "data": {
        "playerName": "fox suckfoxwaifu",
        "playerID": "S99999999999999999",
        "carID": 1003,
        "raceNumber": 69,
        "carModel": 24,
        "lapTimeMS": 142665,
        "timestampMS": 72956232,
        "flags": 0,
        "fuel": 20,
        "s1": "0:41:567",
        "s2": "1:03:557",
        "s3": "0:37:540",
        "hasCut": false,
        "inLap": false,
        "outLap": false,
        "sessionOver": false
    }
}
```

### instance_live_session_phase_changed
```json
{
    "eventName": "instance_live_session_phase_changed",
    "timestamp": "2024-06-06T16:07:58.865758625Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "spa",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 5,
    "data": {
        "session": "Race",
        "phase": "session",
        "remaining": 20
    }
}
```

### instance_live_new_damage_zone
```json
{
    "eventName": "instance_live_new_damage_zone",
    "timestamp": "2024-06-06T15:44:45.008711783Z",
    "instanceId": "1714097074",
    "instanceName": "Server name (by accweb)",
    "track": "spa",
    "udpPort": 9600,
    "tcpPort": 9600,
    "nrDrivers": 4,
    "data": {
        "playerName": "Mika azantzinen",
        "playerID": "S99999999999999999",
        "carID": 1008,
        "raceNumber": 888,
        "carModel": 24
    }
}
```

## Golang callback example app

Very simple application in golang to receive the callback request and print the payload.

```golang
package main

import (
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
)

func handlePost(w http.ResponseWriter, req *http.Request) {
	if req.Method != http.MethodPost {
		w.WriteHeader(http.StatusBadRequest)
	}

	defer req.Body.Close()

	buf, _ := io.ReadAll(req.Body)
	fmt.Printf("%s\n", string(buf))
	w.WriteHeader(http.StatusOK)
}

func main() {
	host := os.Args[1]
	http.HandleFunc("/callback", handlePost)
	log.Fatal(http.ListenAndServe(host, nil))
}
```
