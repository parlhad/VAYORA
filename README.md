# 🌍 VAYORA — Environmental Intelligence AI

### A Domain-Specialized Agentic AI Platform for Air Quality, Environmental Intelligence & Public Health

**Built by:** Pralhad Balaji Jadhav  
**Project:** VAYORA  
**Domain:** Artificial Intelligence | Agentic AI | Environmental Intelligence | Public Health  
**Backend:** Python, FastAPI  
**AI Engine:** Google Gemini  
**Knowledge Retrieval:** LangChain, HuggingFace Embeddings, FAISS  
**Live Data:** WAQI API, OpenWeather API  
**Deployment:** Docker, Docker Compose, Railway deployment work

---
**Live Demo:** [VAYORA Environmental Intelligence](https://vayora-l51s.onrender.com/)

### Front UI
![Front UI](./Image/frontUI.jpg)

### Left Side
![Left Side](./Image/LEFT%20SIDE.jpg)
---
---
# 1. Executive Summary

## 1.1 About VAYORA

VAYORA is an AI-powered environmental intelligence platform designed to transform real-time environmental information into understandable, practical and risk-aware health guidance.

Traditional air-quality applications primarily display numerical AQI values, pollution measurements and weather information. However, users often struggle to understand what those measurements mean for their health and everyday activities.

For example:

- Is it safe to go outside when AQI is 180?
- Should children participate in outdoor sports today?
- How does PM2.5 affect respiratory health?
- Will air pollution become worse tomorrow?
- What precautions should people take during hazardous air-quality conditions?

VAYORA addresses this problem by combining live environmental data, deterministic health-risk assessment, knowledge retrieval and AI-powered reasoning.

Instead of simply displaying environmental measurements, VAYORA processes the information through a structured decision pipeline and generates understandable, context-aware environmental health advisories.

The platform combines:

- Live Air Quality Index (AQI) intelligence.
- Current weather and environmental information.
- Short-term pollution and weather forecasting.
- Domain-specific Retrieval-Augmented Generation (RAG).
- Agent-based reasoning and decision-making.
- Rule-based health-risk assessment.
- Multilingual AI responses.
- Session-based conversational context.
- Safety and response-style controls.

**Core philosophy:**

> VAYORA does not simply tell users what the environmental conditions are. It helps them understand what those conditions mean and what actions they should consider.

## 1.2 Problem Statement

Air pollution is a significant environmental and public-health challenge, particularly in densely populated urban areas.

Although environmental monitoring platforms provide access to AQI measurements, pollutant concentrations and weather information, there is a gap between receiving environmental data and understanding its practical health implications.

Existing solutions often have the following limitations:

1. **Data without interpretation:** Users receive AQI numbers without sufficient explanation of their health implications.
2. **Limited personalization:** Environmental information is not always translated into guidance for vulnerable groups.
3. **Disconnected information:** AQI, weather, forecasts and health knowledge are often presented separately.
4. **Generic AI responses:** General-purpose AI systems may generate environmental or health-related information without sufficient domain grounding.
5. **Lack of safety enforcement:** AI-generated recommendations should not freely override deterministic environmental risk assessments.
6. **Limited conversational continuity:** Users need to repeat their location and context when asking follow-up questions.

## 1.3 Proposed Solution

VAYORA addresses these challenges through a domain-specialized AI architecture.

The system follows this workflow:

1. Accepts a user's environmental or health-related query.
2. Identifies the intent and extracts the relevant location.
3. Determines whether live environmental data is required.
4. Retrieves AQI and weather information from external APIs.
5. Evaluates environmental conditions using deterministic logic.
6. Retrieves relevant information from a curated knowledge base.
7. Passes structured context to the Gemini AI engine.
8. Determines the appropriate response style and urgency.
9. Generates an understandable advisory.
10. Returns the result through the application interface.

The architecture separates verified environmental measurements, deterministic risk decisions, retrieved knowledge and AI-generated explanations.

This separation reduces dependence on unrestricted LLM reasoning for safety-sensitive decisions.

---

# 2. Product Capabilities & Features

## 2.1 Live AQI Intelligence

VAYORA retrieves air-quality information using the World Air Quality Index (WAQI) API.

The system processes environmental measurements and interprets them through a deterministic health-logic layer.

### Capabilities

- Retrieve current AQI information for supported cities and monitoring stations.
- Retrieve available pollutant measurements.
- Identify the monitoring station and observation information when supplied.
- Categorize air-quality conditions.
- Determine environmental risk and urgency.
- Generate understandable health precautions.
- Provide guidance for sensitive population groups.
- Distinguish recently cached information from freshly retrieved information.

### AQI Interpretation

The health-logic layer categorizes AQI measurements into different risk levels.

| AQI Range | Category | General Interpretation |
|---|---|---|
| 0–50 | Good | Minimal environmental risk |
| 51–100 | Moderate | Generally acceptable |
| 101–150 | Unhealthy for Sensitive Groups | Sensitive individuals require precautions |
| 151–200 | Unhealthy | Increased health precautions |
| 201–300 | Very Unhealthy | Serious health concern |
| 301+ | Hazardous | Critical environmental conditions |

The categories and recommendations are generated by the deterministic `health_logic.py` module.

**Important:** These are the application's implemented classification rules. They should be validated against the selected AQI standard before being presented as official medical or regulatory guidance.

## 2.2 Environmental Health Intelligence

VAYORA translates environmental measurements into practical health-related information.

Examples include:

- Understanding the health implications of high AQI.
- Explaining the effects of PM2.5 and PM10.
- Identifying sensitive population groups.
- Providing pollution-exposure precautions.
- Explaining outdoor activity restrictions.
- Offering indoor air-quality improvement suggestions.

The system uses deterministic risk assessment to establish the environmental context before generating natural-language explanations.

## 2.3 Knowledge & Question Answering — RAG

VAYORA includes a domain-specific knowledge retrieval system.

Users can ask questions such as:

- What is PM2.5?
- How does air pollution affect the lungs?
- What causes smog?
- How can indoor air quality be improved?
- What precautions should people take during high pollution?
- What is the difference between PM10 and PM2.5?

Instead of depending exclusively on the language model's internal knowledge, the application retrieves relevant information from its curated environmental knowledge base.

The retrieved information is passed to Gemini as supporting context.

## 2.4 Weather Intelligence

VAYORA integrates OpenWeather services to retrieve weather information.

The weather service supports:

- City-based location resolution.
- Temperature.
- Humidity.
- Wind speed.
- Weather descriptions.
- Additional atmospheric information when available.

The weather-logic layer interprets available environmental conditions and produces contextual insights.

For example, wind, humidity and temperature can be considered when explaining environmental conditions.

The system should avoid presenting a single weather measurement as proof of the cause of pollution.

## 2.5 Forecast & Environmental Trends

The forecasting service uses OpenWeather's forecast and air-pollution endpoints.

It retrieves available forecast information and processes it to provide short-term environmental context.

The implementation distinguishes between:

- Current WAQI AQI measurements.
- OpenWeather's air-pollution forecast index.
- Weather forecast measurements.

**Important:** OpenWeather's pollution index uses a different scale from the WAQI AQI scale. The two values must not be treated as interchangeable.

VAYORA keeps these data sources separate rather than inventing an unsupported conversion.

## 2.6 Multilingual Communication

The agent supports the following response-language identifiers:

| Identifier | Language |
|---|---|
| `en` | English |
| `hi` | Hindi |
| `hinglish` | Hinglish |
| `mr` | Marathi |

Language instructions are supplied to the AI agent so that environmental explanations can be communicated in a more accessible format.

## 2.7 Response Modes

VAYORA supports three response modes.

| Mode | Purpose |
|---|---|
| Balanced | Normal, concise and understandable guidance |
| Deep | More detailed environmental explanation |
| Emergency | Direct and safety-focused communication |

The decision layer considers environmental risk before the requested response mode.

A high-risk condition should not be communicated as an ordinary low-urgency situation merely because the user selected a less urgent response style.

## 2.8 Conversational Context

VAYORA includes a session-memory module designed to retain useful conversational information.

The memory layer supports:

- Previously selected city.
- Last known AQI information.
- Conversation history.
- Previous environmental context.
- Follow-up question handling.

The session-memory implementation supports Redis with a local in-memory fallback.

The current implementation defines a one-hour session TTL and a maximum history of ten turns.

---

# 3. System Architecture

## 3.1 High-Level Architecture

VAYORA follows a modular, layered architecture in which the frontend, API layer, agent modules, environmental services, knowledge-retrieval system and external data providers work together.

```text
                 ┌──────────────────────────┐
                 │        USER              │
                 │ Environmental Questions  │
                 └────────────┬─────────────┘
                              │
                              ▼
                 ┌──────────────────────────┐
                 │      FRONTEND            │
                 │ HTML / CSS / JavaScript  │
                 │                          │
                 │ Chat Interface           │
                 │ Location Selection       │
                 │ Language & Response Mode │
                 └────────────┬─────────────┘
                              │ HTTP Request
                              ▼
                 ┌──────────────────────────┐
                 │      FASTAPI API         │
                 │                          │
                 │ Request Validation       │
                 │ Endpoint Management      │
                 │ Application Orchestration│
                 └────────────┬─────────────┘
                              │
                              ▼
                 ┌──────────────────────────┐
                 │      INTENT ROUTER       │
                 │                          │
                 │ AQI / Weather            │
                 │ Forecast / Health        │
                 │ Environmental Knowledge  │
                 │ General Conversation     │
                 └────────────┬─────────────┘
                              │
                              ▼
              ┌─────────────────────────────────┐
              │       AGENT PROCESSING          │
              │                                 │
              │   VayoraState                   │
              │   Reasoning                     │
              │   Decision                      │
              │   Session Memory                │
              │   VAYORA Agent                  │
              └───────────────┬─────────────────┘
                              │
               ┌──────────────┼────────────────┐
               │              │                │
               ▼              ▼                ▼
       ┌─────────────┐ ┌─────────────┐ ┌──────────────┐
       │ AQI SERVICE │ │ WEATHER     │ │ RAG ENGINE   │
       │             │ │ SERVICES    │ │              │
       │ WAQI API    │ │ OpenWeather │ │ LangChain    │
       │ Cache       │ │ Forecast    │ │ MiniLM       │
       │ Pollutants  │ │ Weather     │ │ FAISS        │
       └──────┬──────┘ └──────┬──────┘ └──────┬───────┘
              │              │                │
              └──────────────┼────────────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │ DETERMINISTIC        │
                  │ HEALTH & RISK LOGIC  │
                  │                      │
                  │ AQI Category         │
                  │ Risk Level           │
                  │ Urgency              │
                  │ Health Precautions   │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │ GEMINI AI ENGINE     │
                  │                      │
                  │ Structured Context   │
                  │ Knowledge Grounding  │
                  │ Natural Language     │
                  │ Multilingual Output  │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │ RESPONSE DECISION    │
                  │ & SAFETY CONTROLS    │
                  │                      │
                  │ Risk-aware Tone       │
                  │ Response Mode         │
                  │ Uncertainty Handling  │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │ STRUCTURED RESPONSE  │
                  │                      │
                  │ Reply                 │
                  │ AQI                   │
                  │ Category              │
                  │ City                  │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │ FRONTEND DISPLAY     │
                  └──────────────────────┘
```

## 3.2 Architectural Design Principles

### Separation of Responsibilities

Each major component is responsible for a specific task.

- API layer handles incoming requests and coordinates processing.
- Intent router identifies what the user is asking.
- Environmental services retrieve external information.
- Health logic determines AQI classifications.
- Reasoning evaluates environmental risk.
- Decision module determines communication strategy.
- RAG retrieves supporting domain knowledge.
- Gemini generates natural-language explanations.
- Session memory provides conversational context.

### Deterministic Decisions Before Generative Responses

VAYORA does not rely entirely on Gemini to decide environmental risk.

The AQI classification and risk-assessment modules establish structured information that is subsequently supplied to the language model.

### External Data Separation

Live environmental measurements are kept separate from retrieved educational knowledge and AI-generated explanations.

This prevents the language model from treating a retrieved document as a live environmental measurement.

### Graceful Degradation

The system includes fallback mechanisms for selected external-service and session-memory failures.

Missing or unavailable information should be communicated rather than fabricated.

---

# 4. Agent Architecture & Internal Processing

## 4.1 Intent Router

**File:** `app/agents/intent_router.py`

The intent router is responsible for understanding the user's query and determining which processing path should be followed.

It uses keyword matching, regular expressions and city extraction.

### Supported Intent Categories

| Intent | Purpose |
|---|---|
| `CITY_AQI_NOW` | Current AQI-related requests |
| `CITY_AQI_FORECAST` | Future environmental or forecast requests |
| `ENVIRONMENT_KNOWLEDGE` | Environmental knowledge questions |
| `HEALTH_ADVICE` | Health and precaution-related questions |
| `CITY_REQUIRED` | Queries requiring a location |
| `GENERAL_CHAT` | Greetings and general conversation |
| `WEATHER_QUERY` | Weather-related requests |

The implementation includes keyword groups for AQI, weather, health, environmental topics, forecast expressions and everyday conversation.

### City Extraction

The router uses regular-expression patterns to identify city names from natural-language queries.

It also includes:

- City-name cleaning.
- Invalid city-word filtering.
- Basic city-length validation.
- Time-query detection.

### Example

User:

`What is the AQI in Delhi today?`

Processing:

```text
User Query
    ↓
Keyword Detection
    ↓
AQI Intent Identified
    ↓
City Extraction
    ↓
City = Delhi
    ↓
Intent = CITY_AQI_NOW
    ↓
API Processing
```

## 4.2 Shared Agent State

**File:** `app/agents/state.py`

VAYORA defines a shared state structure using Python's `TypedDict`.

The `VayoraState` structure represents information that can move through the agent-processing workflow.

It includes:

- Session identifier.
- User message.
- Detected intent.
- Response mode.
- Response language.
- Time scope.
- Location and coordinates.
- AQI measurements.
- Pollutant information.
- Monitoring station.
- Environmental observations.
- Risk assessment.
- Retrieved knowledge.
- Response decisions.
- Conversation context.

### Why Shared State Matters

Without a common state structure, each component would need to manage unrelated information independently.

A shared state makes it easier to maintain a consistent representation of the user's request and the data collected during processing.

It also separates live environmental data from AI-generated text.

**Implementation note:** `VayoraState` is a typed data structure, not by itself proof that a LangGraph execution graph is running. The documented architecture should distinguish the current dictionary-based agent pipeline from any future graph-based orchestration.

## 4.3 Reasoning Engine

**File:** `app/agents/reasoning.py`

The reasoning module provides deterministic environmental risk assessment.

Its main function is:

```python
assess_risk(aqi)
```

### Processing Responsibilities

1. Receives an AQI value.
2. Validates and normalizes the value.
3. Calls the authoritative AQI interpretation function.
4. Extracts the category and risk level.
5. Determines urgency and related risk information.
6. Returns a structured risk decision.

The reasoning module does not independently call Gemini or generate AQI values.

### Why It Is Important

An LLM can generate fluent explanations, but environmental risk classifications should not depend solely on free-form text generation.

The reasoning layer establishes a structured risk assessment before natural-language generation.

## 4.4 Decision Engine

**File:** `app/agents/decision.py`

The decision module determines how VAYORA should communicate the result.

It considers three major factors:

1. Environmental risk.
2. User-selected response mode.
3. Detected intent.

### Decision Responsibilities

- Determine response tone.
- Determine explanation depth.
- Set communication priority.
- Decide whether live information should be included.
- Decide whether health guidance is required.
- Include weather context when appropriate.
- Communicate uncertainty.

### Example

```text
AQI Assessment
      ↓
Risk = High
      ↓
Decision Engine
      ↓
Tone = Calm and Direct
      ↓
Priority = Safety-focused
      ↓
Gemini Response Generation
```

The decision engine controls the communication strategy; it does not independently establish the AQI value.

## 4.5 Session Memory

**File:** `app/agents/session_memory.py`

The session-memory module provides conversational continuity.

### Storage Design

```text
             Session Request
                    │
                    ▼
              Memory Layer
                    │
             ┌──────┴──────┐
             │             │
             ▼             ▼
           Redis       Local Memory
             │             │
             └──────┬──────┘
                    │
                    ▼
              Session Context
```

### Redis Integration

Redis is used when a connection is available.

The implementation includes:

- Connection testing.
- Session-key generation.
- JSON-based session storage.
- Expiration using a one-hour TTL.
- Retrieval of the last city.
- Retrieval of previous AQI information.
- Conversation-history handling.

### Local Fallback

When Redis is unavailable, the module uses a local in-memory dictionary.

This allows the application to continue operating without a Redis connection, although in-memory information is not persistent across application restarts.

## 4.6 Main VAYORA Agent

**File:** `app/agents/vayora_agent.py`

The main agent connects the deterministic processing components with the Gemini language model.

It receives structured environmental information and generates the final explanation.

### Responsibilities

- Maintain VAYORA's system identity.
- Apply language-specific instructions.
- Use environmental context.
- Incorporate retrieved knowledge.
- Consider risk-assessment results.
- Apply response-style decisions.
- Maintain appropriate uncertainty.
- Prevent unsupported environmental claims.
- Generate natural-language responses.

### Important Prompt Rules

The agent's system instructions explicitly establish that:

1. AQI values must not be invented.
2. WAQI AQI must not be modified by the LLM.
3. OpenWeather's 1–5 pollution index must not be confused with WAQI's AQI scale.
4. Unavailable forecast data must be acknowledged.
5. Deterministic AQI decisions must not be overridden.
6. Retrieved knowledge must not be confused with live measurements.
7. The system must not claim to diagnose medical conditions.
8. Incomplete information must be communicated honestly.

These instructions are an important part of VAYORA's domain-specific AI design.

---

# 5. Retrieval-Augmented Generation (RAG) Architecture

## 5.1 Why RAG Was Introduced

General-purpose LLMs can explain environmental topics, but relying entirely on model-generated knowledge is not sufficient for a domain-specialized environmental assistant.

RAG allows VAYORA to retrieve relevant information from a controlled knowledge base and provide it as contextual information to Gemini.

This improves domain relevance and makes responses more closely connected to the available source material.

## 5.2 RAG Components

| Component | Technology | Responsibility |
|---|---|---|
| Knowledge source | `health_guidelines.txt` | Domain-specific information |
| Text splitting | LangChain | Divide documents into chunks |
| Embeddings | HuggingFace MiniLM | Convert text into vectors |
| Vector database | FAISS | Store and search vectors |
| Retrieval | Similarity search | Find relevant knowledge |
| Generation | Gemini | Explain retrieved information |

## 5.3 RAG Processing Pipeline

```text
      health_guidelines.txt
               │
               ▼
       Document Loading
               │
               ▼
        Text Cleaning
               │
               ▼
    Recursive Character
       Text Splitter
               │
        ┌──────┴──────┐
        │             │
        ▼             ▼
   Chunk Size      Overlap
    600 chars      80 chars
        │             │
        └──────┬──────┘
               │
               ▼
      HuggingFace Embeddings
               │
      all-MiniLM-L6-v2
               │
               ▼
        Vector Generation
               │
               ▼
          FAISS Index
               │
               ▼
       Semantic Retrieval
               │
               ▼
       Relevant Knowledge
               │
               ▼
       Gemini Context Input
               │
               ▼
       Natural Language Answer
```

## 5.4 Document Processing

**File:** `app/rag/ingest.py`

The RAG module uses LangChain's `RecursiveCharacterTextSplitter`.

The current implementation configures:

```python
chunk_size = 600
chunk_overlap = 80
```

The text splitter divides the source document into smaller, overlapping sections.

The overlap helps retain context between neighboring chunks.

## 5.5 Embedding Model

VAYORA uses:

`sentence-transformers/all-MiniLM-L6-v2`

The model converts text chunks into numerical vector representations.

These vectors allow the application to retrieve semantically related information rather than relying only on exact keyword matches.

The implementation uses normalized embeddings and CPU execution.

## 5.6 FAISS Vector Store

FAISS is used to store and search the generated embeddings.

The implementation:

- Checks whether an existing index is available.
- Loads an existing index when present.
- Builds embeddings when a new index is required.
- Creates a FAISS vector store.
- Saves the generated index locally.
- Reuses the loaded vector store during the application lifecycle.

Index location:

```text
app/data/faiss_index/
```

The current ingestion module uses local persistence.

**Security consideration:** Loading a serialized FAISS index with dangerous deserialization enabled should only be done with trusted, controlled index files.

## 5.7 Knowledge Retrieval

When a user asks a question, the system searches the vector store for relevant information.

The retrieved chunks are passed to the Gemini agent as supporting context.

The documented original retrieval design uses a top-three similarity search.

The final explanation is generated using the retrieved information and the remaining structured application context.

---

# 6. External API Integrations

## 6.1 WAQI API — Air Quality Data

**Service file:** `app/services/aqi_service.py`

WAQI provides air-quality information from monitoring stations.

VAYORA uses this service to obtain:

- AQI measurements.
- Available pollutant information.
- Station information.
- Location information.
- Observation metadata.

### Caching Strategy

The AQI service includes an in-memory cache.

```python
CACHE_TTL = 15 * 60
```

This represents a 15-minute cache lifetime.

### Why Caching Was Implemented

- Reduces unnecessary external API requests.
- Avoids repeatedly requesting the same city's information.
- Helps manage API usage.
- Improves repeated-query performance.

Cached data is marked so that the application can distinguish a cached response from a newly fetched observation.

## 6.2 OpenWeather API — Current Weather

**Service file:** `app/services/weather_service.py`

The weather service resolves a city into geographical coordinates and retrieves current weather information.

The implementation includes:

1. Input validation.
2. API-key validation.
3. City geocoding.
4. Coordinate extraction.
5. Current weather retrieval.
6. Error handling.
7. Structured weather information.

## 6.3 OpenWeather API — Forecast

**Service file:** `app/services/aqi_forecast.py`

The forecasting service uses OpenWeather endpoints for:

- Geocoding.
- Air-pollution forecasts.
- Weather forecasts.
- Temperature.
- Humidity.
- Wind.
- Cloud information.
- Precipitation information.

It uses coordinates to request location-specific environmental information.

### Data Integrity

WAQI AQI and OpenWeather's pollution forecast index are separate measurements.

VAYORA maintains that distinction in its agent instructions and forecast service.

## 6.4 Weather Interpretation

**Service file:** `app/services/weather_logic.py`

This module analyzes available weather and pollutant information.

It can:

- Extract numerical environmental values.
- Interpret weather context.
- Generate cautious environmental insights.
- Use available OpenWeather information.
- Fall back to existing WAQI IAQI measurements when appropriate.

It does not determine the authoritative AQI category. That responsibility remains with `health_logic.py`.

---

# 7. Backend Architecture & API

## 7.1 Backend Framework

VAYORA uses FastAPI as its Python backend framework.

FastAPI is responsible for:

- Receiving HTTP requests.
- Validating request data using Pydantic.
- Exposing application endpoints.
- Coordinating application services.
- Serving frontend files.
- Returning structured responses.

The application is designed to run using Uvicorn.

## 7.2 Main Application

**File:** `app/api.py`

The API module is the central application entry point.

It imports the agent, environmental services, health logic and RAG components.

The inspected implementation:

- Initializes the FastAPI application.
- Configures CORS.
- Mounts static frontend files.
- Loads the RAG knowledge base.
- Serves the frontend.
- Exposes the chat endpoint.
- Exposes the advisory endpoint.
- Coordinates environmental data processing.

## 7.3 API Endpoints

### POST `/vayora/chat`

Main conversational endpoint.

**Request:**

```json
{
  "message": "What is the AQI in Delhi today?",
  "mode": "balanced",
  "language": "en"
}
```

**Parameters:**

| Field | Description |
|---|---|
| `message` | User's question |
| `mode` | balanced, deep or emergency |
| `language` | en, hi, hinglish or mr |

**Response example:**

```json
{
  "reply": "Air quality information and health guidance...",
  "aqi": 187,
  "category": "Unhealthy",
  "city": "Delhi"
}
```

The values above illustrate the response structure, not a live environmental observation.

### GET `/vayora/advisory`

Returns an environmental advisory for a specified city.

**Example:**

```http
GET /vayora/advisory?city=Delhi&mode=balanced
```

The inspected API implementation returns an advisory response containing the available reply, AQI, category and city.

### API Documentation

FastAPI automatically provides interactive API documentation.

```text
http://127.0.0.1:8000/docs
```

OpenAPI documentation:

```text
http://127.0.0.1:8000/openapi.json
```

---

# 8. Frontend Architecture & User Experience

## 8.1 Technology

The frontend uses:

- HTML5.
- CSS3.
- JavaScript.
- Fetch API for backend communication.
- Browser session storage for authentication-session information.

The frontend is served by FastAPI as a static application.

## 8.2 User Interface

The interface is designed around an environmental intelligence assistant.

Its visible interface includes:

- VAYORA branding.
- Navigation bar.
- Language selection.
- Response-mode selection.
- Location selection.
- City search.
- Map control.
- Side navigation drawer.
- Conversational interface.

## 8.3 Frontend JavaScript

**File:** `frontend/app.js`

The main JavaScript module handles application-side interactions.

The inspected code includes:

- Authentication-session handling.
- Token storage in `sessionStorage`.
- User-session display.
- Login/logout UI handling.
- Conversation-history operations.
- Frontend API communication.
- Environmental chat interactions.

The authentication-related frontend code stores the access token and user information for the current browser tab/session.

This client-side implementation should be distinguished from verification of the complete server-side authentication flow.

## 8.4 Visual Design

**File:** `frontend/style.css`

The application uses a dark environmental-intelligence visual theme.

### Design Characteristics

- Dark navy background.
- Cyan accent colors.
- High-contrast typography.
- Fixed navigation bar.
- Responsive layout elements.
- Drawer-based navigation.
- Interactive controls.
- Environmental dashboard styling.

The CSS uses reusable variables for background, text, borders and accent colors.

The intention is to provide an interface that feels like an environmental monitoring and intelligence platform rather than a basic chat page.

---

# 9. Authentication, Database & Infrastructure

## 9.1 Authentication Dependencies

The current dependency configuration includes:

- PyJWT.
- pwdlib with Argon2 support.

The frontend contains authentication-session handling.

These components indicate an authentication implementation direction, but the complete server-side registration, login, token verification and authorization routes must be verified before treating the authentication system as fully operational.

## 9.2 Database Dependencies

The repository includes:

- SQLAlchemy.
- psycopg.
- PostgreSQL 16 in Docker Compose.

These technologies provide the foundation for relational database integration.

### Database Infrastructure

The Docker Compose configuration defines a PostgreSQL service.

```text
Application
     │
     ▼
PostgreSQL
     │
     ▼
Persistent Docker Volume
```

The Compose configuration exposes PostgreSQL on host port `5433`, mapped to container port `5432`.

**Important implementation boundary:** The presence of PostgreSQL configuration and SQLAlchemy dependencies does not establish that all user, conversation and application data are successfully persisted. Database models, migrations, connection initialization and actual CRUD routes must be verified separately.

## 9.3 Docker Configuration

**File:** `Dockerfile`

The repository contains a Docker configuration based on:

```dockerfile
FROM python:3.11-slim
```

It:

1. Creates an application working directory.
2. Copies the dependency file.
3. Installs Python packages.
4. Copies application files.
5. Exposes port 8000.
6. Starts the application through Uvicorn.

The Docker configuration installs CPU-oriented PyTorch dependencies.

## 9.4 Docker Compose

**File:** `docker-compose.yml`

The inspected Compose configuration defines:

- PostgreSQL 16.
- Database environment variables.
- Database port mapping.
- Persistent database storage.
- PostgreSQL health checks.

The database password currently shown in the development Compose configuration must be replaced with a secure environment-based value before production use.

## 9.5 Railway Deployment

Railway has been used as a deployment target during VAYORA development.

The application requires external configuration for its data providers and AI service.

A database initialization issue has also been encountered during deployment:

```text
relation "users" does not exist
```

This indicates that the expected database table was unavailable in the deployed database at the time of the error.

Database schema initialization and migration management must be verified before declaring the deployment fully operational.

---

# 10. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.11 | Backend development |
| Backend Framework | FastAPI | REST API and application orchestration |
| ASGI Server | Uvicorn | Application execution |
| Data Validation | Pydantic | Request validation |
| LLM | Google Gemini | Natural-language generation |
| AI SDK | google-genai | Gemini integration |
| Agent Architecture | Modular Python agents | Intent, reasoning and decisions |
| State Management | TypedDict | Shared agent state |
| RAG Framework | LangChain | Document processing and retrieval |
| Text Splitting | RecursiveCharacterTextSplitter | Document chunking |
| Embedding Model | all-MiniLM-L6-v2 | Semantic vector generation |
| Vector Database | FAISS | Similarity search |
| Embedding Library | Sentence Transformers | Text embeddings |
| AQI Provider | WAQI | Live air-quality information |
| Weather Provider | OpenWeather | Weather and forecast data |
| Session Memory | Redis | Session context storage |
| Fallback Storage | Python dictionary | Local session-memory fallback |
| Frontend | HTML5 | Application structure |
| Styling | CSS3 | Visual design |
| Frontend Logic | JavaScript | User interactions |
| Database Infrastructure | PostgreSQL | Relational database foundation |
| ORM | SQLAlchemy | Database interaction foundation |
| Database Driver | psycopg | PostgreSQL connectivity |
| Authentication | PyJWT | JWT-related functionality |
| Password Hashing | Argon2 via pwdlib | Password security foundation |
| Containerization | Docker | Application packaging |
| Local Infrastructure | Docker Compose | Supporting services |

---

# 11. Project Directory Structure

The repository is organized around the backend application, frontend interface and supporting deployment files.

```text
VAYORA/
│
├── app/
│   │
│   ├── agents/
│   │   ├── intent_router.py
│   │   ├── vayora_agent.py
│   │   ├── state.py
│   │   ├── reasoning.py
│   │   ├── decision.py
│   │   └── session_memory.py
│   │
│   ├── services/
│   │   ├── aqi_service.py
│   │   ├── health_logic.py
│   │   ├── weather_logic.py
│   │   ├── aqi_forecast.py
│   │   └── weather_service.py
│   │
│   ├── rag/
│   │   └── ingest.py
│   │
│   ├── data/
│   │   ├── health_guidelines.txt
│   │   └── faiss_index/
│   │
│   └── api.py
│
├── frontend/
│   ├── index.html
│   ├── app.js
│   └── style.css
│
├── scripts/
│
├── .vscode/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .dockerignore
├── .gitignore
├── main.py
├── list_models.py
└── README.md
```

*Note: The tree documents the main application modules. The repository also contains other root-level files. Generated index files and local configuration files may differ between development and deployment environments.*

## 11.1 Important Module Responsibilities

| Module | Responsibility |
|---|---|
| `api.py` | FastAPI application and request orchestration |
| `intent_router.py` | Query classification and city extraction |
| `vayora_agent.py` | Gemini-powered response generation |
| `state.py` | Shared agent-state definition |
| `reasoning.py` | Deterministic risk assessment |
| `decision.py` | Response-style and urgency decisions |
| `session_memory.py` | Conversational context storage |
| `aqi_service.py` | WAQI integration and caching |
| `health_logic.py` | AQI classification and health guidance |
| `weather_logic.py` | Environmental interpretation |
| `aqi_forecast.py` | Forecast retrieval and processing |
| `weather_service.py` | Current weather integration |
| `ingest.py` | RAG ingestion and FAISS retrieval |
| `health_guidelines.txt` | Curated knowledge source |
| `index.html` | Frontend structure |
| `app.js` | Frontend application logic |
| `style.css` | UI styling |

---

# 12. Complete Application Workflow

Consider the following example:

**User query:**

"What is the AQI in Delhi today, and is it safe to go jogging?"

### Step 1 — User Input

The user submits a question through the frontend.

### Step 2 — API Request

The frontend sends a request to:

```http
POST /vayora/chat
```

The request contains the message, response mode and language.

### Step 3 — Intent Classification

The intent router identifies:

```text
Intent: CITY_AQI_NOW
City: Delhi
Time Scope: Now
```

### Step 4 — Environmental Data Retrieval

The AQI service requests current information from WAQI.

The service checks its local cache and retrieves the available environmental measurements.

### Step 5 — Health Assessment

The AQI value is passed to `health_logic.py`.

The system determines:

- AQI category.
- Risk level.
- Urgency.
- Mask requirement.
- Outdoor activity guidance.
- Sensitive population groups.

### Step 6 — Weather Analysis

The application can obtain weather context and analyze the available atmospheric information.

### Step 7 — Knowledge Retrieval

The RAG engine searches the FAISS index for relevant environmental and health information.

### Step 8 — Agent Reasoning

The reasoning and decision components establish the risk context and communication strategy.

### Step 9 — Gemini Generation

The structured environmental context and retrieved knowledge are supplied to the Gemini agent.

Gemini generates the natural-language explanation.

### Step 10 — Response Delivery

The API returns the response to the frontend.

Example response structure:

```json
{
  "reply": "Air-quality information and relevant outdoor precautions...",
  "aqi": 187,
  "category": "Unhealthy",
  "city": "Delhi"
}
```

The frontend displays the response to the user.

---

# 13. Installation & Local Setup

## 13.1 Prerequisites

Install the following:

- Python 3.11 or later.
- pip.
- Git.
- Docker (optional, for PostgreSQL infrastructure).
- API credentials for the required external services.

## 13.2 Clone the Repository

```bash
git clone https://github.com/parlhad/VAYORA.git

cd VAYORA
```

## 13.3 Create a Virtual Environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

## 13.4 Install Dependencies

```bash
pip install -r requirements.txt
```

The project uses CPU-oriented PyTorch and FAISS dependencies.

## 13.5 Environment Configuration

Create a `.env` file in the project root.

Example configuration:

```env
# Google Gemini
GOOGLE_API_KEY=your_google_api_key

# WAQI
WAQI_TOKEN=your_waqi_token

# OpenWeather
OPENWEATHER_KEY=your_openweather_api_key

# Redis (optional)
REDIS_HOST=localhost
REDIS_PORT=6379

# Database (if the database-backed features are enabled)
DATABASE_URL=your_postgresql_connection_string

# Authentication (if enabled)
JWT_SECRET_KEY=your_secure_random_secret
```

Use the exact variable names expected by the corresponding modules.

Never commit real API keys, database passwords or JWT secrets to GitHub.

**Configuration note:** The current README should not instruct users to copy `.env.example` until that file is actually included in the repository.

## 13.6 Start PostgreSQL Using Docker Compose

```bash
docker compose up -d postgres
```

Check the container:

```bash
docker compose ps
```

## 13.7 Start the Backend

```bash
uvicorn app.api:app --reload
```

Application:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

## 13.8 Run the Docker Container

Build:

```bash
docker build -t vayora .
```

Run:

```bash
docker run -p 8000:8000 --env-file .env vayora
```

The Docker image requires the environment variables and application dependencies to be configured correctly.

---

# 14. Bug Fixes, Reliability & Stability

VAYORA's development has focused on making environmental intelligence more reliable and handling incomplete or unavailable data.

The following mechanisms are represented in the inspected implementation.

## 14.1 AQI Cache Improvements

The AQI service uses a 15-minute cache.

The implementation also records cache metadata, allowing callers to distinguish cached information from a newly fetched result.

## 14.2 Invalid City Handling

The intent router includes:

- City-name cleaning.
- Invalid-word filtering.
- Minimum city-name length validation.
- Basic location extraction safeguards.

This reduces the chance of treating ordinary query words such as "today", "weather" or "forecast" as city names.

## 14.3 Missing Environmental Information

The AQI interpretation layer handles invalid or unavailable values.

Instead of automatically assigning a normal AQI category, it returns an unknown status and an unavailable-data message.

## 14.4 External API Error Handling

The weather and AQI service modules include validation and error-handling paths.

Examples include:

- Missing API keys.
- Invalid city input.
- City not found.
- Missing coordinates.
- Unavailable external responses.
- HTTP request failures.

## 14.5 Redis Failure Handling

The session-memory module attempts to connect to Redis.

If Redis is unavailable, it falls back to local in-memory storage.

This allows selected session operations to continue, but it does not provide cross-process or restart persistence.

## 14.6 AI Data-Integrity Rules

The Gemini system instructions explicitly prevent unsupported environmental claims.

This includes maintaining the distinction between current AQI, forecast information and retrieved educational knowledge.

---

# 15. Delta Report — Project Changes & Improvements

## Baseline and Target Information

| Field | Value |
|---|---|
| Repository | `parlhad/VAYORA` |
| Baseline | Earlier project implementation; exact commit not supplied |
| Target | Current publicly inspected `main` branch |
| Comparison Method | Current source inspection and documented architecture |
| Exact Commit Range | Not established |

**Important:** This section documents the architectural capabilities and improvements represented by the inspected repository. It is not a verified commit-by-commit diff because the baseline commit and raw Git history were not supplied.

## 15.1 Executive Summary

VAYORA has evolved beyond a basic environmental information interface into a modular environmental intelligence application.

The architecture combines external environmental data, deterministic risk assessment, semantic knowledge retrieval and LLM-based explanation.

The most important architectural improvements are:

1. **Modular agent design:** Separate modules for intent classification, reasoning, response decisions, shared state and conversational memory.
2. **Grounded AI generation:** Integration of FAISS-based RAG with MiniLM embeddings and a curated environmental knowledge source.
3. **Deterministic health assessment:** AQI interpretation and risk decisions are handled separately from Gemini generation.
4. **Environmental data integration:** WAQI and OpenWeather provide different types of live and forecast information.
5. **Reliability mechanisms:** Local AQI caching, input validation and Redis-to-memory fallback improve selected failure scenarios.

## 15.2 New Features & Enhancements

| Area | Capability / Enhancement | Value |
|---|---|---|
| Intent Routing | Keyword-based intent classification and city extraction | Routes questions to relevant processing paths |
| Agent State | Shared `VayoraState` structure | Organizes environmental and conversational context |
| Reasoning | Deterministic risk assessment | Reduces reliance on unrestricted AI decisions |
| Decision Engine | Risk-aware response-style selection | Improves response consistency |
| RAG | LangChain, MiniLM and FAISS | Adds domain-specific retrieval |
| AQI Service | WAQI integration and caching | Retrieves environmental measurements efficiently |
| Weather Service | OpenWeather integration | Adds atmospheric context |
| Forecast Service | Weather and pollution forecast retrieval | Supports future environmental analysis |
| Session Memory | Redis and local fallback | Enables conversational continuity |
| Multilingual AI | English, Hindi, Hinglish and Marathi | Improves accessibility |
| Frontend | Location, language and mode controls | Improves interaction |
| Infrastructure | Docker and PostgreSQL configuration | Establishes container and database infrastructure |
| Authentication Foundation | JWT and Argon2 dependencies, frontend session handling | Supports account-management development |

## 15.3 Bug Fixes & Stability

The inspected implementation includes the following reliability mechanisms:

- Invalid AQI values are handled without inventing a classification.
- City extraction uses validation and a blocklist.
- Missing city information can trigger a location-required response.
- AQI requests use a cache with explicit metadata.
- Redis connection failure triggers a local-memory fallback.
- Missing OpenWeather credentials return an availability error.
- Missing geocoding results are handled.
- Gemini instructions prohibit fabricated environmental measurements.
- OpenWeather pollution indices are kept separate from WAQI AQI values.

### Known Technical Debt and Risks

1. **CORS:** The inspected API configuration uses wildcard origins and should be restricted in production.
2. **RAG deserialization:** Trusted FAISS index files must be protected.
3. **Session memory:** Local fallback is not durable or shared across multiple application instances.
4. **Database initialization:** Database schema and migration execution need verification.
5. **API architecture:** The inspected API's city-context handling and the dedicated session-memory module should be integrated consistently.
6. **Input validation:** Keyword and regular-expression intent classification may misinterpret ambiguous or complex queries.
7. **API resilience:** External requests need consistent timeout, retry, rate-limit and observability policies.
8. **Medical safety:** Environmental advisories must not be presented as medical diagnosis or a substitute for professional care.

No verified regression list can be produced without comparing the baseline and target code.

## 15.4 Architecture, Refactoring & Code Health

The main architectural separation is:

```text
API / Application Layer
          │
          ▼
     Intent Router
          │
          ▼
      Agent State
          │
    ┌─────┼───────────────┐
    ▼     ▼               ▼
Reasoning Decision    Session Memory
    │     │               │
    └─────┼───────────────┘
          │
          ▼
     VAYORA Agent
          │
    ┌─────┼───────────┐
    ▼     ▼           ▼
   AQI  Weather      RAG
          │
          ▼
        Gemini
          │
          ▼
      Response
```

**Code-health benefits:**

- Clearer separation of responsibilities.
- Reusable service modules.
- Structured state representation.
- Separation of risk logic and language generation.
- Reusable document-ingestion logic.
- Dedicated external-service integrations.

**Architecture verification note:** The repository contains modular agent components, but a fully deployed LangGraph workflow has not been established by the inspected code.

## 15.5 Dependencies, Infrastructure & CI/CD

The current dependency file contains pinned versions for:

- FastAPI.
- Uvicorn.
- Pydantic.
- Google GenAI.
- LangChain.
- LangChain Community.
- LangChain Text Splitters.
- LangChain HuggingFace.
- FAISS CPU.
- Sentence Transformers.
- PyTorch CPU.
- NumPy.
- SQLAlchemy.
- psycopg.
- PyJWT.
- pwdlib.

Infrastructure includes:

- Python 3.11 Docker image.
- Docker Compose.
- PostgreSQL 16.
- Persistent database volume.
- Uvicorn application startup.

A verified CI/CD pipeline or automated deployment workflow was not established from the inspected files.

## 15.6 Breaking Changes & Migration Guide

No exact breaking changes can be identified without the baseline commit and a comparison of database schemas and API contracts.

Before deployment, developers should verify:

1. All required environment variables are configured.
2. PostgreSQL is available if database-backed features are enabled.
3. Database models and migrations have been initialized.
4. Required FAISS index files can be loaded or generated.
5. Redis is configured if persistent session memory is required.
6. API response formats match the frontend's expectations.
7. Authentication endpoints and authorization dependencies are actually implemented.
8. Deployment secrets are configured outside source control.

## 15.7 Testing & Security Impact

### Testing

The repository inspection did not establish a complete automated unit, integration or end-to-end testing suite.

Recommended tests include:

- Intent classification tests.
- City extraction tests.
- AQI threshold tests.
- Invalid AQI handling.
- WAQI API failure tests.
- OpenWeather API failure tests.
- RAG retrieval tests.
- Gemini prompt and response validation.
- Redis fallback tests.
- API endpoint tests.
- Authentication and authorization tests.
- Database migration tests.

### Security

Important areas requiring attention:

- Store API keys only in environment variables or a secrets manager.
- Restrict CORS to trusted frontend origins.
- Use secure, random JWT secrets.
- Validate and authorize protected API requests server-side.
- Hash passwords using Argon2.
- Avoid exposing database credentials.
- Protect serialized FAISS index files.
- Use HTTPS in deployed environments.
- Apply rate limiting to expensive AI endpoints.
- Avoid logging sensitive user information.
- Validate user inputs before external API requests.

## 15.8 Next Steps & Action Items

| Priority | Action Item | Reason |
|---|---|---|
| Critical | Verify database initialization and migrations | Prevent missing-table failures |
| Critical | Verify server-side authentication and authorization | Protect account and user data |
| High | Restrict CORS | Reduce cross-origin exposure |
| High | Add automated tests | Improve regression confidence |
| High | Integrate session memory consistently | Improve multi-turn reliability |
| High | Add structured logging and error monitoring | Improve observability |
| Medium | Improve intent classification | Handle complex natural-language questions |
| Medium | Add API retry and rate-limit policies | Improve external-service resilience |
| Medium | Add RAG source attribution | Improve traceability |
| Medium | Add data freshness indicators to the UI | Improve user understanding |
| Medium | Document deployment configuration | Improve reproducibility |
| Future | Introduce graph-based agent orchestration if required | Support more complex workflows |

---

# 16. Current Limitations & Engineering Considerations

VAYORA is an evolving software project. Its architecture should be evaluated according to what is actually implemented rather than what may be planned.

The following limitations should be considered.

### 16.1 Intent Classification

The current intent router uses keyword matching and regular expressions.

It is understandable and relatively lightweight, but it may struggle with complex language, unusual phrasing and ambiguous locations.

### 16.2 Environmental Data Availability

Live data depends on external service availability, API limits, station coverage and network connectivity.

Not every city or pollutant will necessarily have complete measurements.

### 16.3 Forecast Interpretation

Weather and pollution forecast values must be communicated with their original measurement scales and appropriate uncertainty.

### 16.4 RAG Knowledge Quality

The usefulness of RAG depends on the quality, accuracy, freshness and source credibility of the underlying knowledge documents.

### 16.5 Session Persistence

The local-memory fallback does not provide durable storage across application restarts or shared sessions across multiple workers.

### 16.6 Medical Boundaries

VAYORA provides environmental awareness and general health-related precautions.

It is not a medical diagnostic system, clinical decision-support certification or replacement for qualified healthcare professionals.

---

# 17. Future Development Roadmap

The following items are proposed improvements, not claims of existing functionality.

## Phase 1 — Backend Reliability

- Complete database initialization and migrations.
- Verify registration and login workflows.
- Add server-side authorization.
- Improve API validation.
- Add consistent error responses.
- Add automated tests.
- Improve logging and observability.

## Phase 2 — Agent Architecture

- Improve intent classification.
- Introduce explicit agent execution stages.
- Add structured tool outputs.
- Improve session-context management.
- Add better source attribution.
- Implement explicit response validation.

## Phase 3 — Environmental Intelligence

- Add more environmental data sources.
- Improve AQI trend interpretation.
- Improve geographical coverage.
- Add historical environmental comparisons.
- Introduce more robust forecast uncertainty communication.
- Improve pollutant-specific analysis.

## Phase 4 — Product Experience

- Improve mobile responsiveness.
- Add data-freshness indicators.
- Improve location selection.
- Improve accessibility.
- Improve conversation history.
- Provide clearer environmental data visualizations.

## Phase 5 — Production Engineering

- Introduce automated CI/CD.
- Add monitoring and alerting.
- Add API rate limiting.
- Add structured application logging.
- Add database backups.
- Add deployment health checks.
- Introduce load and performance testing.

---

# 18. Engineering Decisions — Why These Technologies?

| Technology | Why It Was Selected |
|---|---|
| FastAPI | Lightweight Python API framework with request validation and automatic API documentation |
| Gemini | Natural-language reasoning and multilingual explanation |
| LangChain | Document processing and RAG integration |
| MiniLM | Compact semantic embedding model |
| FAISS | Efficient local vector similarity search |
| WAQI | Access to air-quality measurements |
| OpenWeather | Weather and forecast information |
| Redis | Session storage with TTL support |
| PostgreSQL | Relational database foundation |
| SQLAlchemy | Python ORM and database abstraction |
| Docker | Consistent application packaging |
| HTML/CSS/JavaScript | Lightweight frontend without requiring a separate frontend framework |

The architecture uses different technologies for different responsibilities rather than expecting one model or service to perform the entire workflow.

---

# 19. Project Outcomes & Learning

Developing VAYORA involves more than integrating an LLM with an external API.

The project demonstrates the engineering considerations involved in building a domain-specialized AI application.

### Technical Learning

- Designing modular Python backend applications.
- Building REST APIs using FastAPI.
- Integrating external environmental APIs.
- Implementing deterministic business and risk logic.
- Building a Retrieval-Augmented Generation pipeline.
- Generating embeddings and performing vector similarity search.
- Designing shared agent-state structures.
- Connecting LLMs with structured contextual information.
- Managing conversational sessions.
- Implementing local caching.
- Building frontend-backend communication.
- Containerizing Python applications.
- Configuring PostgreSQL infrastructure.
- Managing deployment configuration and environment variables.

### Product and Architecture Learning

- Converting a real-world problem into a software product.
- Separating data acquisition from decision-making.
- Designing domain-specific AI workflows.
- Handling incomplete and unreliable external information.
- Defining safety boundaries for generative AI.
- Documenting technical decisions and limitations.

---

# 20. Repository & Developer Information

**Project:** VAYORA

**Developer:** Pralhad Balaji Jadhav

**GitHub Repository:**

https://github.com/parlhad/VAYORA

**Domain:**

Environmental Intelligence, Agentic AI and Public Health

**Project Type:**

AI-powered full-stack application with external API integration, semantic knowledge retrieval and deterministic environmental reasoning.

---

# 21. Final Summary

VAYORA is designed around a simple but important idea:

Environmental data becomes more useful when people can understand its implications and make informed decisions.

By combining real-time AQI information, weather context, semantic knowledge retrieval, deterministic health-risk assessment and Gemini-powered explanations, VAYORA provides a domain-specific approach to environmental intelligence.

Its architecture separates environmental measurements, risk decisions, knowledge retrieval and natural-language generation to improve transparency and reduce unsupported AI claims.

The project also explores practical full-stack engineering concerns, including API design, modular backend development, session management, database infrastructure, containerization and deployment.

**VAYORA — Turning Environmental Data into Understandable Intelligence.**

---

*Documentation note: This README describes the inspected repository architecture and its documented capabilities. Features requiring additional backend integration, production verification or future development are explicitly identified rather than represented as completed functionality.*