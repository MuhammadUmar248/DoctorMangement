# Doctor Management System

A FastAPI-based doctor management system with MongoDB integration.

## Features

- Doctor registration and authentication
- Patient management
- Appointment scheduling
- JWT-based authentication
- MongoDB database integration

## Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Environment Variables

Create a `.env` file with the following variables:
```
MONGODB_URL=mongodb://localhost:27017
JWT_SECRET_KEY=your-secret-key-here
```

## Running the Application

```bash
uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`

## API Documentation

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Project Structure

```
DoctorManagment/
├── main.py              # FastAPI application entry point
├── model/               # Data models
├── routes/              # API routes
├── utils/               # Utility functions
├── mongodb/             # MongoDB configuration
├── requirements.txt     # Python dependencies
└── .env                 # Environment variables (not committed)
```
