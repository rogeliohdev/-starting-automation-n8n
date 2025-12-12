# 🚀 N8N Class Setup Guide
## Complete Environment Setup for Students & Instructors

### 📋 **Quick Start Checklist**

#### **Before Class (Students)**
- [ ] Install Docker Desktop
- [ ] Install Docker Compose
- [ ] Clone/download the class repository
- [ ] Test basic Docker functionality
- [ ] Download required files

#### **During Class Setup (5 minutes)**
- [ ] Copy `.env.student` to `.env`
- [ ] Generate encryption key
- [ ] Start n8n environment
- [ ] Access n8n interface
- [ ] Verify connectivity

---

## 💻 **System Requirements**

### **Minimum Requirements**
- **OS**: Windows 10+, macOS 10.14+, Ubuntu 18.04+
- **RAM**: 4GB available (8GB recommended)
- **Storage**: 2GB free space
- **Internet**: Stable connection for API calls
- **Browser**: Chrome, Firefox, Safari, or Edge (latest versions)

### **Recommended Setup**
- **RAM**: 8GB+ for smooth Docker performance
- **CPU**: Multi-core processor (i5/Ryzen 5 or better)
- **SSD**: For faster Docker container startup
- **Dual Monitor**: One for n8n interface, one for documentation

---

## 🐳 **Docker Installation**

### **Windows Installation**
1. Download Docker Desktop from: https://docker.com/products/docker-desktop
2. Run installer with administrator privileges
3. Enable WSL2 integration if prompted
4. Restart computer after installation
5. Verify installation:
   ```powershell
   docker --version
   docker-compose --version
   ```

**Windows Troubleshooting:**
- Enable Hyper-V in Windows Features
- Ensure virtualization is enabled in BIOS
- For Windows Home: Install WSL2 first

### **macOS Installation**
1. Download Docker Desktop for Mac from: https://docker.com/products/docker-desktop
2. Drag Docker.app to Applications folder
3. Launch Docker Desktop and complete setup
4. Verify installation:
   ```bash
   docker --version
   docker-compose --version
   ```

**macOS Troubleshooting:**
- Allow Docker in System Preferences > Security & Privacy
- Ensure sufficient disk space allocated to Docker
- For older Macs: Use Docker Toolbox as alternative

### **Linux Installation (Ubuntu/Debian)**
```bash
# Update package index
sudo apt update

# Install required packages
sudo apt install apt-transport-https ca-certificates curl software-properties-common

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Add Docker repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Install Docker
sudo apt update
sudo apt install docker-ce

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, then verify
docker --version
docker-compose --version
```

---

## ⚙️ **N8N Environment Setup**

### **Step 1: Download Class Materials**
```bash
# Clone the repository
git clone <repository-url>
cd UPY-Trends-In-DS-9A-2025/laboratories/1.-starting-automation-n8n

# Or download ZIP and extract
```

### **Step 2: Create Environment Configuration**
```bash
# Copy the student template
cp .env.student .env

# Generate a secure encryption key (required)
# On macOS/Linux:
openssl rand -base64 32

# On Windows (PowerShell):
[System.Convert]::ToBase64String((1..32 | ForEach {Get-Random -Maximum 256}))

# Add the generated key to your .env file
```

**Example .env file:**
```bash
# Database Configuration
POSTGRES_USER=n8n
POSTGRES_PASSWORD=student_secure_123
POSTGRES_DB=n8n

# n8n Authentication
N8N_BASIC_AUTH_USER=student
N8N_BASIC_AUTH_PASSWORD=automation2025

# Configuration
GENERIC_TIMEZONE=America/Mexico_City
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http
WEBHOOK_URL=http://localhost:5678

# IMPORTANT: Replace with your generated key
N8N_ENCRYPTION_KEY=your_generated_32_character_key_here
```

### **Step 3: Start the N8N Environment**
```bash
# Start all services in background
docker-compose up -d

# Check if services are running
docker-compose ps

# View logs if needed
docker-compose logs n8n
docker-compose logs postgres
```

### **Step 4: Access N8N Interface**
1. Open browser and go to: `http://localhost:5678`
2. Login with credentials:
   - **Username**: `student`
   - **Password**: `automation2025`
3. You should see the n8n workflow editor

### **Step 5: Verify Everything Works**
- Create a simple "Manual Trigger" → "Set" workflow
- Execute the workflow to test basic functionality
- Check that data flows between nodes

---

## 🔧 **Common Setup Issues & Solutions**

### **Issue: "Port 5678 already in use"**
**Solutions:**
```bash
# Check what's using the port
lsof -i :5678        # macOS/Linux
netstat -ano | findstr :5678  # Windows

# Kill the process or change port in docker-compose.yml
ports:
  - "5679:5678"  # Use port 5679 instead
```

### **Issue: "Docker daemon not running"**
**Solutions:**
- **Windows/Mac**: Start Docker Desktop application
- **Linux**: `sudo systemctl start docker`
- Check Docker Desktop settings and restart if necessary

