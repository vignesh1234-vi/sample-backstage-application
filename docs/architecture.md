# Application Architecture

## Frontend Service

- Container name: sample-frontend
- Application port: 3000
- Host port: 8080
- Technology: Node.js and Express.js

## Backend Service

- Container name: sample-backend
- Application port: 4000
- Technology: Node.js and Express.js

## Communication Flow

Browser → Frontend → Backend

The frontend communicates with the backend through
the backstage-app-network Docker network.

Backend URL: http://backend:4000

The backend service is accessible internally through
the Docker network.
