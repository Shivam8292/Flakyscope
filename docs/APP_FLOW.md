# FlakeScope — Application Flow

## 1. Overview

FlakeScope is an AI-powered platform that detects flaky tests, tracks test execution history, and provides AI-assisted root cause analysis.

This document defines the application's screens, navigation structure, and user journeys.

## 2. User Roles

### Developer
- Register and log in.
- Add and manage repositories.
- View test execution statistics.
- Identify flaky tests.
- View test execution history.
- Request AI root cause analysis.

### Admin
- Manage application-level configurations.
- Monitor system health and background processing.

*Note: V1 primarily focuses on the Developer workflow. Admin functionality will remain limited to internal system operations.*

## 3. Application Pages

### 3.1 Landing Page (`/`)
Purpose: Introduce FlakeScope and its features.

Elements:
- Product name and tagline.
- Short product description.
- Key feature highlights.
- Login button.
- Register button.

### 3.2 Registration Page (`/register`)
Purpose: Create a new user account.

Fields:
- Name
- Email
- Password
- Confirm Password

Flow:
- User enters registration details.
- Frontend validates the form.
- Backend creates the account.
- Password is securely hashed.
- User is redirected to Login.

### 3.3 Login Page (`/login`)
Purpose: Authenticate existing users.

Fields:
- Email
- Password

Flow:
- User submits credentials.
- Backend verifies credentials.
- JWT authentication token is issued.
- User is redirected to Dashboard.

Error states:
- Invalid email or password.
- Missing fields.
- Account or server error.

### 3.4 Dashboard (`/dashboard`)
Purpose: Provide an overview of test health.

Elements:
- Total repositories.
- Total test runs.
- Passed tests.
- Failed tests.
- Flaky tests.
- Recent test execution activity.
- Test status charts.

Navigation:
- Repositories
- Flaky Tests
- Settings
- Logout

### 3.5 Repositories Page (`/repositories`)
Purpose: Manage connected repositories.

Elements:
- Repository list.
- Add repository button.
- Repository name.
- GitHub repository URL.
- Repository details.

Flow:
- User adds a repository.
- Backend validates and stores repository information.
- Repository appears in the list.
- User can open repository details.

### 3.6 Repository Details (`/repositories/:id`)
Purpose: Display repository-specific test information.

Elements:
- Repository information.
- Recent test runs.
- Pass/fail statistics.
- Flaky test count.
- Test execution history.

### 3.7 Flaky Tests Page (`/flaky-tests`)
Purpose: Identify and investigate unreliable tests.

Elements:
- Test name.
- Repository name.
- Flakiness classification.
- Failure rate.
- Flip rate.
- Last execution status.

Flow:
- User opens a flaky test.
- Application displays its execution history.
- User can request AI analysis.

### 3.8 Test History Page (`/tests/:id/history`)
Purpose: Show historical test execution results.

Elements:
- Test name.
- Execution timestamps.
- Pass/fail status.
- Commit SHA.
- Failure messages.
- Execution duration.

### 3.9 AI Analysis Page (`/analysis/:testId`)
Purpose: Explain possible causes of test failures.

Elements:
- Test information.
- Failure logs.
- AI-generated root cause analysis.
- Possible reasons for failure.
- Suggested debugging steps.

Flow:
- User requests AI analysis.
- Backend retrieves relevant test history and failure logs.
- Gemini API processes the available information.
- Structured analysis is returned.
- Frontend displays the result.

Note: AI analysis provides suggestions. It does not automatically modify source code.

### 3.10 Settings Page (`/settings`)
Purpose: Manage account settings.

Elements:
- User profile information.
- Email information.
- Logout option.

## 4. Main User Journey

Landing Page
    |
    v
Register / Login
    |
    v
Dashboard
    |
    v
Repositories
    |
    v
Add Repository
    |
    v
Configure GitHub Actions
    |
    v
CI Pipeline Executes Tests
    |
    v
JUnit XML Report Generated
    |
    v
Backend Ingestion API
    |
    v
Background Worker
    |
    v
Flakiness Detection Engine
    |
    v
MongoDB Stores Results
    |
    v
Dashboard Updated
    |
    v
Flaky Tests
    |
    v
Test History
    |
    v
AI Root Cause Analysis

## 5. Navigation Structure

- `/` — Landing Page
- `/register` — Registration
- `/login` — Login
- `/dashboard` — Dashboard
- `/repositories` — Repository List
- `/repositories/:id` — Repository Details
- `/flaky-tests` — Flaky Tests
- `/tests/:id/history` — Test History
- `/analysis/:testId` — AI Analysis
- `/settings` — Settings

## 6. Authentication Flow

- Public routes: Landing, Register and Login.
- Protected routes: Dashboard, Repositories, Flaky Tests, Test History, AI Analysis and Settings.
- JWT authentication is required for protected API requests.
- Unauthorized users are redirected to Login.
- Expired sessions are handled gracefully.
- Logout clears the authentication session.

## 7. Error and Empty States

The application must handle:

- Loading states while fetching data.
- Empty repository list.
- No test execution history.
- No flaky tests detected.
- API request failures.
- Network connectivity problems.
- Invalid form submissions.
- Expired authentication sessions.
- Gemini API failures or timeouts.

Each state should provide clear feedback to the user.

## 8. V1 Scope Limitations

The following features are not included in V1:

- Automatic source code modification.
- Automatic bug fixing.
- Automatic GitHub pull request creation.
- Running untrusted repository code.
- Advanced team collaboration.
- Role-based multi-user administration.

## 9. Success Criteria

- Users can register and log in.
- Users can add and manage repositories.
- GitHub Actions can submit JUnit XML reports.
- Dashboard displays accurate test statistics.
- Users can identify flaky tests.
- Test execution history is accessible.
- AI root cause analysis works.
- Navigation and authentication work correctly.
- Application handles errors and empty states gracefully.
