# Conductores del Mundo - Backend API

Backend API para plataforma de financiamiento de vehículos para conductores de transporte público en México.

## 🎯 Características Principales

- **Motor HASE**: Sistema de scoring con ML (XGBoost) usando 150+ features
- **4 Escenarios de Financiamiento**: Conservative (14%), Moderate (16%), Aggressive (18%), Strategic (variable)
- **Integraciones Completas**: Geotab, Conekta, Metamap, NEON, Odoo, OpenAI, Pinecone, SINOSURE
- **Pausas Flexibles**: 2-3 pausas de pago al año sin penalización
- **Cobranza Automatizada**: Sistema proactivo con 5 niveles de morosidad
- **PWA Progresiva**: API lista para Angular PWA

## 📋 Stack Tecnológico

- **Framework**: FastAPI (Python 3.11)
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **ORM**: SQLAlchemy 2.0 + Asyncpg
- **Migrations**: Alembic
- **ML/AI**: XGBoost, scikit-learn, OpenAI GPT-4-turbo
- **Vector DB**: Pinecone (RAG chatbot)
- **Containerization**: Docker + Docker Compose

## 🚀 Quick Start

### Prerequisitos

- Docker 24+ y Docker Compose
- Make (opcional, pero recomendado)
- Git

### 1. Clonar y Configurar

```bash
# Clonar repositorio
git clone <repo-url>
cd conductores-backend

# Copiar variables de entorno
cp .env.example .env

# Editar .env con tus credenciales
nano .env
```

### 2. Iniciar Servicios (Método Rápido - Make)

```bash
# Setup inicial completo (primera vez)
make setup

# Iniciar todos los servicios
make up

# Ver logs
make logs

# Acceder a shell del backend
make shell
```

### 3. Iniciar Servicios (Método Manual)

```bash
# Build de imágenes
docker-compose build

# Iniciar base de datos y Redis
docker-compose up -d postgres redis

# Esperar a que la DB esté lista (10 segundos)
sleep 10

# Ejecutar migraciones
docker-compose run --rm migrations

# Iniciar backend
docker-compose up -d backend

# Ver logs
docker-compose logs -f
```

### 4. Verificar Instalación

```bash
# Health check
curl http://localhost:8000/health

# API info
curl http://localhost:8000/api/v1/info

# Documentación interactiva (solo en desarrollo)
open http://localhost:8000/docs
```

## 📁 Estructura del Proyecto

```
conductores-backend/
├── src/
│   ├── api/
│   │   ├── routes/              # FastAPI routers
│   │   │   ├── conductores.py
│   │   │   ├── creditos.py
│   │   │   ├── applications.py
│   │   │   ├── pagos.py
│   │   │   └── telemetria.py
│   │   └── dependencies/        # FastAPI dependencies
│   ├── models/                  # Pydantic models ✅
│   │   ├── conductor.py
│   │   ├── credito.py
│   │   ├── application.py
│   │   ├── pago.py
│   │   ├── telemetria.py
│   │   └── pausa.py
│   ├── services/                # Business logic
│   │   ├── motor_hase.py        # ML scoring engine
│   │   ├── cotizador.py         # Credit calculator
│   │   ├── cobranza.py          # Collections automation
│   │   └── ai_chatbot.py        # OpenAI + Pinecone RAG
│   ├── integrations/            # External API clients
│   │   ├── geotab_client.py
│   │   ├── conekta_client.py
│   │   ├── metamap_client.py
│   │   ├── neon_client.py
│   │   ├── odoo_client.py
│   │   └── sinosure_client.py
│   ├── database/                # Database layer
│   │   ├── base.py
│   │   └── session.py
│   └── utils/                   # Utilities
│       ├── security.py          # JWT, hashing
│       └── validators.py
├── database/                    # SQL schemas ✅
│   ├── init_database.sql
│   └── schemas/
│       ├── 01_conductores.sql
│       ├── 02_creditos.sql
│       ├── 03_applications.sql
│       ├── 04_pagos.sql
│       ├── 05_telemetria.sql
│       └── 06_pausas.sql
├── config/                      # Configuration ✅
│   └── settings.py
├── tests/
│   ├── unit/
│   └── integration/
├── alembic/                     # Migrations
│   └── versions/
├── .env.example                 # ✅
├── requirements.txt             # ✅
├── Dockerfile                   # ✅
├── docker-compose.yml           # ✅
├── docker-compose.dev.yml       # ✅
├── Makefile                     # ✅
└── README.md                    # ✅
```

## 🐳 Comandos Docker (Make)

```bash
# Desarrollo
make up-dev          # Iniciar en modo desarrollo (hot reload)
make logs-backend    # Ver logs del backend
make shell           # Bash en contenedor backend
make shell-db        # psql en base de datos

# Testing
make test            # Ejecutar tests
make test-cov        # Tests con coverage
make lint            # Verificar código
make format          # Formatear código

# Base de datos
make migrate         # Ejecutar migraciones pendientes
make migrate-create  # Crear nueva migración (NAME=description)
make db-reset        # Reset completo (⚠️  borra todos los datos)

# Limpieza
make clean           # Eliminar todos los contenedores y volúmenes
make clean-cache     # Limpiar cache de Python

# Producción
make prod-build      # Build de imágenes para producción
make prod-up         # Iniciar en modo producción
```

