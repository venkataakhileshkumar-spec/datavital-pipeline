# DataVital Pipeline - Project Summary

## Overview

**DataVital Pipeline** is a production-grade healthcare data pipeline and vital signs monitoring system built with modern Python technologies. It provides comprehensive patient management, real-time vital signs collection, automated clinical alert generation, and a RESTful API for healthcare applications.

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    FastAPI Application                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Patients   │  │    Vitals    │  │    Alerts    │       │
│  │   Router     │  │   Router     │  │   Router     │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │         Pydantic Schemas (Validation)               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │      SQLAlchemy ORM Models                          │    │
│  │  - Patient, VitalSigns, Alert                       │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │     Alert Engine                                     │   │
│  │  - Clinical Threshold Monitoring                     │   │
│  │  - Automatic Alert Generation                        │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              Database Layer (SQLAlchemy)                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────┐          ┌──────────────────┐         │
│  │  SQLite (Dev)    │   OR     │  PostgreSQL      │         │
│  │  In-Memory DB    │          │  Production DB   │         │
│  └──────────────────┘          └──────────────────┘         │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Core Framework
- **FastAPI 0.104.1** - Modern async web framework
- **Uvicorn** - ASGI server implementation
- **Pydantic v2** - Data validation and serialization
- **SQLAlchemy 2.0** - ORM for database operations

### Database Support
- **SQLite** - Development and testing
- **PostgreSQL** - Production deployments

### Development & Testing
- **pytest** - Testing framework
- **pytest-asyncio** - Async test support
- **httpx** - HTTP client for testing

### Deployment
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## Project Features

### 1. Patient Management System

**Capabilities:**
- Create and manage patient records
- Track patient demographics (name, DOB, gender, blood type)
- Store contact information
- Patient activation/deactivation
- Medical Record Number (MRN) tracking

**Endpoints:**
```
POST   /api/v1/patients/                 - Create patient
GET    /api/v1/patients/                 - List all patients
GET    /api/v1/patients/{id}             - Get patient details
GET    /api/v1/patients/{id}/summary     - Patient summary with vitals
PUT    /api/v1/patients/{id}             - Update patient info
DELETE /api/v1/patients/{id}             - Delete patient
POST   /api/v1/patients/{id}/deactivate  - Deactivate patient
```

### 2. Vital Signs Monitoring

**Measurements Tracked:**
- Heart Rate (bpm) - 0-300 range
- Blood Pressure (Systolic & Diastolic in mmHg)
- Temperature (Celsius) - 30-45°C range
- Respiratory Rate (breaths/min)
- Oxygen Saturation (SpO2 in %)
- Device identification

**Capabilities:**
- Record vital signs measurements
- Historical data retrieval with time windows
- Latest vital signs access
- Statistical analysis (average, min, max)
- Time-series data tracking

**Endpoints:**
```
POST   /api/v1/vitals/                        - Record vitals
GET    /api/v1/vitals/patient/{id}            - Vitals history
GET    /api/v1/vitals/patient/{id}/latest     - Latest vitals
GET    /api/v1/vitals/patient/{id}/stats      - Vitals statistics
GET    /api/v1/vitals/{id}                    - Get specific record
```

### 3. Automated Alert System

**Alert Features:**
- Multi-level severity (low, medium, high, critical)
- Automatic generation on threshold violations
- Clinical threshold-based monitoring
- Alert acknowledgment workflow
- Alert history tracking

**Clinical Thresholds:**

| Vital | Critical Low | Critical High | Med Low | Med High |
|-------|------------|--------------|---------|----------|
| HR    | 40 bpm     | 130 bpm     | 50 bpm  | 110 bpm  |
| SBP   | 90 mmHg    | 180 mmHg    | 100 mmHg| 160 mmHg |
| Temp  | 35.5°C     | 40°C        | -       | 38.5°C   |
| SpO2  | 90%        | -           | 94%     | -        |
| RR    | 8/min      | 30/min      | -       | -        |

