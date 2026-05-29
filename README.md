# Heritage Connect

Backend-API (GIK377) för Dagspressutgivarna AB:s digitala världsarvstjänst **Heritage Connect**.  
API-gruppens leverans: REST/JSON, gemensamt meddelande-API, översättning, UNESCO-data, geo, auth, betalning, AI och geofencing.

## Snabbstart (demo utan Docker)

```powershell
cd "c:\Users\babol\Desktop\Uni 2026\Unesco-1"
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
copy .env.example .env
```

I `.env` ska finnas (demo):

```
APP_NAME=Heritage Connect
GEOFENCING_DEMO_MODE=true
```

Starta API (**använd venv-python**, inte `Activate.ps1` om PowerShell blockerar skript):

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

Öppna [http://localhost:8000/docs](http://localhost:8000/docs) – titeln ska vara **Heritage Connect**.  
Öppna `index.html` i webbläsaren (samma dator).

**Viktigt:** Om du fortfarande ser "AV Backend", stoppa servern med `Ctrl+C` och starta om kommandot ovan.

Test:

```powershell
.\scripts\test-sms.ps1
.\scripts\test-location.ps1
.\scripts\test-email.ps1
```

**E-post till klasskamrater:** Sätt `EMAIL_PROVIDER=smtp` i `.env` (Gmail app-lösenord) – annars svarar API `success` men skickar bara mock-logg. Se [docs/EMAIL.md](docs/EMAIL.md).

### Med PostgreSQL (valfritt)

Kräver Docker Desktop installerat:

```powershell
docker compose up -d
.\.venv\Scripts\python.exe scripts/seed_data.py
# Sätt GEOFENCING_DEMO_MODE=false i .env
```

## Kurs-API:er (översikt)

| Tjänst | Endpoint |
|--------|----------|
| **Meddelanden (gemensamt)** | `POST /api/notification/send` |
| **Översättning** | `POST /api/translate` |
| **UNESCO** | `GET /api/unesco/sites`, `POST /api/unesco/sync` |
| **Närmaste världsarv (annons)** | `GET /api/sites/closest?lat=&lng=` |
| **Plats / geofencing** | `POST /api/location/update` |
| **Auth SMS** | `POST /api/auth/request-code`, `POST /api/auth/verify-code` |
| **BankID (mock)** | `POST /api/auth/bankid/start`, `POST /api/auth/bankid/complete` |
| **Prenumeration** | `POST /api/subscription/create`, `POST /api/subscription/pause`, `POST /api/subscription/cancel` |
| **Betalning** | `POST /api/payments/` |
| **AI (lokala PDF)** | `POST /api/ai/ask` |
| **Inställningar** | `GET/PATCH /api/user/preferences` |

Detaljer: [docs/API.md](docs/API.md) och [docs/HELLOSMS.md](docs/HELLOSMS.md).

## Gemensamt meddelande-API

Request:

```json
{
  "channel": "sms",
  "to": "+46738100354",
  "message": "Hej!",
  "subject": "valfritt för e-post",
  "user_id": "abc123",
  "site_id": "site_1"
}
```

Svar vid lycka: `{"success": true, "channel": "sms"}`  
Fel: `invalid_type`, `invalid_recipient`, `cooldown` (HTTP 400/429).

## Testmiljö för andra grupper

1. Exponera API (ngrok, Azure, skolserver): `ngrok http 8000`
2. Dela bas-URL + exempel i `docs/API.md`
3. Byt leverantör genom att peka klienter mot annan grupps `POST /api/notification/send` – samma JSON-format

## Tester

```powershell
pytest
```

## Projektstruktur

- `app/routers/` – HTTP-endpoints
- `app/services/` – affärslogik (SMS, geo, UNESCO, AI, översättning)
- `data/` – UNESCO-sample, PDF/txt för AI
- `scripts/` – test- och seed-skript
- `index.html` + `js/app.js` – frontend-prototyp mot API
