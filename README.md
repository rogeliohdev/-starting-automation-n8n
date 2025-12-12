# 🚀 N8N Automation & Data Science Laboratory

## 📋 Student Information
| Field | Detail |
|-------|---------|
| **Student** | **Rogelio Herbert Novelo Zapata** |
| **Student ID** | **2209130** |
| **Grade** | **9th Quarter** |
| **Project** | **Data Science & Automation Workshop** |

## 🎯 Project Overview

This repository contains the practical evidence for the automation workshop. The main objective was to deploy a production-ready environment using **Docker** and **n8n**, as well as implementing workflows for modern data analysis.

### 🏆 Achieved Objectives
* **Environment Setup:** Successful deployment of Docker and Docker Compose containers.
* **API Integration:** Creation of real-world data pipelines using public APIs.
* **AI Integration:** Implementation of AI nodes for content analysis.
* **Monitoring:** Configuration of alert systems and "No-Code" automation.

## 📚 Complete Class Materials

### **Core Files**
- 🗺️ **[3-HOUR-N8N-CLASS-PLAN.md](./3-HOUR-N8N-CLASS-PLAN.md)** - Complete class structure and learning objectives
- 👨‍🏫 **[INSTRUCTOR-GUIDE.md](./INSTRUCTOR-GUIDE.md)** - Detailed teaching notes and strategies
- 📖 **[STUDENT-QUICK-REFERENCE.md](./STUDENT-QUICK-REFERENCE.md)** - Essential cheat sheet and troubleshooting
- ⚙️ **[SETUP-GUIDE.md](./SETUP-GUIDE.md)** - Complete environment setup instructions

### **Hands-On Workflows**
1. 🎭 **[WORKFLOW-1-BASIC-JOKE-ANALYZER.md](./WORKFLOW-1-BASIC-JOKE-ANALYZER.md)** - Introduction to n8n fundamentals
2. 📈 **[WORKFLOW-2-CRYPTO-TREND-TRACKER.md](./WORKFLOW-2-CRYPTO-TREND-TRACKER.md)** - Real-time market intelligence system
3. 🧠 **[WORKFLOW-3-AI-CONTENT-ANALYZER.md](./WORKFLOW-3-AI-CONTENT-ANALYZER.md)** - AI-powered content analysis and sentiment detection

## 🚀 Quick Start for Students

### Prerequisites
- Docker & Docker Compose installed
- 4GB+ RAM available
- Stable internet connection

### Setup (5 minutes)
```bash
# 1. Copy environment configuration
cp .env.student .env

# 2. Generate encryption key and add to .env
openssl rand -base64 32

# 3. Start n8n environment
docker-compose up -d

# 4. Access n8n at http://localhost:5678
# Login: student / automation2025
```

## 🎓 Modern Data Science Trends Covered

### **Industry-Relevant Skills**
- ✅ **No-Code/Low-Code Development** - Democratizing data science
- ✅ **API-First Data Ecosystems** - Modern microservices architecture  
- ✅ **Real-Time Data Processing** - Streaming and event-driven systems
- ✅ **Intelligent Automation** - AI-powered decision making
- ✅ **Automated Monitoring** - Production-ready alert systems

### **Career Applications**
- **Financial Services**: Automated trading alerts, risk monitoring
- **Healthcare**: Patient data aggregation, research automation  
- **Marketing**: Campaign optimization, customer journey automation
- **Research**: Data collection, analysis pipeline automation
- **Startups**: Rapid MVP development, operational efficiency

## 🏗️ Technical Features

- 🐳 Complete Docker setup with docker-compose
- 🗄️ PostgreSQL database for production-ready persistence
- 🔒 Basic authentication enabled by default
- 📦 Data persistence with Docker volumes
- 🌍 Configurable timezone and webhook URLs
- 🔐 Encryption key support for sensitive data
- 🤖 AI/ML integration examples without requiring credentials

## Quick Start

### Prerequisites

- Docker installed on your system
- Docker Compose installed

### 1. Clone and Setup

```bash
git clone <your-repo-url>
cd n8n
```

### 2. Configure Environment Variables

