# SWASTH – Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Mobile App   │  │   Web App    │  │  ASHA Tablet │      │
│  │ (Android/iOS)│  │  (Responsive)│  │     App      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway Layer                         │
│         (Load Balancer, Rate Limiting, Auth)                │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Microservices Layer                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  User    │ │Telemedicine│ │Pharmacy │ │Emergency │      │
│  │ Service  │ │  Service  │ │ Service │ │ Service  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  ASHA    │ │   ABHA   │ │   AI     │ │  Queue   │      │
│  │ Service  │ │Integration│ │ Service  │ │Management│      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │PostgreSQL│ │  MongoDB │ │  Redis   │ │  S3/Blob │      │
│  │   (SQL)  │ │ (NoSQL)  │ │  Cache   │ │  Storage │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              External Integrations                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │   ABDM   │ │   SMS    │ │  Payment │ │   Maps   │      │
│  │   APIs   │ │ Gateway  │ │ Gateway  │ │   API    │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Technology Stack

#### Frontend
- **Mobile App:** React Native / Flutter
- **Web App:** React.js / Next.js
- **State Management:** Redux / Context API
- **UI Framework:** Material-UI / React Native Paper
- **Voice Interface:** React Native Voice / Web Speech API

#### Backend
- **API Framework:** Node.js (Express) / Python (FastAPI)
- **Microservices:** Docker + Kubernetes
- **API Gateway:** Kong / AWS API Gateway
- **Real-time Communication:** WebRTC, Socket.io
- **Message Queue:** RabbitMQ / Apache Kafka

#### Database
- **Primary Database:** PostgreSQL (patient records, appointments)
- **Document Store:** MongoDB (health records, prescriptions)
- **Cache:** Redis (session, real-time data)
- **Search:** Elasticsearch (medicine search, doctor search)

#### AI/ML
- **Framework:** TensorFlow / PyTorch
- **NLP:** Hugging Face Transformers
- **Voice Recognition:** Google Speech-to-Text / Azure Speech
- **Symptom Checker:** Custom ML model + Medical knowledge base

#### Infrastructure
- **Cloud Provider:** AWS / Azure / Google Cloud
- **CDN:** CloudFront / Cloudflare
- **Monitoring:** Prometheus + Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **CI/CD:** Jenkins / GitHub Actions

## Database Design

### Core Entities

#### Users Table
```sql
users (
  id UUID PRIMARY KEY,
  phone_number VARCHAR(15) UNIQUE NOT NULL,
  email VARCHAR(255),
  full_name VARCHAR(255) NOT NULL,
  date_of_birth DATE,
  gender ENUM('male', 'female', 'other'),
  abha_id VARCHAR(50) UNIQUE,
  role ENUM('patient', 'doctor', 'asha', 'admin', 'pharmacist'),
  preferred_language VARCHAR(10),
  profile_image_url TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
)
```

#### Doctors Table
```sql
doctors (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  registration_number VARCHAR(50) UNIQUE NOT NULL,
  specialization VARCHAR(100),
  qualification TEXT,
  experience_years INT,
  consultation_fee DECIMAL(10,2),
  available_for_telemedicine BOOLEAN DEFAULT true,
  rating DECIMAL(3,2),
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
)
```

#### Appointments Table
```sql
appointments (
  id UUID PRIMARY KEY,
  patient_id UUID REFERENCES users(id),
  doctor_id UUID REFERENCES doctors(id),
  appointment_date DATE NOT NULL,
  appointment_time TIME NOT NULL,
  type ENUM('telemedicine', 'in-person'),
  status ENUM('scheduled', 'in-progress', 'completed', 'cancelled'),
  queue_number INT,
  consultation_notes TEXT,
  prescription_id UUID,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
)
```

