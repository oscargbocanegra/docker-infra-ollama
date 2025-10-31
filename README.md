# 🤖 Ollama + Open WebUI Setup

> **Stack:** Native Ollama (GPU) + Open WebUI (Docker)  
> **Last Updated:** October 30, 2025  
> **Configuration:** WebUI-only container connected to native Ollama

---

## 🚀 Quick Start

### Access Open WebUI

```
http://192.168.80.200:3000
```

### Start Services

```powershell
# 1. Ensure native Ollama is running on Windows
ollama serve

# 2. Start Open WebUI container
cd d:\dockerInfraProjects\ollama\docker
docker-compose -f docker-compose.webui-only.yml up -d
```

### Stop Services

```powershell
cd d:\dockerInfraProjects\ollama\docker
docker-compose -f docker-compose.webui-only.yml down
```

---

## 📁 Project Structure

```
d:/dockerInfraProjects/ollama/
├── 📄 README.md                          # This file
└── 📁 docker/
    ├── docker-compose.webui-only.yml     # WebUI configuration
    ├── docker-compose.yml                # Full stack (not used)
    ├── nginx.conf                        # Nginx config (if needed)
    └── 📁 scripts/                       # Management scripts
        ├── launch-jupyter.ps1
        ├── startup-services.ps1
        └── stop-jupyter.ps1

d:/dockerVolumes/ollama/
└── 📁 webui_data/                        # ✅ Persistent WebUI data
    ├── webui.db                          # User database
    ├── audio/                            # Audio generations
    ├── embedding/                        # Embedding models
    ├── image/                            # Image generations
    └── whisper/                          # Speech-to-text models
```

### Infrastructure vs Data Separation

