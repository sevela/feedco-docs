# Feedco API – Dokumentace

Statický hosting API dokumentace pomocí prohlížeče dokumentace Scalar a Nginx.
Žádný build step, žádný backend – jen HTML + YAML.

## Struktura

```
feedco-docs/
├── public/
│   ├── index.html           # přesměrování na /api/
│   ├── api/index.html       # prohlížeč Scalar
│   ├── api/openapi.yaml     # OpenAPI spec, generuje se z repa feedco (feedco_api.apidocs)
│   ├── mcp/index.html       # dokumentace Feedco MCP (připojení, potíže, české popisy nástrojů)
│   ├── mcp/tools.json       # nástroje a parametry, generuje se z repa feedco (feedco_mcp.toolsdoc)
│   ├── assets/              # logo (kopie z feedco-web/brand/logos)
│   └── favicon.svg
├── nginx.conf               # Nginx konfigurace
├── Dockerfile
├── docker-compose.yml
└── README.md
```

Veřejný web docs.feedco.cz nasazuje GitHub Pages při push do `main` (složka `public`).
Když se v MCP serveru změní nástroje, přegeneruj `tools.json` ze složky `mcp-server` v repu `feedco`:

```powershell
.venv\Scripts\python.exe -m feedco_mcp.toolsdoc ..\..\feedco-docs\public\mcp\tools.json
```

Novému nástroji doplň český popis a skupinu ve skriptu na konci `public/mcp/index.html` (`CS` a `GROUPS`); bez toho se ukáže s anglickým názvem ve skupině Další.

## Lokální spuštění

```bash
docker compose up --build
```

Dokumentace poběží na [http://localhost:8080](http://localhost:8080).

## Aktualizace specifikace

1. Přepiš `public/openapi.yaml` novou verzí.
2. Nginx načítá soubor při každém requestu (bind mount) – žádný restart není potřeba.
3. Pokud měníš `index.html` nebo `nginx.conf`, proveď rebuild:

```bash
docker compose up --build
```

## Nasazení na server (reverse proxy)

Kontejner poslouchá na portu 80. Před něj postav reverse proxy (Nginx, Caddy, Traefik):

```nginx
# Příklad Nginx reverse proxy pro docs.feedco.cz
server {
    listen 443 ssl;
    server_name docs.feedco.cz;

    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

## Alternativní platformy

Kontejner lze nasadit beze změn na **Railway**, **Fly.io** nebo **Coolify** – stačí propojit repo a nastavit port 80.