### **Issue: "Permission denied"**
**Solutions:**
- **Linux**: Add user to docker group: `sudo usermod -aG docker $USER`
- **Windows**: Run PowerShell/Command Prompt as Administrator
- **macOS**: Check Docker Desktop has necessary permissions

### **Issue: "Database connection failed"**
**Solutions:**
```bash
# Reset the database
docker-compose down -v
docker-compose up -d

# Check PostgreSQL logs
docker-compose logs postgres

# Verify database credentials match in .env file
```

### **Issue: "n8n interface won't load"**
**Solutions:**
1. Wait 1-2 minutes for full startup
2. Check if containers are running: `docker-compose ps`
3. Clear browser cache and cookies
4. Try incognito/private browsing mode
5. Check firewall isn't blocking port 5678

---

## 🌐 **Network & API Considerations**

### **Classroom Network Setup**
- Ensure classroom network allows outbound HTTPS (port 443)
- Test API endpoints beforehand
- Consider bandwidth limitations with 20+ students
- Have mobile hotspot backup for critical demos

### **API Rate Limiting Management**
- **CoinGecko API**: 10-30 calls per minute (free tier)
- **NewsAPI**: 1,000 requests per day (free tier)
- **Chuck Norris API**: No rate limit
- **JSONPlaceholder**: No rate limit

**Rate Limiting Solutions:**
- Use different API keys for different student groups
- Implement delays between student executions
- Cache API responses for identical requests
- Have offline data files as backup

---

## 📱 **Mobile/Tablet Alternative**

### **If Laptop Issues Occur**
1. **n8n Cloud Free Tier**: https://app.n8n.cloud (requires signup)
2. **Replit**: Online IDE with Docker support
3. **GitHub Codespaces**: Cloud development environment
4. **Pair Programming**: Share with classmate

### **Mobile-Friendly Resources**
- Read documentation on mobile browser
- Use phone as hotspot if WiFi fails
- Take photos of whiteboard/projector for notes

---

## 🎯 **Class Day Preparation**

### **For Students (Night Before)**
- [ ] Charge laptop fully
- [ ] Download/update Docker Desktop
- [ ] Test internet connection
- [ ] Install a good text editor (VS Code recommended)
- [ ] Bookmark important URLs
- [ ] Prepare questions about automation/data science

### **For Instructors**
- [ ] Test all workflows on classroom network
- [ ] Prepare backup Docker images on USB drives
- [ ] Set up screen sharing/projection
- [ ] Have backup laptop ready
- [ ] Print troubleshooting guides
- [ ] Test all APIs from classroom location

### **Emergency Backup Plan**
- **No Internet**: Use pre-recorded workflow demos + discussion
- **Docker Issues**: Switch to n8n cloud demo accounts
- **API Failures**: Use JSONPlaceholder mock data
- **Power Issues**: Have extension cords and power strips ready

---

## 🔍 **Testing Your Setup**

### **Basic Functionality Test**
```bash
# Check Docker is working
docker run hello-world

# Check Docker Compose
docker-compose --version

# Test n8n startup
cd /path/to/n8n/folder
docker-compose up -d
curl http://localhost:5678

# Should return n8n login page HTML
```

### **API Connectivity Test**
```bash
# Test APIs we'll use in class
curl "https://api.chucknorris.io/jokes/random"
curl "https://jsonplaceholder.typicode.com/posts/1"
curl "https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd"
```

### **Full Workflow Test**
Create this simple test workflow in n8n:
1. **Manual Trigger**
2. **HTTP Request** → `https://api.chucknorris.io/jokes/random`
3. **Set Node** → Extract joke text
4. Execute and verify data flows correctly

---

## 📞 **Support Resources**

### **During Setup Issues**
- **Class Discord/Slack**: Ask for help from classmates
- **Stack Overflow**: Search for Docker/n8n specific issues
- **Docker Documentation**: https://docs.docker.com/
- **n8n Community**: https://community.n8n.io/

### **Emergency Contacts**
- **Instructor Email**: [your-email@university.edu]
- **TA/Assistant Contact**: [ta-email@university.edu]
- **IT Support**: [it-support-phone-number]

---

## ✅ **Ready to Go Checklist**

Before class starts, ensure you can check ALL of these:

- [ ] Docker Desktop is running
- [ ] `docker-compose ps` shows n8n and postgres as "Up"
- [ ] Browser can access `http://localhost:5678`
- [ ] You can log in with student credentials
- [ ] You can create and execute a simple workflow
- [ ] Internet connection is stable
- [ ] You have the class materials downloaded
- [ ] Your laptop is charged and ready

---

**🎉 You're all set!** Ready to dive into the exciting world of automation and data science with n8n!

**Remember**: Setup issues are learning opportunities too. Don't stress - we'll help you get everything working during class! 🚀