Copy and edit the `.env` file:

```bash
cp .env .env.local
```

**Important**: Edit `.env.local` and change the default passwords:

```bash
# Change these values!
N8N_BASIC_AUTH_USER=your_username
N8N_BASIC_AUTH_PASSWORD=your_secure_password
POSTGRES_PASSWORD=your_secure_db_password

# Generate a random encryption key
N8N_ENCRYPTION_KEY=$(openssl rand -base64 32)
```

### 3. Start the Services

```bash
docker-compose --env-file .env.local up -d
```

### 4. Access n8n

Open your browser and navigate to:
- **URL**: http://localhost:5678
- **Username**: The value you set for `N8N_BASIC_AUTH_USER`
- **Password**: The value you set for `N8N_BASIC_AUTH_PASSWORD`

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `N8N_BASIC_AUTH_USER` | n8n admin username | `admin` |
| `N8N_BASIC_AUTH_PASSWORD` | n8n admin password | `change_me_please` |
| `GENERIC_TIMEZONE` | Timezone for n8n | `UTC` |
| `N8N_HOST` | Hostname for n8n | `localhost` |
| `N8N_PROTOCOL` | Protocol (http/https) | `http` |
| `WEBHOOK_URL` | Webhook base URL | `http://localhost:5678` |
| `N8N_ENCRYPTION_KEY` | Encryption key for sensitive data | _(empty)_ |
| `POSTGRES_USER` | Database username | `n8n` |
| `POSTGRES_PASSWORD` | Database password | `n8n_db_password` |
| `POSTGRES_DB` | Database name | `n8n` |

### Generating Encryption Key

Generate a secure encryption key:

```bash
openssl rand -base64 32
```

Add this to your `.env.local` file as `N8N_ENCRYPTION_KEY`.

## Production Deployment

### HTTPS Setup

For production, you should:

1. Use a reverse proxy (nginx, traefik) with SSL certificates
2. Update environment variables:
   ```bash
   N8N_PROTOCOL=https
   N8N_HOST=your-domain.com
   WEBHOOK_URL=https://your-domain.com
   ```

### Security Recommendations

1. **Change default passwords** in `.env.local`
2. **Generate a strong encryption key**
3. **Use HTTPS** in production
4. **Restrict database access** to the n8n service only
5. **Regular backups** of the PostgreSQL database

### Email Configuration (Optional)

To enable email notifications, uncomment and configure these in `.env.local`:

```bash
N8N_EMAIL_MODE=smtp
N8N_SMTP_HOST=smtp.gmail.com
N8N_SMTP_PORT=587
N8N_SMTP_USER=your-email@gmail.com
N8N_SMTP_PASS=your-app-password
N8N_SMTP_SENDER=your-email@gmail.com
```

## Commands

### Start services
```bash
docker-compose up -d
```

### Stop services
```bash
docker-compose down
```

### View logs
```bash
docker-compose logs -f n8n
docker-compose logs -f postgres
```

### Update n8n
```bash
docker-compose pull
docker-compose up -d
```

### Backup database
```bash
docker-compose exec postgres pg_dump -U n8n n8n > backup.sql
```

### Restore database
```bash
docker-compose exec -T postgres psql -U n8n -d n8n < backup.sql
```

## Data Persistence

Your data is persisted using Docker volumes:

- **n8n_storage**: Contains workflows, credentials, and settings
- **postgres_storage**: Contains the PostgreSQL database

These volumes will persist even if containers are removed.

## Troubleshooting

### Container won't start

1. Check logs: `docker-compose logs n8n`
2. Verify environment variables in `.env.local`
3. Ensure ports 5678 is available

### Database connection issues

1. Wait for PostgreSQL to be ready (may take a minute on first start)
2. Check postgres logs: `docker-compose logs postgres`
3. Verify database credentials match in both services

### Reset everything

To start fresh (⚠️ **This will delete all data**):

```bash
docker-compose down -v
docker-compose up -d
```

## Support

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [Docker Documentation](https://docs.docker.com/)

## License

This Docker setup is provided as-is. n8n itself has its own licensing terms.
