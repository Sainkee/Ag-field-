# AgFieldMemory — Public demo

This repository contains public developer-facing components for AgFieldMemory: API contract, a mock server, a small Python SDK, and synthetic example data. The repository is a safe demo — sensitive data, production ingest pipelines, trained models, and precise field geometry are private.

## Run the demo (quick)
1. Create and activate a virtual environment (Python 3.9+):

	 ```bash
	 python -m venv venv
	 source venv/bin/activate
	 pip install -r requirements.txt
	 ```

2. Generate synthetic example data:

	 ```bash
	 python tools/generate_synthetic_data.py
	 ```

3. Start the mock server:

	 ```bash
	 python mock-server/app.py
	 ```

4. Run the Python SDK example:

	 ```bash
	 cd sdk/python
	 python example_run.py
	 ```

## Inputs & Outputs (Example)
Endpoint: `POST /parse-practice`

Example request (JSON):

```json
{
	"text": "04/06/2024: applied compost 100kg/ha and sowed millet"
}
```

Example curl:

```bash
curl -X POST http://127.0.0.1:5000/parse-practice \
	-H 'Content-Type: application/json' \
	-d '{"text":"04/06/2024: applied compost 100kg/ha and sowed millet"}'
```

Example response (JSON):

```json
{
	"structured": {
		"date": "2024-06-04",
		"practice_type": "fertilizer",
		"product": "compost",
		"amount": "100kg/ha",
		"crop": "millet",
		"notes": "04/06/2024: applied compost 100kg/ha and sowed millet"
	}
}
```

Notes:
- Use the synthetic CSV created at `examples/synthetic/practice_logs.csv` for local testing. Do NOT add real farmer data to this public repo.
- All demo code uses simplified parsing rules for illustration only.

## Contributing
See `CONTRIBUTING.md` for contribution guidelines and starter issues in `STARTER_ISSUES.md`.

License: Apache-2.0