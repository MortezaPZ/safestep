# Location ping

شواهد: `routes/index.js` مسیر ping، `requireVerified`، `geofenceEngine.js`.

```mermaid
sequenceDiagram
  participant App as Flutter
  participant API as POST /api/v1/locations/ping
  participant Geo as geofenceEngine
  participant WS as Socket.IO
  App->>API: Bearer و مختصات
  API->>API: auth و verified
  API->>Geo: فاصله علامت‌دار
  API->>WS: location:update در صورت مجوز
```
