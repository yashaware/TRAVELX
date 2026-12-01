# TRAVELX — Travel Booking Platform

TRAVELX is a full-stack travel platform organized around travel discovery and booking workflows, with dedicated modules for authentication, flights, trains, buses, cabs, hotels, food, events, wallet and AI.

## Architecture

- **Backend:** Python / FastAPI
- **Database:** PostgreSQL / SQLAlchemy
- **Frontend:** dedicated frontend module
- **AI:** dedicated AI module
- **Domain modules:** flights, trains, buses, cabs, hotels, food, bookings, wallet and notifications

## Engineering focus

TRAVELX demonstrates API design, modular backend architecture, database integration, authentication, booking workflows and product-oriented software engineering.

## Run locally

1. Create and activate a Python virtual environment.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Configure environment variables required by the application.
4. Start the FastAPI application using the project's configured entry point.

## Security

Do not commit API keys, database passwords, JWT secrets or production credentials. Use environment variables for secrets.

Built by [Yash Aware](https://github.com/yashaware).