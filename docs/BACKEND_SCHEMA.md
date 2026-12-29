# FlakeScope — Backend Database Schema

## 1. Database Overview

- Database: MongoDB
- ODM: Mongoose
- Database Type: NoSQL
- Data Format: BSON Documents

The database stores user accounts, repositories, test runs, test results, background jobs, and AI analysis records.

## 2. Collections

### 2.1 Users

Purpose: Store registered user information.

Fields:
- _id: ObjectId
- name: String (required)
- email: String (required, unique)
- passwordHash: String (required)
- createdAt: Date
- updatedAt: Date

Security:
- Passwords must be hashed using bcrypt.
- Plain-text passwords must never be stored.

### 2.2 Repositories

Purpose: Store repositories managed by users.

Fields:
- _id: ObjectId
- userId: ObjectId (reference to Users)
- name: String
- fullName: String
- githubUrl: String
- createdAt: Date
- updatedAt: Date

Relationship:
- One user can have multiple repositories.

### 2.3 TestRuns

Purpose: Store individual CI test execution runs.

Fields:
- _id: ObjectId
- repoId: ObjectId (reference to Repositories)
- runId: String
- runAttempt: Number
- commitSha: String
- branch: String
- status: String
- totalTests: Number
- passedTests: Number
- failedTests: Number
- skippedTests: Number
- createdAt: Date

Important:
- A unique compound index must prevent duplicate processing of the same repository, run ID, and run attempt.

### 2.4 TestResults

Purpose: Store individual test execution results.

Fields:
- _id: ObjectId
- repoId: ObjectId
- testRunId: ObjectId (reference to TestRuns)
- testName: String
- suiteName: String
- status: String
- duration: Number
- failureMessage: String
- commitSha: String
- createdAt: Date

Possible statuses:
- passed
- failed
- skipped

### 2.5 Jobs

Purpose: Manage asynchronous background processing.

Fields:
- _id: ObjectId
- type: String
- status: String
- payload: Object
- attempts: Number
- lockedUntil: Date
- createdAt: Date
- updatedAt: Date

Possible statuses:
- pending
- processing
- completed
- failed

### 2.6 Analyses

Purpose: Store AI-generated root cause analysis.

Fields:
- _id: ObjectId
- testId: ObjectId
- repoId: ObjectId
- model: String
- result: Object
- createdAt: Date

## 3. Relationships

Users
  |
  | One-to-Many
  v
Repositories
  |
  | One-to-Many
  v
TestRuns
  |
  | One-to-Many
  v
TestResults

Repositories
  |
  | One-to-Many
  v
Jobs

TestResults
  |
  | One-to-Many
  v
Analyses

## 4. Database Indexes

### Users
- Unique index on email.

### Repositories
- Index on userId.

### TestRuns
- Unique compound index on repoId, runId, runAttempt.
- Index on repoId and createdAt.

### TestResults
- Index on repoId, testName, and createdAt.
- Index on testRunId.
- Index on commitSha.

### Jobs
- Index on status and createdAt.
- Index on lockedUntil.

### Analyses
- Index on testId and createdAt.

## 5. Data Validation

- Required fields must be validated.
- Email addresses must be unique.
- Test statuses must use allowed values.
- Invalid ObjectIds must be rejected.
- Duplicate test runs must not be processed twice.
- API input validation must use Zod.

## 6. Data Integrity

- Every repository must belong to a user.
- Every test run must belong to a repository.
- Every test result must belong to a test run.
- Every AI analysis must reference an existing test.
- Background jobs must support retry and crash recovery.

## 7. V1 Scope

The database will support:
- User authentication.
- Repository management.
- Test report ingestion.
- Test execution history.
- Flakiness detection.
- Background job processing.
- AI root cause analysis.

## 8. Future Enhancements

- GitHub OAuth integration.
- Team-based access control.
- Organization-level repositories.
- Code-context-aware AI analysis.
- Automated fix validation.