## 🔧 Variables de Entorno Requeridas

Ver `.env.example` para lista completa. Las más críticas:

### Base de Datos
```env
DATABASE_URL=postgresql+asyncpg://user:pass@postgres:5432/conductores_db
REDIS_URL=redis://:password@redis:6379/0
```

### Seguridad
```env
JWT_SECRET_KEY=<your-secret-key>
```

### Integraciones (8 APIs)
```env
# Geotab (telemetría GPS)
GEOTAB_USERNAME=
GEOTAB_PASSWORD=
GEOTAB_DATABASE=

# Conekta (pagos México)
CONEKTA_API_KEY=
CONEKTA_WEBHOOK_SECRET=

# Metamap (KYC biométrico)
METAMAP_CLIENT_ID=
METAMAP_CLIENT_SECRET=

# NEON Bank (desembolsos)
NEON_API_KEY=
NEON_MERCHANT_ID=

# Odoo ERP (CRM, contabilidad, CFDI)
ODOO_URL=
ODOO_DB=
ODOO_USERNAME=
ODOO_API_KEY=

# OpenAI (chatbot)
OPENAI_API_KEY=

# Pinecone (vector DB para RAG)
PINECONE_API_KEY=
PINECONE_ENVIRONMENT=
PINECONE_INDEX_NAME=

# SINOSURE (seguro crédito exportación)
SINOSURE_API_KEY=
SINOSURE_LINE_ID=
```

## 🎯 Endpoints Principales (Por Implementar)

### Cotizador
- `POST /api/v1/cotizador/quote` - Generar cotización

### Conductores
- `POST /api/v1/conductores/register` - Registro
- `GET /api/v1/conductores/{id}` - Obtener conductor
- `PATCH /api/v1/conductores/{id}` - Actualizar

### Applications
- `POST /api/v1/applications/submit` - Enviar solicitud
- `POST /api/v1/applications/{id}/kyc` - Iniciar KYC
- `POST /api/v1/applications/{id}/score` - Ejecutar Motor HASE
- `GET /api/v1/applications/{id}` - Estado de solicitud

### Créditos
- `GET /api/v1/creditos` - Listar créditos
- `GET /api/v1/creditos/{id}` - Detalle de crédito
- `POST /api/v1/creditos/{id}/pause` - Solicitar pausa

### Pagos
- `GET /api/v1/pagos/upcoming` - Próximos pagos
- `POST /api/v1/pagos/{id}/charge` - Ejecutar cargo
- `GET /api/v1/pagos/late` - Pagos atrasados

### Telemetría
- `POST /api/v1/telemetria/sync` - Sincronizar desde Geotab
- `GET /api/v1/telemetria/stats` - Estadísticas conductor

## 🧪 Testing

```bash
# Unit tests
make test

# Tests con coverage
make test-cov

# Tests de integración
docker-compose exec backend pytest tests/integration/

# Test específico
docker-compose exec backend pytest tests/unit/test_motor_hase.py -v
```

## 📊 Base de Datos

### Tablas Principales

1. **conductores** - Información de conductores
2. **creditos** - Créditos aprobados con score HASE
3. **applications** - Solicitudes con workflow KYC→Scoring→Aprobación
4. **pagos** - Registro de pagos con Conekta
5. **telemetria** - Datos diarios de Geotab
6. **pausas** - Pausas de pago flexibles

### Migraciones

```bash
# Ver estado actual
docker-compose exec backend alembic current

# Ejecutar migraciones pendientes
make migrate

# Crear nueva migración
make migrate-create NAME="add_new_field"

# Revertir última migración
docker-compose exec backend alembic downgrade -1

# Ver historial
docker-compose exec backend alembic history
```

## 🔐 Seguridad

- JWT tokens para autenticación
- Passwords hasheados con bcrypt
- CORS configurado para producción
- Rate limiting (por implementar)
- API keys en variables de entorno
- Non-root user en Docker
- Health checks activos

## 📈 Métricas y Monitoring

### Servicios incluidos (desarrollo)

- **pgAdmin**: http://localhost:5050 (admin@conductores.com / admin)
- **Redis Commander**: http://localhost:8081
- **API Docs**: http://localhost:8000/docs (solo dev)

### Producción (por implementar)

- Prometheus + Grafana
- Sentry para error tracking
- ELK stack para logs centralizados

## 🤝 Contribución

1. Fork el proyecto
2. Crear feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add AmazingFeature'`)
4. Push al branch (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

## 📄 Licencia

Propietario - Conductores del Mundo © 2025

## 📞 Contacto

- **Soporte Técnico**: tech@conductores.com
- **Documentación Completa**: /docs (en desarrollo)
- **Wiki del Proyecto**: Ver carpeta `/wiki` para manual quirúrgico completo

---

**Estado Actual**: TIER 1 (MVP) - Backend funcional con Docker ✅
- ✅ Estructura de proyecto
- ✅ Database schemas PostgreSQL
- ✅ Pydantic models
- ✅ Docker Compose environment
- ✅ Environment configs
- 🚧 FastAPI routes (pendiente)
- 🚧 Business logic services (pendiente)
- 🚧 Integration clients (pendiente)
- 🚧 Tests (pendiente)

**Próximos pasos**: Implementar routes, services, y integration clients (TIER 2)
