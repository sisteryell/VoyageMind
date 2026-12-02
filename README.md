# VoyageMind

VoyageMind is an AI-powered travel planning app built with FastAPI and OpenAI. Choose a destination, budget, trip length, and travel style to get ranked city recommendations and day-by-day itineraries. You can also ask follow-up questions or compare two countries.

---

## What it does

- Runs specialist AI agents based on your selected travel styles, or a generic planner when none are selected
- Aggregates the results into ranked city recommendations
- Builds a detailed itinerary for each recommended city
- Lets you ask follow-up questions about your trip
- Compare two countries side by side
- Provides a browser-based interface and a JSON API

---

## Travel Styles

| Style | What the agent focuses on |
|---|---|
| Adventure | Hiking, extreme sports, outdoor activities |
| Relaxation | Spas, beaches, slow-paced retreats |
| Family | Kid-friendly activities, safety, convenience |
| Honeymoon | Romantic spots, fine dining, scenic stays |
| Solo | Budget tips, safe neighbourhoods, solo-friendly experiences |
| Culture | Museums, heritage sites, local history |
| Food | Street food, local restaurants, food markets |
| Nature | National parks, wildlife, scenic landscapes |

If you pick multiple compatible styles, their agents run in parallel and the aggregator combines their recommendations. Solo, family, and honeymoon are mutually incompatible; when conflicting styles are submitted, the first selected style is kept and the response includes a warning.

---

## Project Structure

```
VoyageMind/
├── main.py               # FastAPI app setup
├── routes.py             # API endpoints
├── agents.py             # Agent implementations and travel-style mapping
├── schemas.py            # Request/response models
├── config.py             # Settings from .env
├── exceptions.py         # Custom error classes
├── services.py           # OpenAI client
├── travel_constraints.py # Travel-style compatibility rules
├── controllers/
│   └── travel_controller.py # Request handling
├── models/
│   └── travel_model.py   # Agent orchestration
├── prompts/              # System and user prompts for each agent
├── static/
│   ├── css/
│   ├── js/
│   └── favicon.svg
├── templates/
│   └── index.html        # Browser interface
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/sisteryell/VoyageMind.git
cd VoyageMind
```

