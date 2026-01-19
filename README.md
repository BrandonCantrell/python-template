# __PROJECT_NAME__

__PROJECT_DESCRIPTION__

## Setup Checklist

### 1. Replace Placeholders

Search and replace:

| Placeholder | Description |
|-------------|-------------|
| `__PROJECT_NAME__` | Your project name (lowercase, underscores) |
| `__PROJECT_DESCRIPTION__` | Short description |

Also rename `src/__PROJECT_NAME__/` to match your project name.

### 2. Install

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows

# Install with dev dependencies
pip install -e ".[dev]"
```

### 3. Development

```bash
# Run tests
pytest

# Lint
ruff check .

# Format
ruff format .
```

## CI

Pushes and PRs to `main` run:
- Linting (ruff)
- Format checking
- Tests (pytest)
