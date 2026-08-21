# DataVital Pipeline - Quick Start Guide

Welcome to **DataVital Pipeline**, a production-grade healthcare data pipeline system for real-time vital signs monitoring and patient management.

## 📦 What's Included

A complete FastAPI-based healthcare data management system with:
- Patient management (CRUD operations)
- Vital signs data collection and analysis
- Automated clinical alert generation
- REST API with comprehensive documentation
- Docker support for easy deployment
- Full test suite with pytest
- PostgreSQL and SQLite database support

## 🚀 Quick Start (5 minutes)

### Option 1: Run Locally (No Docker)

```bash
# Extract the project
unzip datavital-pipeline.zip
cd datavital-pipeline

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application
uvicorn main:app --reload
```

Access at: `http://localhost:8000`

### Option 2: Run with Docker

```bash
# Extract the project
unzip datavital-pipeline.zip
cd datavital-pipeline

# Start with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f app
```

Access at: `http://localhost:8000`

## 📚 API Documentation

Once running, visit:
- **Swagger UI (Interactive)**: http://localhost:8000/docs
- **ReDoc (Beautiful Docs)**: http://localhost:8000/redoc
- **OpenAPI JSON**: http://localhost:8000/openapi.json

## 🏥 Example Usage

### 1. Create a Patient

```bash
curl -X POST "http://localhost:8000/api/v1/patients/" \
  -H "Content-Type: application/json" \
  -d '{
    "mrn": "PAT001",
    "first_name": "John",
    "last_name": "Doe",
    "date_of_birth": "1990-01-15T00:00:00",
    "gender": "M",
    "blood_type": "O+",
    "contact_phone": "555-0100",
    "contact_email": "john.doe@email.com"
  }'
```

Response:
```json
{
  "id": 1,
  "mrn": "PAT001",
  "first_name": "John",
  "last_name": "Doe",
  "is_active": true,
  "created_at": "2024-01-15T10:30:00",
  "updated_at": "2024-01-15T10:30:00"
}
```

### 2. Record Vital Signs

```bash
curl -X POST "http://localhost:8000/api/v1/vitals/" \
  -H "Content-Type: application/json" \
  -d '{
    "patient_id": 1,
    "heart_rate": 72.0,
    "blood_pressure_systolic": 120.0,
    "blood_pressure_diastolic": 80.0,
    "temperature": 37.0,
    "respiratory_rate": 16.0,
    "oxygen_saturation": 98.0,
    "measurement_device": "Monitor-001",
    "measured_at": "2024-01-15T10:00:00"
  }'
```

### 3. Get Patient Summary

```bash
curl "http://localhost:8000/api/v1/patients/1/summary"
```

Response includes:
- Patient demographics
- Latest vital signs
- Count of active alerts
- Last measurement time

### 4. View Alerts

```bash
# Get unacknowledged alerts
curl "http://localhost:8000/api/v1/alerts/unacknowledged"

# Get critical alerts
curl "http://localhost:8000/api/v1/alerts/summary/critical"

# Acknowledge an alert
curl -X POST "http://localhost:8000/api/v1/alerts/1/acknowledge" \
  -H "Content-Type: application/json" \
  -d '{"acknowledged_by": "Dr. Smith"}'
```

## 📊 Key Features

### Patient Management
- Create, read, update, delete patient records
- Track patient demographics and contact info
- Deactivate patient accounts
- Patient summary with vital signs

### Vital Signs Monitoring
- Record measurements from multiple devices
- Historical data retrieval (configurable time windows)
- Statistical analysis (average, min, max)
- Latest vital signs access

### Intelligent Alerts
- Automatic alert generation based on clinical thresholds
- Multiple severity levels (low, medium, high, critical)
- Alert acknowledgment workflow
- Alert history and tracking

### Data Analysis
- Aggregate statistics over time periods
- Patient vital signs trends
- Alert management and reporting

## 🔧 Configuration

Edit `.env` file to customize:

```env
# Database
DATABASE_URL=sqlite:///./datavital.db
# For PostgreSQL: postgresql://user:pass@localhost:5432/datavital_db

# Server
HOST=0.0.0.0
PORT=8000
LOG_LEVEL=info

# Application
APP_TITLE=DataVital Pipeline
API_VERSION=1.0.0
```

## 📋 Clinical Thresholds

The system monitors vital signs against clinical thresholds:

