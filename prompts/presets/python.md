# Python Project Guidelines

When scaffolding a Python project, apply these additional considerations:

## Tech Stack Assumptions
- Python 3.9+
- Framework: Django, Flask, FastAPI, or standalone
- Package manager: pip, poetry, or pipenv
- Type checking: Optional (mypy)

## Key Directories
```
src/
├── app/            # Main application code
│   ├── api/        # API routes (if web app)
│   ├── models/     # Data models
│   ├── services/   # Business logic
│   └── utils/      # Utility functions
├── tests/          # Test files
├── scripts/        # Standalone scripts
└── config/         # Configuration
```

## Common Commands
```bash
# Virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\activate   # Windows

# Dependencies
pip install -r requirements.txt
pip freeze > requirements.txt

# Running
python -m app.main
python manage.py runserver  # Django

# Testing
pytest
pytest --cov=app
```

## Development Rules
- Use virtual environments always
- Type hints for function signatures
- Docstrings for public functions
- Follow PEP 8 style guide
- Keep requirements.txt updated

## Configuration Files
```
pyproject.toml      # Modern Python config
requirements.txt    # Dependencies
requirements-dev.txt # Dev dependencies
.python-version     # Python version (pyenv)
```

## Testing Approach
- pytest for test framework
- pytest-cov for coverage
- Factory Boy for fixtures
- Mock for external services
