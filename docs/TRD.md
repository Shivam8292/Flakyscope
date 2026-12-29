# FlakeScope — Technical Requirements Document

## 1. Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- React Router
- Axios
- Recharts
- CSS

### Backend
- Node.js
- Express.js
- JavaScript (ES Modules)

### Database
- MongoDB
- Mongoose

### AI Integration
- Google Gemini API

### Authentication
- JWT
- bcrypt

### Testing
- Jest
- Supertest
- mongodb-memory-server

### DevOps and Deployment
- Git
- GitHub
- GitHub Actions
- Vercel (Frontend)
- Render (Backend)
- MongoDB Atlas (Database)




## 2. System Architecture

FlakeScope follows a client-server architecture.

### Architecture Flow

React Frontend
      |
      | HTTP / REST API
      v
Node.js + Express Backend
      |
      | Mongoose
      v
MongoDB Database

Backend Services:
- Authentication Service
- JUnit XML Ingestion Service
- Flakiness Detection Engine
- Background Job Worker
- AI Root Cause Analysis Service

External Services:
- GitHub Actions (CI/CD)
- Google Gemini API



## 3. API Design

The backend will expose RESTful APIs.

### Authentication APIs
- POST /api/auth/register
- POST /api/auth/login

### Repository APIs
- GET /api/repos
- POST /api/repos
- GET /api/repos/:id
- DELETE /api/repos/:id

### Test Ingestion APIs
- POST /api/ingest

### Dashboard APIs
- GET /api/dashboard/stats
- GET /api/tests
- GET /api/tests/:id/history

### AI Analysis APIs
- POST /api/analysis/:testId



## 4. Database Design

Database: MongoDB

ODM: Mongoose

### Collections

1. Users
   - name
   - email
   - passwordHash

2. Repositories
   - name
   - owner
   - githubUrl

3. TestRuns
   - repoId
   - runId
   - runAttempt
   - commitSha
   - status
   - createdAt

4. TestResults
   - repoId
   - testName
   - status
   - duration
   - failureMessage
   - commitSha

5. Jobs
   - type
   - status
   - payload
   - lockedUntil
   - attempts

6. Analyses
   - testId
   - result
   - model
   - createdAt



## 5. Security Requirements

- Passwords must be hashed using bcrypt.
- Authentication must use JWT.
- Protected APIs must verify JWT tokens.
- API secrets must be stored in environment variables.
- JUnit ingestion must verify HMAC-SHA256 signatures.
- Use crypto.timingSafeEqual() for signature comparison.
- Validate incoming data using Zod.
- Apply rate limiting to authentication and AI APIs.
- Prevent duplicate test-run ingestion using unique indexes.
- Never expose sensitive error details to clients.
- Use HTTPS in production.



## 6. Error Handling and Logging

- Use centralized Express error-handling middleware.
- Use Pino for structured application logging.
- Log API errors with request context.
- Never expose stack traces in production responses.
- Handle MongoDB connection failures.
- Handle Gemini API timeouts and failures.
- Retry temporary background job failures.
- Use graceful shutdown for server termination.
- Return consistent JSON error responses.

### Standard Error Response

{
  "success": false,
  "message": "Something went wrong",
  "code": "INTERNAL_SERVER_ERROR"
}


## 7. Testing and Deployment

### Testing
- Unit tests for flakiness detection logic.
- API integration tests using Supertest.
- MongoDB testing using mongodb-memory-server.
- Test authentication and authorization.
- Test duplicate report ingestion.
- Test invalid XML and HMAC signatures.
- Test background job retries and recovery.
- Test AI API failure and timeout handling.

### Deployment
- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
- CI/CD: GitHub Actions
- Environment variables managed securely.
- Automated tests must pass before deployment.
- Production application must use HTTPS.