#### Health Records (MongoDB)
```json
{
  "_id": "ObjectId",
  "patient_id": "UUID",
  "abha_id": "string",
  "medical_history": [
    {
      "condition": "string",
      "diagnosed_date": "date",
      "status": "active|resolved"
    }
  ],
  "allergies": ["string"],
  "current_medications": [
    {
      "medicine_name": "string",
      "dosage": "string",
      "frequency": "string",
      "start_date": "date"
    }
  ],
  "vital_signs": [
    {
      "date": "timestamp",
      "blood_pressure": "string",
      "heart_rate": "number",
      "temperature": "number",
      "weight": "number"
    }
  ],
  "consultations": ["appointment_id"],
  "lab_reports": [
    {
      "test_name": "string",
      "date": "date",
      "report_url": "string"
    }
  ],
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### Pharmacies Table
```sql
pharmacies (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  type ENUM('pm_pharmacy', 'private'),
  address TEXT NOT NULL,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  contact_number VARCHAR(15),
  operating_hours JSONB,
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
)
```

#### Medicine Inventory Table
```sql
medicine_inventory (
  id UUID PRIMARY KEY,
  pharmacy_id UUID REFERENCES pharmacies(id),
  medicine_name VARCHAR(255) NOT NULL,
  generic_name VARCHAR(255),
  manufacturer VARCHAR(255),
  batch_number VARCHAR(50),
  expiry_date DATE,
  quantity INT NOT NULL,
  price DECIMAL(10,2),
  last_updated TIMESTAMP DEFAULT NOW()
)
```

#### Emergency Requests Table
```sql
emergency_requests (
  id UUID PRIMARY KEY,
  patient_id UUID REFERENCES users(id),
  request_type ENUM('ambulance', 'emergency_consultation'),
  latitude DECIMAL(10,8) NOT NULL,
  longitude DECIMAL(11,8) NOT NULL,
  address TEXT,
  status ENUM('pending', 'assigned', 'in-transit', 'completed', 'cancelled'),
  ambulance_id UUID,
  emergency_contact_notified BOOLEAN DEFAULT false,
  response_time_minutes INT,
  created_at TIMESTAMP DEFAULT NOW(),
  completed_at TIMESTAMP
)
```

#### ASHA Workers Table
```sql
asha_workers (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  assigned_villages TEXT[],
  assigned_area_pincode VARCHAR(10),
  certification_number VARCHAR(50),
  performance_score DECIMAL(5,2),
  active_cases INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
)
```

## API Design

### Authentication APIs

```
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/verify-otp
POST /api/v1/auth/refresh-token
POST /api/v1/auth/logout
```

### Telemedicine APIs

```
GET    /api/v1/doctors?specialization=&location=
GET    /api/v1/doctors/:id
POST   /api/v1/appointments
GET    /api/v1/appointments/:id
PUT    /api/v1/appointments/:id
DELETE /api/v1/appointments/:id
POST   /api/v1/consultations/:id/start
POST   /api/v1/consultations/:id/end
POST   /api/v1/consultations/:id/prescription
GET    /api/v1/consultations/:id/recording
```

### Pharmacy APIs

```
GET  /api/v1/pharmacies?latitude=&longitude=&radius=
GET  /api/v1/pharmacies/:id/inventory
GET  /api/v1/medicines/search?query=&location=
POST /api/v1/medicines/reserve
GET  /api/v1/medicines/:id/availability
PUT  /api/v1/pharmacies/:id/inventory
```

### Emergency APIs

```
POST /api/v1/emergency/ambulance
GET  /api/v1/emergency/ambulances/nearby
GET  /api/v1/emergency/request/:id/track
PUT  /api/v1/emergency/request/:id/status
POST /api/v1/emergency/sos
```

### ASHA Worker APIs

```
GET  /api/v1/asha/dashboard
GET  /api/v1/asha/patients
POST /api/v1/asha/home-visit
GET  /api/v1/asha/surveys
POST /api/v1/asha/health-data
GET  /api/v1/asha/reports
```

### ABHA Integration APIs

```
POST /api/v1/abha/create
POST /api/v1/abha/link
GET  /api/v1/abha/:id/health-records
POST /api/v1/abha/consent
POST /api/v1/abha/sync
```

### AI Symptom Checker APIs

```
POST /api/v1/ai/symptom-check
GET  /api/v1/ai/symptom-history/:patient_id
POST /api/v1/ai/voice-input
```

## User Interface Design

### Mobile App Structure

#### Patient App Flow
```
Splash Screen
  ↓
Language Selection
  ↓
Login/Register (OTP)
  ↓
Home Dashboard
  ├── Quick Actions
  │   ├── Book Appointment
  │   ├── Emergency SOS
  │   ├── Find Medicine
  │   └── AI Symptom Checker
  ├── Upcoming Appointments
  ├── Health Records (ABHA)
  └── Nearby Health Facilities