**Endpoints:**
```
GET    /api/v1/alerts/                           - List alerts
GET    /api/v1/alerts/unacknowledged             - Unacknowledged only
GET    /api/v1/alerts/summary/critical           - Critical alerts
GET    /api/v1/alerts/{id}                       - Alert details
POST   /api/v1/alerts/{id}/acknowledge           - Acknowledge alert
GET    /api/v1/alerts/patient/{id}/active        - Patient active alerts
GET    /api/v1/alerts/patient/{id}/history       - Alert history
DELETE /api/v1/alerts/{id}                       - Delete alert
```

### 4. Health & Monitoring

**Endpoints:**
```
GET /health     - Health check with DB status
GET /readiness  - Deployment readiness check
```

## Database Schema

### Patient Table
```sql
CREATE TABLE patients (
    id INTEGER PRIMARY KEY,
    mrn VARCHAR(50) UNIQUE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATETIME,
    gender VARCHAR(10),
    blood_type VARCHAR(5),
    contact_phone VARCHAR(20),
    contact_email VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    created_at DATETIME,
    updated_at DATETIME
);
```

### VitalSigns Table
```sql
CREATE TABLE vital_signs (
    id INTEGER PRIMARY KEY,
    patient_id INTEGER FOREIGN KEY,
    heart_rate FLOAT,
    blood_pressure_systolic FLOAT,
    blood_pressure_diastolic FLOAT,
    temperature FLOAT,
    respiratory_rate FLOAT,
    oxygen_saturation FLOAT,
    measurement_device VARCHAR(100),
    measured_at DATETIME,
    created_at DATETIME
);
```

### Alert Table
```sql
CREATE TABLE alerts (
    id INTEGER PRIMARY KEY,
    patient_id INTEGER FOREIGN KEY,
    vital_sign_id INTEGER FOREIGN KEY,
    severity ENUM(low, medium, high, critical),
    alert_type VARCHAR(100),
    message VARCHAR(500),
    is_acknowledged BOOLEAN DEFAULT FALSE,
    acknowledged_by VARCHAR(100),
    acknowledged_at DATETIME,
    created_at DATETIME,
    updated_at DATETIME
);
```

## API Specifications

### Request/Response Format

**Content-Type:** `application/json`

**Common Response Codes:**
- `200` - Success
- `201` - Created
- `204` - No Content (Delete)
- `400` - Bad Request
- `404` - Not Found
- `500` - Server Error

### Pagination

List endpoints support pagination:
```
GET /api/v1/patients/?skip=0&limit=10
```

**Query Parameters:**
- `skip` (int, default=0) - Number of items to skip
- `limit` (int, default=10) - Number of items to return

### Filtering

Alert and vital endpoints support filtering:
```
GET /api/v1/alerts/?severity=critical&acknowledged=false
GET /api/v1/vitals/patient/1/?hours=24
```

## Installation & Deployment

### Local Development

```bash
# Setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run
uvicorn main:app --reload

# Test
pytest test_main.py -v
```

### Docker Deployment

```bash
# Development
docker-compose up

# Production
docker-compose -f docker-compose.yml up -d
```

### Environment Variables

```env
DATABASE_URL=sqlite:///./datavital.db
LOG_LEVEL=info
CORS_ORIGINS=["*"]
```

## File Structure

```
datavital-pipeline/
├── main.py                  # FastAPI app + startup
├── database.py              # Database config & session
├── models.py                # SQLAlchemy models
├── schemas.py               # Pydantic schemas
├── config.py                # App configuration
├── alert_engine.py          # Alert generation logic
├── requirements.txt         # Python dependencies
├── Dockerfile               # Container image
├── docker-compose.yml       # Docker orchestration
├── test_main.py             # Test suite
├── .env.example             # Environment template
├── .gitignore               # Git ignore rules
├── README.md                # Full documentation
├── routers/
│   ├── __init__.py
│   ├── patients.py          # Patient endpoints
│   ├── vitals.py            # Vital signs endpoints
│   └── alerts.py            # Alert endpoints
└── api_v1/
    ├── __init__.py
    └── health_check.py      # Health endpoints
```

## Code Quality & Best Practices

### Type Safety
- Full type hints throughout codebase
- Pydantic for runtime validation
- SQLAlchemy for ORM type safety

### Error Handling
- Custom HTTP exceptions
- Input validation at schema level
- Database transaction management

