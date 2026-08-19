# MY First Docker App

## Description
This is my first Docker application built using Flask and PostgresSQL. The applocation is containerized using Docker Compose.

## Technologies Used
- Python
- Flask
- PostgreSQL
- Docker 
- Docker Compose

## How to Run
Start the application
docker compose up -d  --build
Then open:
http://localhost:5000
To stop the application:
docker compose down

## Project Structure
- app.py __ Flask application
- Dockerfile __ builds the Docker image
- docker-compose.yml __ runs the Flask and PostreSQL services
- requirements.txt __ Python dependencies 
- .dockerignore __ excludes unnecessary files from the Docker build
- .gitignore __ excludes unnecessary and sensitive files

## What's Next
- Connect the Flask applicaton to PostreSQL for real database operations.
- Add a health check endpoint.
- Move database secrets into environmnet variables.
- Deploy the application to AWS 
