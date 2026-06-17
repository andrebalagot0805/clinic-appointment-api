# Clinic Appointment API

This project is a simple Clinic Appointment API built using FastAPI and Docker.

## Laboratory Context

This project was developed in an offline Windows 11 laboratory environment.
Python was not installed directly on the computer. The application was executed using Docker and a prebuilt Docker image named `clinic-fastapi-base:1.0`.

## Features

- Create clinic appointments
- View all appointments
- View one appointment
- Update appointment details
- Cancel appointments
- Health check endpoint
- Filter appointments by status
- Filter appointments by doctor name
- Basic appointment time validation using HH:MM format

## Technologies Used

- Python
- FastAPI
- Docker
- Git

## How to Run

```bash
docker compose up --build
```

Open this in a browser:

```text
http://localhost:8000/docs
```

## Main Endpoints

- `GET /`
- `GET /health`
- `GET /appointments`
- `GET /appointments/{appointment_id}`
- `POST /appointments`
- `PUT /appointments/{appointment_id}`
- `DELETE /appointments/{appointment_id}`
- `GET /appointments/status/{status}`
- `GET /appointments/doctor/{doctor_name}`
