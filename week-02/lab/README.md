# Week 2 · Skill Lab 02: Webhooks, APIs and JSON (Lab02 Webhook Weather)

## 1. Explanation (what and why)

- **Problem:** A caller needs the current temperature for a city, but the weather service (Open-Meteo) works with latitude and longitude, not city names, and it does not handle bad input for us.
- **Solution:** A POST webhook receives `{"city": "..."}`. A Code node maps the city to coordinates. An IF node stops unknown cities before any API call. Known cities call Open-Meteo, and the reply is a clean JSON object with `city`, `temperature`, `unit` and `time`.
- **Flow:**

```mermaid
flowchart LR
    W[Webhook POST /lab02-weather] --> M[Map City<br/>Code node]
    M --> I{City Found?<br/>IF node}
    I -- true --> O[Open-Meteo<br/>HTTP Request]
    O --> R1[Respond OK<br/>200 JSON]
    I -- false --> R2[Respond Error<br/>400 JSON]
```

## 2. Implementation (how I built it)

- **Platform and accounts used:** n8n (self-hosted, run locally with Node.js, not Docker), Open-Meteo (free, no API key), Windows PowerShell for testing.
- **Nodes and why each one exists:**

| Node | Type | Why it is there |
|---|---|---|
| Webhook | Webhook (POST, path `lab02-weather`, respond via Respond to Webhook node) | Receives the city from the caller. |
| Map City | Code | Turns the city name into latitude and longitude. Trims and lowercases the input, so `" lahore "` also works. Sets `found` to true or false. |
| City Found? | IF (`found` is true) | Blocks unknown cities before the weather call. |
| Open-Meteo | HTTP Request (GET `https://api.open-meteo.com/v1/forecast`) | Gets the current temperature. Query: `latitude`, `longitude`, `current=temperature_2m`, `timezone=auto`. |
| Respond OK | Respond to Webhook (200, JSON) | Returns `city`, `temperature`, `unit` and `time`. |
| Respond Error | Respond to Webhook (400, JSON) | Returns `City not supported` and the allowed list. |

- **Coordinates used:**

| City | Latitude | Longitude | Check |
|---|---|---|---|
| Lahore | 31.5204 | 74.3587 | Standard city-centre value |
| Karachi | 24.8607 | 67.0011 | Standard city-centre value |
| Okara | 30.8138 | 73.4534 | Checked on Google Maps: 30°48'49.7"N 73°27'12.2"E |

- **Important settings and expressions:**
  - Webhook: Response Mode = "Using 'Respond to Webhook' Node".
  - Map City reads the body with `$json.body?.city`, because the webhook puts the POST body under `body`.
  - Respond OK reads the city from the Map City node: `$('Map City').item.json.city`.
  - Respond OK body: `={{ { city: $('Map City').item.json.city, temperature: $json.current.temperature_2m, unit: $json.current_units.temperature_2m, time: $json.current.time } }}`
- **AI prompt used:** None. This lab uses no AI model.

## 3. Documentation (how someone else can run and test it)

- **Import:** n8n: Workflow menu > Import from File > `workflow/Lab02_Webhook_Weather.json`. No credentials are needed.
- **Run:** Open the workflow, click "Listen for test event" on the Webhook node, then run the test commands below in PowerShell. Test mode accepts one request each time you click Listen, so click it again before each test.
- **Test commands (PowerShell):**

```powershell
Invoke-RestMethod -Uri http://localhost:5678/webhook-test/lab02-weather -Method Post -ContentType "application/json" -Body '{"city":"Lahore"}'
Invoke-RestMethod -Uri http://localhost:5678/webhook-test/lab02-weather -Method Post -ContentType "application/json" -Body '{"city":"Karachi"}'
Invoke-RestMethod -Uri http://localhost:5678/webhook-test/lab02-weather -Method Post -ContentType "application/json" -Body '{"city":"Atlantis"}'
```

- **Test data:** the three city names above (`test-data/` holds nothing else).

- **Test results:**

| Test | Input | Expected | Actual | Pass |
|---|---|---|---|---|
| 1 | Lahore | 200, city, temperature, unit, time | 200. Lahore, 7.9 °C, 2026-12-29T08:30. Map City, City Found?, Open-Meteo and Respond OK all green. | Yes |
| 2 | Karachi | 200, same fields | 200. Karachi, 14 °C, 2026-12-29T08:30. | Yes |
| 3 | Atlantis (wrong city) | 400, City not supported, allowed list | 400 `{"error":"City not supported","allowed":["Lahore","Karachi","Okara"]}`. City Found? took the false path, Respond Error ran (green). | Yes |

- **Errors I faced and how I fixed them:**
  1. **HTTP 422, "Failed to parse request body" (curl):** I used `curl.exe` in PowerShell with escaped quotes (`\"city\"`). PowerShell passed the quotes wrongly, so n8n received invalid JSON. Fix: use `Invoke-RestMethod` with the JSON in single quotes. The same quoting problem also caused `curl: (3) URL rejected`.
  2. **Only the Webhook node ran at first:** I had sent a request but had not executed the rest of the workflow. Fix: click Execute workflow and send the request again, so all nodes run. Check the canvas for green ticks.
  3. **Test webhook returned nothing:** test mode accepts one request per "Listen for test event" click. Fix: click Listen again before each request.

- **Limits and next improvements:**
  - Works only while the laptop and n8n are running (localhost:5678). It is not on the internet.
  - Open-Meteo gives the current temperature only, for one point per city. Okara's coordinates are a city-centre point, not an exact location.
  - Only three cities are supported. A table or a database would scale better than a hard-coded list.
  - Pro Challenge (log each request to a Google Sheet with a timestamp) is not done.

## 4. Links

- LinkedIn post: [add link after posting]
- Demo video: not included (the screenshots show the test results)
- Submitted on the portal: yes

## Screenshots

| File | What it shows | Proves |
|---|---|---|
| screenshots/01-canvas-lahore-full-path.png | Canvas after the Lahore run, all nodes green on the true path | Full flow runs end to end |
| screenshots/02-respond-ok-output-table.png | Respond OK output in table view | Reply has city, temperature, unit, time |
| screenshots/03-respond-ok-output-schema.png | Respond OK output in schema view | Field types are correct |
| screenshots/04-powershell-lahore-karachi-atlantis.png | PowerShell: Lahore and Karachi replies, Atlantis error | All three tests in one window |
| screenshots/05-powershell-karachi-reply.png | PowerShell: Karachi reply (14 °C) | Second city works |
| screenshots/06-powershell-atlantis-400.png | PowerShell: 400 City not supported | Wrong city is rejected |
| screenshots/07-canvas-atlantis-respond-error.png | Canvas after Atlantis, Respond Error green | IF node sends bad input to the error path |
| screenshots/08-error-422-powershell-quoting.png | 422 error from curl with escaped quotes | Error I hit and fixed |
| screenshots/09-powershell-karachi-atlantis-lahore.png | PowerShell run of all three requests | Repeat test run |
| screenshots/10-canvas-karachi-true-path.png | Canvas after Karachi, true path green | Second city takes the true path |
