# Deployment

Dockerfile پورت 4000 را expose می‌کند و پوشه web را کپی نمی‌کند. اجرای محلی پیش‌فرض پورت 4080 است و web را از کنار backend سرو می‌کند.

```mermaid
flowchart TB
  subgraph local["اجرای محلی"]
    node["node src/server.js :4080"]
    web["../web"]
    node --> web
  end
  subgraph image["Dockerfile"]
    alpine["node:22-alpine :4000"]
    src["فقط src"]
    alpine --> src
  end
```