```

#### Key Screens

1. **Home Dashboard**
   - Emergency SOS button (prominent, red)
   - Quick action cards (4 main features)
   - Upcoming appointments list
   - Health tips carousel
   - Voice command button (bottom)

2. **Doctor Consultation**
   - Doctor list with filters
   - Doctor profile (qualification, rating, fee)
   - Available time slots
   - Video call interface
   - Chat interface
   - Prescription view

3. **Medicine Finder**
   - Search bar (text + voice)
   - Nearby pharmacy map
   - Medicine availability list
   - Pharmacy details
   - Reserve medicine button
   - Navigation to pharmacy

4. **Emergency Module**
   - One-tap ambulance call
   - Live ambulance tracking
   - Emergency contacts
   - First-aid instructions
   - Medical alert information

5. **Health Records**
   - ABHA card display
   - Medical history timeline
   - Prescriptions archive
   - Lab reports
   - Vital signs tracker

6. **AI Symptom Checker**
   - Symptom input (text/voice)
   - Body part selector
   - Severity assessment
   - Preliminary diagnosis
   - Doctor recommendation
   - First-aid guidance

### Design Principles

#### Accessibility
- Large, tappable buttons (minimum 48x48 dp)
- High contrast color scheme
- Icon + text labels
- Voice navigation support
- Screen reader compatibility
- Haptic feedback for critical actions

#### Localization
- Right-to-left (RTL) support where needed
- Local number formats
- Date/time formats per region
- Cultural sensitivity in imagery
- Regional health terminology

#### Offline-First Design
- Local data caching
- Sync indicators
- Offline mode banner
- Queue actions for sync
- Progressive data loading

## Security Architecture

### Data Security

1. **Encryption**
   - TLS 1.3 for data in transit
   - AES-256 encryption for data at rest
   - End-to-end encryption for consultations
   - Encrypted local storage on devices

2. **Authentication & Authorization**
   - JWT-based authentication
   - Role-based access control (RBAC)
   - Multi-factor authentication for providers
   - Biometric authentication support
   - Session management with timeout

3. **Privacy Compliance**
   - ABDM consent framework implementation
   - Data anonymization for analytics
   - Right to data deletion
   - Audit logs for data access
   - HIPAA-compliant data handling

4. **API Security**
   - Rate limiting
   - API key management
   - Input validation and sanitization
   - SQL injection prevention
   - XSS protection

## Offline Functionality

### Offline Capabilities

1. **Health Records Access**
   - Last synced records available offline
   - Prescription history
   - Appointment history
   - Medical alerts

2. **Symptom Checker**
   - Offline AI model (lightweight)
   - Basic symptom database
   - First-aid instructions

3. **Emergency Information**
   - Emergency contacts
   - Nearby facility information (cached)
   - Medical history quick access

4. **Data Collection**
   - ASHA worker surveys
   - Vital signs recording
   - Queue token generation
   - Sync when online

### Sync Strategy
- Background sync when connected
- Conflict resolution (last-write-wins with timestamp)
- Priority sync for critical data
- Bandwidth-aware sync (WiFi vs mobile data)

## Integration Architecture

### ABDM Integration

```
SWASTH App
    ↓
ABDM Gateway
    ├── Health ID Service (ABHA creation)
    ├── Health Locker (PHR)
    ├── Health Information Exchange (HIE)
    └── Consent Manager
```

### Government Systems Integration

- **PM Pharmacy System:** Real-time inventory sync
- **108 Ambulance Service:** Emergency dispatch integration
- **State Health Department:** Reporting and analytics
- **National Health Portal:** Health information sync

## Deployment Architecture

### Production Environment

```
┌─────────────────────────────────────────┐
│         Load Balancer (AWS ELB)         │
└─────────────────────────────────────────┘
                  │
    ┌─────────────┴─────────────┐
    ▼                           ▼
┌─────────┐               ┌─────────┐
│  Web    │               │   API   │
│ Servers │               │ Servers │
│ (Auto   │               │ (Auto   │
│ Scaling)│               │ Scaling)│
└─────────┘               └─────────┘
                  │
    ┌─────────────┼─────────────┐
    ▼             ▼             ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│Database │ │  Cache  │ │ Storage │
│ Cluster │ │ Cluster │ │  (S3)   │
│(Primary │ │ (Redis) │ │         │
│+Replica)│ │         │ │         │
└─────────┘ └─────────┘ └─────────┘
```

### Disaster Recovery
- Multi-region deployment
- Automated backups (daily)
- Point-in-time recovery
- Failover automation
- RTO: 4 hours, RPO: 1 hour

## Monitoring & Analytics

### Key Metrics

1. **Performance Metrics**
   - API response times
   - App load times
   - Video call quality
   - Database query performance

2. **Business Metrics**
   - Daily active users
   - Consultation completion rate
   - Emergency response times
   - Medicine availability rate
   - ASHA worker engagement

3. **Health Metrics**
   - Disease outbreak patterns
   - Treatment success rates
   - Patient satisfaction scores
   - Healthcare access improvement

### Monitoring Tools
- Application Performance: New Relic / Datadog
- Infrastructure: Prometheus + Grafana
- Error Tracking: Sentry
- User Analytics: Mixpanel / Google Analytics
- Log Management: ELK Stack

## Development Phases

### Phase 1 (MVP - 3 months)
- User registration and authentication
- Basic telemedicine consultation
- Appointment booking
- Emergency ambulance request
- ABHA integration (basic)
- Multilingual UI (3 languages)

### Phase 2 (6 months)
- Medicine availability tracking
- Queue management
- ASHA worker module
- AI symptom checker
- Voice interface
- Offline functionality

### Phase 3 (9 months)
- Government dashboard
- Advanced analytics
- Performance optimization
- Additional language support
- Enhanced AI capabilities
- Full ABDM integration

## Testing Strategy

### Testing Levels
- Unit Testing (80% coverage)
- Integration Testing
- API Testing (Postman/Newman)
- UI Testing (Appium/Detox)
- Performance Testing (JMeter)
- Security Testing (OWASP)
- Accessibility Testing
- User Acceptance Testing

### Test Scenarios
- Low bandwidth simulation
- Offline mode testing
- Multi-language testing
- Emergency flow testing
- ABHA integration testing
- Load testing (10K concurrent users)

## Maintenance & Support

### Support Channels
- In-app help center
- 24/7 helpline
- WhatsApp support
- Email support
- ASHA worker assistance

### Update Strategy
- Monthly feature releases
- Weekly bug fixes
- Critical security patches (immediate)
- Backward compatibility maintenance
- Gradual rollout (10% → 50% → 100%)
