# Development Tooling 🛠️

This guide covers the essential tools and configurations for a productive development environment.

## 🔧 Essential Tools

### 1. Git Version Control

**Install Git:**
```bash
# Windows: Download from git-scm.com
# macOS:
brew install git

# Linux:
sudo apt install git
```

**Configure Git:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

### 2. Code Formatters

**Python - Black:**
```bash
pip install black
# Format code: black your_file.py
# Format directory: black .
```

**JavaScript/TypeScript - Prettier:**
```bash
npm install -g prettier
# Format code: prettier --write "**/*.{js,jsx,ts,tsx,json,css,md}"
```

### 3. Linters

**Python - Flake8:**
```bash
pip install flake8
# Lint code: flake8 your_file.py
```

**TypeScript - ESLint:**
```bash
npm install -g eslint
# Lint code: eslint your_file.ts
```

## 🐍 Python Development

### Virtual Environment Management

**Create and activate:**
```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Generate requirements:**
```bash
pip freeze > requirements.txt
```

### Python Tools

**Type Checking - MyPy:**
```bash
pip install mypy
mypy your_file.py
```

**Testing - Pytest:**
```bash
pip install pytest
pytest tests/
```

**Jupyter Notebooks:**
```bash
pip install jupyter
jupyter notebook
```

## 🎨 Frontend Development

### Node.js Package Management

**Install dependencies:**
```bash
npm install
# or
yarn install
```

**Development server:**
```bash
npm run dev
# or
yarn dev
```

**Build for production:**
```bash
npm run build
# or
yarn build
```

### React Development Tools

**React Developer Tools:**
- Install browser extension for Chrome/Firefox
- Helps debug React components

**Vite Dev Server:**
```bash
npm run dev
# Access at http://localhost:5173
```

## 🗄️ Database Tools

### PostgreSQL

**Command Line:**
```bash
# Connect to database
psql -h localhost -U engboot_user -d engboot

# Common commands:
\dt          # List tables
\d table_name # Describe table
\q           # Quit
```

**pgAdmin (Web Interface):**
- Access at http://localhost:5050
- Login: admin@engboot.com / admin123

### Database Migrations

**Alembic (Python):**
```bash
# Initialize migrations
alembic init migrations

# Create migration
alembic revision --autogenerate -m "Description"

# Apply migrations
alembic upgrade head
```

## ☁️ AWS Development

### AWS CLI Configuration

**Configure profiles:**
```bash
aws configure --profile dev
aws configure --profile prod
```

**Use specific profile:**
```bash
aws s3 ls --profile dev
```

### AWS Tools

**AWS SAM CLI:**
```bash
# Install SAM CLI
pip install aws-sam-cli

# Build and deploy
sam build
sam deploy --guided
```

**AWS CDK:**
```bash
npm install -g aws-cdk
cdk init app --language typescript
cdk deploy
```

## 🐳 Docker Development

### Docker Commands

**Build and run:**
```bash
# Build image
docker build -t myapp .

# Run container
docker run -p 8000:8000 myapp

# Run with docker-compose
docker-compose up -d
```

**Development workflow:**
```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 🔍 Debugging Tools

### Python Debugging

**VS Code Debugger:**
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        }
    ]
}
```

**pdb (Python Debugger):**
```python
import pdb; pdb.set_trace()  # Breakpoint
```

### Browser Debugging

**Chrome DevTools:**
- F12 to open
- Network tab for API calls
- Console for JavaScript debugging
- React DevTools extension

## 📝 Code Quality Tools

### Pre-commit Hooks

**Install pre-commit:**
```bash
pip install pre-commit
pre-commit install
```

**.pre-commit-config.yaml:**
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.11.0
    hooks:
      - id: black
  - repo: https://github.com/pycqa/flake8
    rev: 6.1.0
    hooks:
      - id: flake8
```

### Testing

**Python Testing:**
```bash
# Run tests
pytest

# Run with coverage
pytest --cov=app tests/

# Run specific test
pytest tests/test_api.py::test_get_user
```

**Frontend Testing:**
```bash
# Run tests
npm test

# Run with coverage
npm test -- --coverage
```

## 🚀 Performance Tools

### Python Profiling

**cProfile:**
```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()
# Your code here
profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats()
```

### React Profiling

**React Profiler:**
```jsx
import { Profiler } from 'react';

<Profiler id="App" onRender={callback}>
  <App />
</Profiler>
```

## 📚 Useful Extensions

### VS Code Extensions

**Python:**
- Python
- Pylance
- Python Docstring Generator
- Python Test Explorer

**Frontend:**
- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint
- Auto Rename Tag

**Database:**
- PostgreSQL
- SQLTools

**Docker:**
- Docker
- Remote - Containers

## 🎯 Best Practices

### Code Organization

1. **Use meaningful names** for variables, functions, and files
2. **Keep functions small** and focused on one task
3. **Write documentation** for complex logic
4. **Use type hints** in Python
5. **Follow consistent formatting** with Black/Prettier

### Git Workflow

1. **Create feature branches** for new work
2. **Write descriptive commit messages**
3. **Review code** before merging
4. **Keep commits atomic** and focused

### Testing Strategy

1. **Write tests first** (TDD approach)
2. **Test edge cases** and error conditions
3. **Maintain good test coverage**
4. **Use meaningful test names**

---

**Your development environment is now optimized for productivity!** 🚀
