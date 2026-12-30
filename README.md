# Simple Social (FastAPI + Streamlit)

A simple social media app with user authentication, image/video uploads via ImageKit, a shared feed, and post deletion.

## Tech Stack

- **Backend:** FastAPI, FastAPI Users (JWT auth), SQLAlchemy (async), SQLite (`aiosqlite`)
- **Media Storage:** ImageKit
- **Frontend:** Streamlit

## Setup

1. Install dependencies (with [uv](https://docs.astral.sh/uv/)):
   ```bash
   uv sync
   ```

2. Create a `.env` file in the project root:
   ```env
   IMAGEKIT_PRIVATE_KEY=your_private_key
   IMAGEKIT_PUBLIC_KEY=your_public_key
   IMAGEKIT_URL=https://ik.imagekit.io/your_id
   ```

## Running the App

Start the FastAPI backend (runs on `http://127.0.0.1:8001` by default, configurable via `PORT`):
```bash
uv run python main.py
```

In a separate terminal, start the Streamlit frontend (runs on `http://localhost:8501`):
```bash
uv run streamlit run frontend.py
```

API docs are available at `http://127.0.0.1:8001/docs`.

## Main Endpoints

- `POST /auth/register` — Register a new user
- `POST /auth/jwt/login` — Log in and receive a JWT token
- `GET /users/me` — Get current authenticated user
- `POST /upload` — Upload an image or video with a caption
- `GET /feed` — Fetch all posts (newest first)
- `DELETE /posts/{post_id}` — Delete a post owned by the current user