**2. Create a virtual environment**
```bash
python -m venv venv
# Windows
.\venv\Scripts\Activate.ps1
# Linux / macOS
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root and add your OpenAI API key and a booking link:
```env
OPENAI_API_KEY=your-openai-api-key
BOOKING_URL=https://your-booking-service.example/holidays
OPENAI_MODEL=gpt-4o-mini
OPENAI_TIMEOUT=60
OPENAI_MAX_RETRIES=3
APP_NAME=VoyageMind
APP_VERSION=2.0.0
DEBUG=false
LOG_LEVEL=INFO
```

`OPENAI_API_KEY` and `BOOKING_URL` are required. Keep `.env` private; it is excluded from version control.

**5. Run the app locally**
```bash
uvicorn main:app --reload
```

Open **http://localhost:8000** in your browser.

FastAPI's interactive API documentation is available at **http://localhost:8000/docs** (and ReDoc at **http://localhost:8000/redoc**).

### Run with Docker Compose

After creating `.env` as described above, start the app with:

```bash
docker compose up --build
```

Open **http://localhost:8000**. Stop the container with `Ctrl+C`.

---

## API Endpoints

### `GET /health`
Returns app status and version. No auth required.

**Response**
```json
{"status": "healthy", "version": "2.0.0"}
```

The version is controlled by `APP_VERSION`.

---

### `POST /plan`
Generate city recommendations and itineraries. Country names are validated and normalized. If `travel_styles` is empty, the generic planner is used.

**Request**
```json
{
  "country": "Japan",
  "budget": "mid",
  "duration": 5,
  "city_count": 2,
  "travel_styles": ["solo", "food"],
  "session_id": null
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `country` | string | — | Destination country (required) |
| `budget` | string | `"mid"` | One of: `budget`, `mid`, `luxury` |
| `duration` | int | 5 | Trip length in days (1–30) |
| `city_count` | int | 2 | Number of cities to recommend (1–3) |
| `travel_styles` | string[] | [] | Styles from: `adventure`, `relaxation`, `family`, `honeymoon`, `solo`, `culture`, `food`, `nature` |
| `session_id` | string \| null | null | Optional session identifier; one is generated when omitted |

**Response**
```json
{
  "country": "Japan",
  "budget": "mid",
  "duration": 5,
  "city_count": 2,
  "travel_styles": ["solo", "food"],
  "style_warnings": [],
  "recommendations": [
    {
      "city": "Tokyo",
      "reason": "Best city for solo food exploration"
    }
  ],
  "itineraries": [
    {
      "city": "Tokyo",
      "days": [
        {
          "day": 1,
          "title": "Arrival and First Bites",
          "activities": ["...", "..."]
        }
      ]
    }
  ],
  "agent_details": {
    "solo": [{"city": "...", "confidence_score": 0.9, "reason": "..."}],
    "food": [{"city": "...", "confidence_score": 0.85, "reason": "..."}]
  },
  "session_id": "voyage-..."
}
```

---

### `POST /chat`
Ask a follow-up question about a country. Pass `recommendations` from a previous `/plan` response to provide trip context.

**Request**
```json
{
  "question": "What is the best time to visit?",
  "country": "Japan",
  "budget": "mid",
  "duration": 7,
  "travel_styles": ["solo"],
  "recommendations": []
}
```

| Field | Type | Description |
|-------|------|-------------|
| `question` | string | Your question (required, max 500 chars) |
| `country` | string | Destination country (required) |
| `budget` | string | One of: `budget`, `mid`, `luxury` (default: `"mid"`) |
| `duration` | int | Trip length in days (1–30; default: 5) |
| `travel_styles` | string[] | Same styles as `/plan` (default: `[]`) |
| `recommendations` | object[] | Optional; recommendations from `/plan` (default: `[]`) |

**Response**
```json
{
  "answer": "The best time to visit Japan is..."
}
```

---

### `POST /compare`
Compare two countries for the selected travel styles. Returns a plan for each country; each plan contains two city recommendations.

**Request**
```json
{
  "country_a": "Japan",
  "country_b": "Thailand",
  "budget": "mid",
  "duration": 10,
  "travel_styles": ["solo"]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `country_a` | string | First destination country (required) |
| `country_b` | string | Second destination country (required) |
| `budget` | string | One of: `budget`, `mid`, `luxury` (default: `"mid"`) |
| `duration` | int | Trip length in days (1–30; default: 5) |
| `travel_styles` | string[] | Same styles as `/plan` (default: `[]`) |

**Response**
```json
{
  "country_a": {
    "country": "Japan",
    "budget": "mid",
    "duration": 10,
    "city_count": 2,
    "travel_styles": ["solo"],
    "recommendations": [...],
    "itineraries": [...],
    "agent_details": {...}
  },
  "country_b": {
    "country": "Thailand",
    "budget": "mid",
    "duration": 10,
    "city_count": 2,
    "travel_styles": ["solo"],
    "recommendations": [...],
    "itineraries": [...],
    "agent_details": {...}
  }
}
```

---

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|--------|-------------|
| `OPENAI_API_KEY` | Yes | — | OpenAI API key |
| `OPENAI_MODEL` | No | `gpt-4o-mini` | Model used for completions |
| `OPENAI_TIMEOUT` | No | `60` | OpenAI request timeout in seconds |
| `OPENAI_MAX_RETRIES` | No | `3` | Maximum OpenAI request attempts |
| `APP_NAME` | No | `VoyageMind` | Application name |
| `APP_VERSION` | No | `2.0.0` | Application version |
| `DEBUG` | No | `false` | Debug setting |
| `LOG_LEVEL` | No | `INFO` | Application log level |
| `BOOKING_URL` | Yes | — | Link used by the booking buttons in the web interface |

---

## How it works

```
User picks country + budget + duration + travel styles
        ↓
Specialist agents run in parallel (one per selected style)
        ↓
Aggregator combines results → ranked city recommendations
        ↓
Itinerary agent builds day-by-day plan for each city
        ↓
Response returned to browser
```

---

## License

MIT