### Logging
- Structured logging throughout
- Configurable log levels
- Request/response logging

### Security
- SQL injection prevention (ORM)
- Input validation (Pydantic)
- CORS configuration
- Environment variable usage

### Performance
- Database indexing on frequent queries
- Connection pooling
- Async request handling
- Pagination support

### Testing
- Comprehensive test suite
- In-memory SQLite for testing
- Test client integration
- Async test support

## Usage Examples

### Create Patient
```python
import requests

response = requests.post(
    "http://localhost:8000/api/v1/patients/",
    json={
        "mrn": "PAT001",
        "first_name": "John",
        "last_name": "Doe",
        "date_of_birth": "1990-01-15T00:00:00",
        "gender": "M",
        "blood_type": "O+"
    }
)
patient = response.json()
```

### Record Vital Signs
```python
response = requests.post(
    "http://localhost:8000/api/v1/vitals/",
    json={
        "patient_id": 1,
        "heart_rate": 72.0,
        "blood_pressure_systolic": 120.0,
        "blood_pressure_diastolic": 80.0,
        "temperature": 37.0,
        "respiratory_rate": 16.0,
        "oxygen_saturation": 98.0,
        "measurement_device": "Monitor-001",
        "measured_at": "2024-01-15T10:00:00"
    }
)
vitals = response.json()
```

### Check Alerts
```python
# Unacknowledged alerts
response = requests.get("http://localhost:8000/api/v1/alerts/unacknowledged")
alerts = response.json()

# Acknowledge alert
requests.post(
    f"http://localhost:8000/api/v1/alerts/{alert_id}/acknowledge",
    json={"acknowledged_by": "Dr. Smith"}
)
```

## Scalability Considerations

### Database
- Index on frequently queried fields
- Connection pooling for efficiency
- Consider partitioning for large datasets

### API
- Load balancing support
- Horizontal scaling with stateless design
- Caching layer potential

### Monitoring
- Application performance monitoring
- Database query optimization
- Alert system monitoring

## Future Enhancements

### Planned Features
- [ ] WebSocket real-time alerts
- [ ] User authentication & authorization
- [ ] Role-based access control
- [ ] Advanced analytics dashboard
- [ ] ML-based anomaly detection
- [ ] Integration with EHR systems
- [ ] Email/SMS alert notifications
- [ ] Data export (CSV, PDF)
- [ ] Audit logging
- [ ] Multi-tenant support

### Technical Improvements
- [ ] GraphQL API layer
- [ ] Redis caching
- [ ] Message queue (Kafka/RabbitMQ)
- [ ] Elasticsearch integration
- [ ] Microservices architecture
- [ ] Kubernetes deployment
- [ ] Comprehensive monitoring (Prometheus/Grafana)

## Production Checklist

- [ ] Use PostgreSQL instead of SQLite
- [ ] Enable HTTPS/SSL
- [ ] Set strong database credentials
- [ ] Configure proper CORS origins
- [ ] Implement authentication
- [ ] Set up logging infrastructure
- [ ] Configure database backups
- [ ] Use production ASGI server (gunicorn)
- [ ] Deploy behind reverse proxy (nginx)
- [ ] Set up monitoring & alerting
- [ ] Implement rate limiting
- [ ] Add API versioning strategy
- [ ] Create API documentation site
- [ ] Set up CI/CD pipeline

## Performance Metrics

### Expected Performance (SQLite)
- Patient creation: ~50ms
- Vital signs recording: ~75ms (with alert generation)
- Query patient with vitals: ~100ms
- List 100 alerts: ~50ms

### Expected Performance (PostgreSQL)
- Patient creation: ~30ms
- Vital signs recording: ~50ms
- Query patient with vitals: ~60ms
- List 1000 alerts: ~100ms

## Support & Documentation

- **API Docs**: `/docs` (Swagger UI)
- **Alternative Docs**: `/redoc` (ReDoc)
- **Schema**: `/openapi.json`
- **README**: Comprehensive documentation
- **Tests**: `test_main.py` for usage examples

---

**DataVital Pipeline v1.0.0**
Production-grade Healthcare Data Pipeline System
Built with FastAPI, SQLAlchemy, and Pydantic
