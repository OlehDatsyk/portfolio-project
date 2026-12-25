# API Portfolio Project
This project demonstrates API coding best practices using Python and FastAPI.

This project was built from examples from the book 
 [Hands-On APIs For API and Data Science](https://handsonapibook.com/).

## Running the tests

Each chapter's finished code has its own tests. From `chapterN/complete/` (N = 3 to 6):

```bash
pip install -r requirements.txt
python -m pytest
```

The chapter 7 SDK tests call a running API. Start the chapter 6 API first (`uvicorn main:app --host 0.0.0.0 --port 8000` from `chapter6/complete/`), then from `chapter7/complete/sdk/`:

```bash
pip install -e . pandas
SWC_API_BASE_URL=http://0.0.0.0:8000 python -m pytest
```

On Windows, `0.0.0.0` is not a valid address to connect to, so run the SDK tests on Linux, macOS or WSL (or in CI).

GitHub Actions (`.github/workflows/ci.yml`) runs all of these on every push to `main` and every pull request.
