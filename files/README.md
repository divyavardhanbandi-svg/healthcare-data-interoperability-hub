# Healthcare Data Interoperability Hub

A FHIR R4-compliant interoperability service that ingests data from
heterogeneous healthcare sources (HL7 v2 feeds, CSV extracts, direct FHIR
clients), normalizes it into standard FHIR resources, resolves duplicate
patient identities across systems, maps local codes to standard
terminologies (LOINC, SNOMED CT, ICD-10), and exposes a FHIR REST API for
downstream consumption (EHRs, analytics platforms, HIEs).

## Architecture

```
        ┌────────────────────────────────────────────────────────────────┐
        │                        Source Systems                          │
        │                                                                  │
        │  HL7 v2 (ADT/ORU feeds)   CSV/Batch extracts   FHIR clients     │
        └───────────────┬───────────────────┬─────────────────┬────────────┘
                         │                   │                 │
                         ▼                   ▼                 ▼
        ┌────────────────────────────────────────────────────────────────┐
        │                     Ingestion & Transformation                  │
        │                                                                  │
        │   HL7v2 -> FHIR converter   CSV mapper   FHIR passthrough       │
        │        (services/hl7_to_fhir.py)                               │
        └───────────────┬──────────────────────────────────────────────────┘
                         ▼
        ┌────────────────────────────────────────────────────────────────┐
        │                  Terminology Mapping Layer                      │
        │   Local codes -> LOINC / SNOMED CT / ICD-10                    │
        │        (services/terminology_mapping.py)                       │
        └───────────────┬──────────────────────────────────────────────────┘
                         ▼
        ┌────────────────────────────────────────────────────────────────┐
        │                Patient Identity Resolution (MPI)                │
        │   Deterministic + probabilistic matching, golden record         │
        │        (services/patient_matching.py)                          │
        └───────────────┬──────────────────────────────────────────────────┘
                         ▼
        ┌────────────────────────────────────────────────────────────────┐
        │                  FHIR Resource Store (Postgres)                 │
        │      Patient, Encounter, Observation, Condition tables          │
        └───────────────┬──────────────────────────────────────────────────┘
                         ▼
        ┌────────────────────────────────────────────────────────────────┐
        │                    FHIR REST API (FastAPI)                      │
        │  /Patient  /Encounter  /Observation  /Bundle  ($match, $merge)  │
        └────────────────────────────────────────────────────────────────┘
                         │
                         ▼
              EHRs · HIEs · Analytics / BI · Research pipelines
```

## Components

| Layer | Technology | Purpose |
|---|---|---|
| API | FastAPI | FHIR R4 REST endpoints (Patient, Encounter, Observation, Bundle) |
| Ingestion | Python (hl7apy) | HL7 v2 ADT/ORU message parsing and FHIR transformation |
| Terminology | Mapping tables + service | Local code -> LOINC/SNOMED/ICD-10 normalization |
| Identity Resolution | Deterministic + fuzzy matching | Cross-system patient deduplication (MPI) |
| Persistence | PostgreSQL + SQLAlchemy | Canonical FHIR resource storage |
| Validation | Pydantic | FHIR resource shape/type validation |
| Containerization | Docker Compose | Local multi-service deployment (API + Postgres) |

## Project Structure

```
healthcare-data-interoperability-hub/
├── app/
│   ├── main.py                       # FastAPI app entrypoint
│   ├── config.py                     # Settings (env-driven)
│   ├── models/                       # SQLAlchemy ORM models
│   │   └── fhir_models.py
│   ├── schemas/                      # Pydantic FHIR resource schemas
│   │   └── fhir_schemas.py
│   ├── api/routes/                   # FHIR REST endpoints
│   │   ├── patient.py
│   │   ├── encounter.py
│   │   ├── observation.py
│   │   └── bundle.py
│   ├── services/
│   │   ├── hl7_to_fhir.py            # HL7 v2 -> FHIR converter
│   │   ├── terminology_mapping.py    # Code system normalization
│   │   ├── patient_matching.py       # MPI / identity resolution
│   │   └── fhir_validator.py         # Resource validation helpers
│   └── db/
│       ├── database.py               # DB session/engine setup
│       └── init_db.py                # Table creation
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── tests/
│   ├── test_patient_api.py
│   └── test_hl7_conversion.py
├── scripts/
│   └── seed_sample_data.py
└── requirements.txt
```

## Setup

### 1. Local development (Docker Compose)
```bash
cd docker
docker compose up --build
```
API available at `http://localhost:8000`, interactive docs at `http://localhost:8000/docs`.

### 2. Manual setup
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL="postgresql://postgres:postgres@localhost:5432/interop_hub"
python -m app.db.init_db
uvicorn app.main:app --reload
```

### 3. Seed sample data
```bash
python scripts/seed_sample_data.py
```

### 4. Run tests
```bash
pytest tests/ -v
```

## Key Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/Patient` | Create a FHIR Patient resource |
| GET | `/Patient/{id}` | Retrieve a Patient by ID |
| GET | `/Patient?family=&given=&birthdate=` | Search patients (FHIR search params) |
| POST | `/Patient/$match` | Probabilistic patient matching against existing records |
| POST | `/Encounter` | Create a FHIR Encounter |
| POST | `/Observation` | Create a FHIR Observation (auto-mapped to LOINC where possible) |
| POST | `/ingest/hl7v2` | Submit a raw HL7 v2 message for parsing and ingestion |
| POST | `/Bundle` | Submit a FHIR transaction Bundle (batch of resources) |

## Interoperability Standards Supported

- **FHIR R4** resource shapes for Patient, Encounter, Observation, Condition
- **HL7 v2.x** ADT (admit/discharge/transfer) and ORU (observation result) message parsing
- **Terminology systems**: LOINC (labs/observations), SNOMED CT (conditions/procedures), ICD-10-CM (diagnoses)
- **US Core-aligned** identifier and extension patterns for common US healthcare data exchange

## Patient Matching Strategy

1. **Deterministic pass** — exact match on SSN/MRN + DOB when available.
2. **Probabilistic pass** — weighted scoring across name (Jaro-Winkler), DOB, sex, address, and phone, following a Fellegi-Sunter-style approach.
3. Matches above a high threshold auto-link; matches in a review band are flagged for manual steward review rather than auto-merged — this avoids silently merging distinct patients.

## Security & Compliance Notes

This is a reference/demo implementation. For a production HIPAA-eligible
deployment, add: encryption at rest and in transit (TLS, KMS-managed keys),
audit logging of all resource access, OAuth2/SMART-on-FHIR authorization,
and a Business Associate Agreement with the hosting provider.