| Location | Purpose | Versioned |
|----------|---------|-----------|
| **d:/dockerInfraProjects/ollama/** | Docker configurations, scripts | ✅ Yes (Git) |
| **d:/dockerVolumes/ollama/** | User data, conversations, settings | ❌ No (persistent, gitignored) |
| **C:\Users\master\\.ollama\\** | Native Ollama models on Windows | ❌ No (OS managed) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Windows Host                              │
│                 192.168.80.200                               │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Native Ollama Service (GPU-enabled)               │    │
│  │  Port: 11434                                       │    │
│  │  Models: C:\Users\master\.ollama\models\          │    │
│  │  - llama3.1:8b (4.9GB)                             │    │
│  │  - mistral:7b (4.4GB)                              │    │
│  │  - [your models]                                   │    │
│  └────────────────────────────────────────────────────┘    │
│                           ↓                                  │
│                  host.docker.internal                        │
│                           ↓                                  │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Docker Container: ollama-webui                    │    │
│  │  Port: 3000 → 8080                                 │    │
│  │  Volume: d:/dockerVolumes/ollama/webui_data       │    │
│  │  - User interface                                  │    │
│  │  - Conversations history                           │    │
│  │  - User settings                                   │    │
│  └────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

**Why this architecture?**

- ✅ **GPU Access**: Native Ollama on Windows has direct GPU access (no WSL2 driver issues)
- ✅ **Better Performance**: Native Windows installation faster than Docker on WSL2
- ✅ **Simpler Setup**: No need for GPU passthrough configuration
- ✅ **Easy Management**: Use `ollama` CLI directly on Windows
- ✅ **Persistent Data**: WebUI data in dockerVolumes, models managed by OS

---

## 🎯 Features

### Current Configuration

| Component | Version | Location | Purpose |
|-----------|---------|----------|---------|
| **Ollama** | Latest | Native Windows (C:\Users\master\\.ollama) | LLM inference engine |
| **Open WebUI** | main | Docker container | Web interface |
| **GPU** | RTX 2080 Ti (11GB) | Native access | Model acceleration |
| **Storage** | D:\ drive | dockerVolumes/ollama | Persistent data |

### Resource Allocation

- **WebUI Container**: 2GB RAM, 2 CPUs
- **Ollama Service**: Direct OS access (no limits)
- **Models**: Stored natively in Windows user profile
- **WebUI Data**: 2MB (conversations, settings, uploads)

### Key Features

- ✅ **GPU-accelerated** inference via native Ollama
- ✅ **Web interface** accessible across network
- ✅ **No authentication** (development mode)
- ✅ **Persistent conversations** and settings
- ✅ **Multi-user** support
- ✅ **Speech-to-text** (Whisper models)
- ✅ **Embeddings** support (sentence-transformers)
- ✅ **Auto-restart** on failure

---

## 🛠️ Container Management

### Basic Commands

```powershell
# Navigate to docker folder
cd d:\dockerInfraProjects\ollama\docker

# Start WebUI
docker-compose -f docker-compose.webui-only.yml up -d

# Stop WebUI
docker-compose -f docker-compose.webui-only.yml down

# Restart WebUI
docker-compose -f docker-compose.webui-only.yml restart

# View logs
docker logs ollama-webui --tail 50 --follow

# Check status
docker ps --filter name=ollama-webui

# Access container shell
docker exec -it ollama-webui sh
```

### Native Ollama Commands

```powershell
# Check Ollama status
ollama list

# Pull a new model
ollama pull llama3.1:8b

# Remove a model
ollama rm model_name

# Run model from command line
ollama run llama3.1:8b

# Check Ollama version
ollama --version

# View running models
curl http://localhost:11434/api/tags
```

---

## 📊 Current Models

### Installed Models

| Model | Size | Parameters | Use Case |
|-------|------|------------|----------|
| **llama3.1:8b** | 4.9GB | 8 billion | General purpose, coding |
| **mistral:7b** | 4.4GB | 7 billion | Fast inference, classification |

### Download New Models

```powershell
# Small models (2-3GB)
ollama pull phi3:mini          # 2.3GB - Very fast
ollama pull gemma:2b           # 1.4GB - Ultra fast

# Medium models (4-5GB)
ollama pull llama3.1:8b        # 4.9GB - Balanced (already installed)
ollama pull mistral:7b         # 4.4GB - Fast (already installed)

# Large models (7-8GB)
ollama pull llama3.1:13b       # 7.3GB - High quality
ollama pull mixtral:8x7b       # 26GB - Very powerful

# Specialized models
ollama pull codellama:7b       # 3.8GB - Code generation
ollama pull deepseek-coder:6.7b # 3.8GB - Code completion
```

**Note:** Models are stored in `C:\Users\master\.ollama\models\`

---

## 🔧 Configuration

### docker-compose.webui-only.yml

```yaml
services:
  ollama-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: ollama-webui
    restart: unless-stopped
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
      - WEBUI_SECRET_KEY=ollama-webui-secret-key-change-this
      - WEBUI_AUTH=false
      - ENABLE_SIGNUP=true
      - ENABLE_LOGIN_FORM=true
    volumes:
      - d:/dockerVolumes/ollama/webui_data:/app/backend/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      - ollama_network
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2.0'

networks:
  ollama_network:
    driver: bridge
```

### Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `OLLAMA_BASE_URL` | http://host.docker.internal:11434 | Connect to native Ollama |
| `WEBUI_AUTH` | false | Disable authentication (dev mode) |
| `ENABLE_SIGNUP` | true | Allow user registration |
| `ENABLE_LOGIN_FORM` | true | Show login form |

---

## 🔐 Security

### Current Configuration

- ✅ **Internal network only** - Not exposed to internet
- ✅ **Container isolation** - WebUI runs in isolated container

### Production Recommendations

If exposing outside your local network:

1. **Enable authentication**
   ```yaml
   environment:
     - WEBUI_AUTH=true
     - WEBUI_SECRET_KEY=generate-strong-random-key
   ```

2. **Use HTTPS**
   - Configure nginx reverse proxy with SSL
   - Use Let's Encrypt certificates

3. **Firewall rules**
   - Limit access by IP range
   - Close port 3000 on firewall

4. **Regular backups**
   - Backup `d:/dockerVolumes/ollama/webui_data`

---

## 🚨 Troubleshooting

### WebUI can't connect to Ollama

**Symptoms:**
- "Could not connect to Ollama server" error
- Models don't load in WebUI

**Solutions:**

1. **Check Ollama is running**
   ```powershell
   # Test Ollama API
   curl http://localhost:11434/api/tags
   
   # If not running, start it
   ollama serve
   ```

2. **Verify Docker network**
   ```powershell
   # Test from inside container
   docker exec ollama-webui curl http://host.docker.internal:11434/api/tags
   ```

3. **Check firewall**
   - Ensure port 11434 is not blocked
   - Allow Docker Desktop in Windows Firewall

---

### WebUI container won't start

**Check logs:**
```powershell
docker logs ollama-webui --tail 100
```

**Common issues:**

1. **Port 3000 already in use**
   ```powershell
   # Find what's using port 3000
   netstat -ano | findstr :3000
   
   # Change port in docker-compose.webui-only.yml
   ports:
     - "3001:8080"  # Use different port
   ```

2. **Volume mount issues**
   ```powershell
   # Check volume exists
   Test-Path d:\dockerVolumes\ollama\webui_data
   
   # Recreate if missing
   New-Item -ItemType Directory -Path d:\dockerVolumes\ollama\webui_data -Force
   ```

---

### Models are slow

**Possible causes:**

1. **CPU mode** - Ollama not using GPU
   ```powershell
   # Check if GPU is detected
   nvidia-smi
   
   # Restart Ollama to detect GPU
   # (Close Ollama from system tray, then run)
   ollama serve
   ```

2. **Model too large for VRAM**
   - RTX 2080 Ti has 11GB VRAM
   - Use smaller models (7B-13B parameters)

3. **System resources**
   ```powershell
   # Check system load
   Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
   ```

---

### Lost conversations or settings

**Cause:** WebUI data not persisted correctly

**Solution:**

1. **Verify volume mount**
   ```powershell
   docker inspect ollama-webui | Select-String -Pattern "webui_data"
   ```

2. **Check data exists**
   ```powershell
   Get-ChildItem d:\dockerVolumes\ollama\webui_data
   # Should show: webui.db, audio/, embedding/, etc.
   ```

3. **Restore from backup** (if available)
   ```powershell
   # Stop container
   docker-compose -f docker-compose.webui-only.yml down
   
   # Restore backup
   Copy-Item -Path backup\webui_data\* -Destination d:\dockerVolumes\ollama\webui_data -Recurse -Force
   
   # Start container
   docker-compose -f docker-compose.webui-only.yml up -d
   ```

---

## 📝 Changelog

### October 30, 2025 - v2.0.0

**Major Restructure:**
- ✅ **Moved webui_data** from dockerInfraProjects to dockerVolumes
- ✅ **Removed empty folders** (data, logs, models, native, nginx_logs, ssl)
- ✅ **Unified documentation** into single English README
- ✅ **Updated docker-compose** to use correct volume paths
- ✅ **Simplified structure** - Only docker/ folder in infrastructure
- ✅ **Clarified separation** between infrastructure (versioned) and data (persistent)

**Configuration Changes:**
- Changed from named volume `ollama_webui_data` to bind mount `d:/dockerVolumes/ollama/webui_data`
- Removed obsolete Spanish documentation files
- Updated paths to use dockerVolumes instead of dockerInfraProjects

**Architecture:**
- Native Ollama on Windows (GPU-enabled)
- Docker WebUI only (lightweight)
- Clear infrastructure vs data separation

---

## 🔗 Useful Links

- **WebUI Access:** http://192.168.80.200:3000
- **Ollama API:** http://localhost:11434
- **Ollama Documentation:** https://github.com/ollama/ollama
- **Open WebUI Documentation:** https://github.com/open-webui/open-webui
- **Model Library:** https://ollama.com/library

---

## 📄 License

This project uses:
- **Ollama** - MIT License
- **Open WebUI** - MIT License
- **Configuration files** - Internal use

---

**Created with ❤️ for efficient AI workflows**  
**Last updated:** October 30, 2025
