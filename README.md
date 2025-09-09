# EmoTune

## Overview
This project aims to develop a full-stack application integrating a modern frontend, a robust backend API, and machine learning capabilities. It is designed to provide seamless user experiences through interactive interfaces, efficient data processing, and intelligent predictions or automation powered by ML models.

## Repository Structure
- `frontend/` - Frontend application (React or Next.js)
- `backend/` - Backend API and services
- `ml/` - Machine learning models and scripts
- `docs/` - Documentation files

## Getting Started

### Prerequisites
- Node.js 18+  
- Python 3.10+  
- Git  

### Setup

1. Clone the repository:
    ```
    git clone https://github.com/lostinspace06/EmoTune
    cd EmoTune
    ```

2. Set up backend and ML environment:
    ```
    cd backend
    python -m venv venv
    source venv/bin/activate    # On Windows: venv\Scripts\activate
    pip install -r requirements.txt
    ```

3. Set up frontend environment:
    ```
    cd ../frontend
    npm install
    ```

4. Create your own `.env` files based on `.env.example` in both backend and frontend folders.

### Running the Project

- Run backend:
    ```
    cd backend
    source venv/bin/activate
    uvicorn main:app --reload      # example if using FastAPI
    ```

- Run frontend:
    ```
    cd frontend
    npm run dev
    ```

## Notes
- The `.gitignore` file excludes temporary files, dependencies, virtual environments, and `.env` files.
- Make sure to never commit your real `.env` files with secrets.