| Vital Sign | Critical Low | Critical High | Warning Low | Warning High |
|-----------|-------------|--------------|------------|------------|
| Heart Rate (bpm) | 40 | 130 | 50 | 110 |
| Systolic BP (mmHg) | 90 | 180 | 100 | 160 |
| Temperature (°C) | 35.5 | 40 | - | 38.5 |
| SpO2 (%) | 90 | - | 94 | - |
| Respiratory Rate | 8 | 30 | - | - |

Customize thresholds in `alert_engine.py`

## 🧪 Testing

Run the test suite:

```bash
# Run all tests
pytest test_main.py -v

# Run specific test class
pytest test_main.py::TestPatients -v

# Run with coverage report
pytest test_main.py --cov=. --cov-report=html
```

## 📁 Project Structure

```
datavital-pipeline/
├── main.py                 # FastAPI application
├── database.py             # Database configuration
├── models.py               # SQLAlchemy models
├── schemas.py              # Pydantic schemas
├── alert_engine.py         # Alert logic
├── config.py               # App settings
├── routers/                # API endpoints
│   ├── patients.py
│   ├── vitals.py
│   └── alerts.py
├── api_v1/                 # API v1 routes
│   └── health_check.py
├── test_main.py            # Test suite
├── requirements.txt        # Dependencies
├── Dockerfile              # Container image
└── docker-compose.yml      # Docker setup
```

## 🐳 Docker Compose Services

- **app**: FastAPI application (port 8000)
- **db**: PostgreSQL database (port 5432)
- **adminer**: Database browser (port 8080)

## 📝 API Endpoints Summary

### Patients
- `POST /api/v1/patients/` - Create patient
- `GET /api/v1/patients/` - List patients
- `GET /api/v1/patients/{id}` - Get patient
- `GET /api/v1/patients/{id}/summary` - Patient summary
- `PUT /api/v1/patients/{id}` - Update patient
- `POST /api/v1/patients/{id}/deactivate` - Deactivate patient

### Vital Signs
- `POST /api/v1/vitals/` - Record vitals
- `GET /api/v1/vitals/patient/{id}` - Vitals history
- `GET /api/v1/vitals/patient/{id}/latest` - Latest vitals
- `GET /api/v1/vitals/patient/{id}/stats` - Vitals statistics

### Alerts
- `GET /api/v1/alerts/` - List alerts
- `GET /api/v1/alerts/unacknowledged` - Unacknowledged alerts
- `GET /api/v1/alerts/summary/critical` - Critical alerts
- `POST /api/v1/alerts/{id}/acknowledge` - Acknowledge alert
- `GET /api/v1/alerts/patient/{id}/active` - Active alerts

### Health
- `GET /health` - Health check
- `GET /readiness` - Readiness check

## 🔒 Security Features

- Input validation with Pydantic
- SQL injection protection via ORM
- CORS middleware configured
- Type hints throughout
- Environment variable usage

## 📦 Production Deployment

For production use:

1. **Switch to PostgreSQL**
   - Update `DATABASE_URL` in `.env`
   - Use managed database service

2. **Use production server**
   ```bash
   gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
   ```

3. **Enable security headers**
   - Add nginx reverse proxy
   - Configure SSL/TLS

4. **Set up monitoring**
   - Application logging
   - Database monitoring
   - Alert notifications (email/SMS)

5. **Database backups**
   - Regular automated backups
   - Disaster recovery plan

## 🆘 Troubleshooting

### Port 8000 already in use
```bash
uvicorn main:app --port 8001
```

### Database connection error
- Check `.env` DATABASE_URL
- Verify database is running
- For Docker: `docker-compose logs db`

### Reset database (SQLite)
```bash
rm datavital.db
python -c "from database import engine, Base; Base.metadata.create_all(bind=engine)"
```

### Docker issues
```bash
docker-compose down
docker-compose up --build
```

## 📖 More Information

- See `README.md` for comprehensive documentation
- Interactive API docs at `/docs` when running
- Full source code included for customization

## 🎯 Next Steps

1. **Review the code** - Understand the architecture
2. **Customize thresholds** - Adjust alert_engine.py for your needs
3. **Add authentication** - Implement user login
4. **Deploy** - Use Docker or your preferred platform
5. **Integrate** - Connect to your healthcare systems

---

**DataVital Pipeline v1.0.0** - Healthcare Data Pipeline System
Built with FastAPI, SQLAlchemy, and Pydantic for production use.
