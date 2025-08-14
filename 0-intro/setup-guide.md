# Setup Guide 🛠️

This guide will help you set up your development environment for the Engineering Bootcamp.

## 📋 System Requirements

- **Operating System**: Windows 10+, macOS 10.15+, or Ubuntu 18.04+
- **RAM**: Minimum 8GB (16GB recommended)
- **Storage**: At least 10GB free space
- **Internet**: Stable internet connection

## 🐍 Python Setup

### 1. Install Python

**Windows:**
1. Download Python 3.11+ from [python.org](https://www.python.org/downloads/)
2. Run the installer with "Add Python to PATH" checked
3. Verify installation: `python --version`

**macOS:**
```bash
# Using Homebrew
brew install python@3.11

# Or download from python.org
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip
```

### 2. Create Virtual Environment

```bash
# Navigate to your project directory
cd engboot

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## 🗄️ Database Setup

### PostgreSQL

**Option 1: Docker (Recommended)**
```bash
# Start PostgreSQL using docker-compose
docker-compose up postgres -d
```

**Option 2: Local Installation**

**Windows:**
1. Download from [postgresql.org](https://www.postgresql.org/download/windows/)
2. Install with default settings
3. Note down password for user 'postgres'

**macOS:**
```bash
brew install postgresql
brew services start postgresql
```

**Linux:**
```bash
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

## ☁️ AWS Setup

### 1. Create AWS Account
1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Create a free account
3. Set up billing alerts

### 2. Install AWS CLI

**Windows:**
```bash
# Using pip
pip install awscli

# Or download MSI installer from AWS
```

**macOS:**
```bash
brew install awscli
```

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### 3. Configure AWS CLI
```bash
aws configure
# Enter your Access Key ID, Secret Access Key, region, and output format
```

## 🎨 Frontend Setup

### Node.js and npm

**Windows:**
1. Download from [nodejs.org](https://nodejs.org)
2. Install with default settings

**macOS:**
```bash
brew install node
```

**Linux:**
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### Install Frontend Dependencies
```bash
# Navigate to engboot directory
cd engboot

# Install dependencies
npm install
```

## 🐳 Docker Setup (Optional)

### Install Docker

**Windows:**
1. Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop)
2. Install and restart computer
3. Start Docker Desktop

**macOS:**
```bash
brew install --cask docker
```

**Linux:**
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

### Start Local Infrastructure
```bash
# Start all services
docker-compose up -d

# Check services
docker-compose ps
```

## 🔧 IDE Setup

### VS Code (Recommended)

1. Download from [code.visualstudio.com](https://code.visualstudio.com)
2. Install recommended extensions:
   - Python
   - Pylance
   - PostgreSQL
   - Docker
   - ES7+ React/Redux/React-Native snippets
   - Prettier - Code formatter

### Alternative IDEs
- **PyCharm**: Professional Python IDE
- **Sublime Text**: Lightweight text editor
- **Vim/Emacs**: For advanced users

## ✅ Verification

Run these commands to verify your setup:

```bash
# Python
python --version
pip list

# Node.js
node --version
npm --version

# Docker
docker --version
docker-compose --version

# AWS CLI
aws --version
```

## 🚀 Next Steps

1. ✅ Complete the setup above
2. 📖 Read the [Tooling Guide](tooling.md)
3. 🎯 Start with [Module 1: Core Programming](../1-core-programming/)
4. 💻 Complete your first exercise!

## 🆘 Troubleshooting

### Common Issues

**Python not found:**
- Ensure Python is added to PATH
- Restart terminal after installation

**Permission errors:**
- Use `sudo` on Linux/macOS
- Run as Administrator on Windows

**Docker issues:**
- Ensure Docker Desktop is running
- Check if virtualization is enabled in BIOS

**AWS CLI errors:**
- Verify credentials are correct
- Check region settings

### Getting Help

- Check the [Reference Materials](../reference-materials/) for quick guides
- Search online for specific error messages
- Ask in the community forum or chat

---

**You're all set!** 🎉 Time to start coding!
