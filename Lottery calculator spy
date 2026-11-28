# Lottery Engine

Python 9-PERM and Escape From Machine calculator deployed as a Flask API.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Run the CLI

```bash
python lottery_perm_calculator.py --win 60 21 43 54 73 --mac 62 1 45 34 37
```

## Render deployment

1. Push this repository to GitHub.
2. Open Render.
3. Choose New > Blueprint.
4. Select the repository.
5. Render will read render.yaml.
6. Wait for the service to deploy.
7. Open /health.

## API

### Health check
GET /health

### Calculate
POST /api/calculate with {"win": [60,21,43,54,73], "mac": [62,1,45,34,37]}

## Example response
```json
{
  "winning": {"running": 251, "balance": 178, "digits": [2,5,1], "perm_9": ["63","61","37","11","79","11","91","14","16"]},
  "escape": {"escaped_numbers": ["02","20","35","53","11"], "unique_escape_bankers": ["02","11","20","35","53"]}
}
```
