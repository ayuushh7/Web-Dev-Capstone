# CareerDock — Early-Career Opportunity & Mentorship Hub

**Web Development 3 — Capstone Project**  
**Student:** Yash Kaushik  
**Roll Number:** 2501010246  
**Program:** B.Tech (Computer Science and Engineering)  
**Section:** B

CareerDock is a full-stack platform where students discover internships, entry-level roles and mentorship opportunities; recruiters publish openings and manage applicants; and both sides communicate through private, application-based real-time chat.

---

## A. Problem Statement

Students and early-career candidates often search across disconnected job boards, social posts, spreadsheets and informal messages. Application status is difficult to track, role details are inconsistent, and candidates have limited visibility into the people managing the opportunity. Small hiring teams face the opposite problem: publishing openings, sorting applicants, updating candidates and coordinating conversations across multiple tools.

CareerDock addresses this fragmented process with one role-aware workspace. Its target users are:

- **Students / candidates** looking for internships, part-time roles, full-time entry-level jobs and mentorship.
- **Recruiters / hiring teams** that need to publish opportunities and review candidate applications.
- **Platform administrators** responsible for user access and basic platform moderation.

The real-world use case is a student discovering an opportunity, saving it, submitting an application, tracking its status and messaging the recruiter in the same application workspace. The recruiter can publish the opportunity, review applicants and update each application status. The platform administrator can monitor users and moderate opportunity status.

## B. Solution & Technology Stack

### Proposed solution

CareerDock combines a responsive React interface with an Express REST API and MongoDB persistence. Authentication is handled with bcrypt password hashing and signed JWT tokens. Protected API routes enforce role-based permissions. Opportunity search supports query filters, sorting and pagination. MongoDB aggregation pipelines power role-specific dashboard summaries; student recommendations are ranked by profile-skill overlap. Socket.IO provides real-time application chat, while Node.js EventEmitter handles application lifecycle events and notification creation.

### Implemented features

**Student / candidate workspace**
- Register, log in and edit profile, skills, location, resume URL and portfolio URL.
- Browse active opportunities and filter by keyword, type, work mode and location.
- Sort by newest, oldest, compensation or closing date; use server-side pagination.
- Save and unsave opportunities; see skill-overlap recommendations on the student dashboard.
- Apply with a cover letter and resume URL, prevent duplicate applications and track application status.
- Open a private real-time chat with the recruiter for an application.

**Recruiter workspace**
- Register and maintain a recruiter profile and company details.
- Create, edit, close, reopen and delete owned opportunity listings.
- Review applicants for owned listings and inspect candidate profile details.
- Update application status to Submitted, Under review, Shortlisted, Rejected or Hired.
- Communicate with the applicant in the application chat.
- Maintain private notes for interview preparation and hiring follow-ups.

**Administrator workspace**
- View a role-filterable and searchable member directory.
- Activate or deactivate non-admin accounts.
- Moderate opportunity status.
- View platform summary counts and role distribution.

**Platform capabilities**
- JWT authentication, bcrypt hashing, protected routes and role-based access control.
- Mongoose schemas, field validation, references, timestamps and unique indexes.
- Express middleware for security headers, CORS, request parsing, rate limiting, a custom method/path/status/duration request logger, authentication, validation and centralized error handling.
- EventEmitter events for new applications and application status updates; event listeners create persistent notifications.
- Authenticated Socket.IO connections; chat rooms are scoped to an application and only its applicant and recruiter can join.
- Private Notes CRUD for interview preparation and follow-ups, protected by ownership checks.
- Custom HTTP request logger middleware records method, path, response status and execution time.
- Postman collection for API verification and a seed script for local demonstration data.

### Technology stack

| Technology | Use in CareerDock |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | REST API, modular routes and middleware |
| MongoDB | Persistent users, opportunities, applications, messages and notifications |
| Mongoose | Schemas, validation, references, indexes, queries and aggregations |
| React | Component-based frontend and role-specific workspaces |
| Vite | Frontend development server and production build |
| bcrypt | Password hashing and verification |
| jsonwebtoken | Stateless authentication tokens |
| Socket.IO | Bidirectional real-time application chat |
| Node.js EventEmitter | Application lifecycle events and notification workflow |
| dotenv | Environment variable configuration |
| Helmet, CORS, express-rate-limit | Basic HTTP security, cross-origin access and API rate limiting |
| Postman | REST API testing |

## C. How to Run the Application

### Prerequisites

- Node.js 18 or later and npm.
- MongoDB Community Server running locally, or a MongoDB Atlas connection string.
- Git.
- A browser. Postman is recommended for API testing.

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd CareerDock
```

### 2. Install dependencies

Run this command from the project root (the folder containing the root `package.json`):

```bash
npm install
```

### 3. Configure environment variables

Create a root `.env` file by copying `.env.example`.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Update the values in `.env`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/careerdock
JWT_SECRET=replace_this_with_a_long_random_secret_at_least_32_characters
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
VITE_API_URL=http://localhost:5000/api
```

Use a long, private value for `JWT_SECRET`. Do not commit `.env`; only `.env.example` belongs in GitHub.

### 4. Start MongoDB

Start the MongoDB Community Server service, or use your MongoDB Atlas URI as `MONGODB_URI`. For a local Windows installation configured as a service, PowerShell may be run as Administrator and use:

```powershell
net start MongoDB
```

The exact service name can differ by installation. MongoDB Compass can be used to confirm that the database is reachable.

### 5. Add demonstration data

After MongoDB is running and `.env` is configured, run:

```bash
npm run seed
```

The seed command creates demo accounts (only when absent) and sample opportunities. Demo credentials are for local evaluation only:

| Role | Email | Password |
|---|---|---|
| Student | `student@careerdock.local` | `Student@12345` |
| Recruiter | `recruiter@careerdock.local` | `Recruiter@12345` |
| Admin | `admin@careerdock.local` | `Admin@12345` |

Change these credentials before using the application outside a local demonstration environment.

### 6. Run frontend and backend

From the project root:

```bash
npm run dev
```

This starts both services:

| Service | URL |
|---|---|
| React frontend | http://localhost:5173 |
| Express API | http://localhost:5000 |
| Health check | http://localhost:5000/api/health |

To run a service separately, use two terminals from the project root:

```bash
npm run dev:server
```

```bash
npm run dev:client
```

The backend can also be started without Nodemon using `npm start`.

### 7. Build the frontend

```bash
npm run build
```

The production frontend output is written to `dist/`.

### 8. Test the APIs

Import `postman/CareerDock.postman_collection.json` into Postman. The collection uses `{{baseUrl}}` and saves tokens and record IDs from response data for subsequent requests. Run `Health`, then the Student and Recruiter flows. Use the seeded demo credentials above or create accounts through the registration request.

### Project structure

```text
CareerDock/
├── client/
│   └── src/
│       ├── components/       # Layout and reusable UI components
│       ├── context/          # Authentication context
│       ├── pages/            # Landing, dashboards and role workflows
│       ├── api.js            # Frontend API client
│       ├── App.jsx           # Application routes and guards
│       └── styles.css
├── server/
│   ├── scripts/seed.js       # Local demo data
│   └── src/
│       ├── config/           # MongoDB connection
│       ├── middleware/       # Authentication, validation, errors
│       ├── models/           # Mongoose models
│       ├── routes/           # Modular REST routes
│       ├── utils/            # Events, tokens and async helpers
│       └── index.js          # Express and Socket.IO server
├── postman/                  # API test collection
├── docs/                     # Architecture and evaluation notes
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## D. Actors / User Roles

### 1. Student / Candidate

A student can manage their own profile, explore active opportunities, filter and paginate results, save opportunities, submit one application per opportunity, view only their own applications and participate in chat threads connected to their applications. A student cannot create or moderate opportunity listings or view another candidate's application.

### 2. Recruiter / Hiring Team

A recruiter can manage their own company profile and opportunity listings, view applications submitted to their own listings, update those application statuses and chat with the candidates who applied. A recruiter cannot edit another recruiter's listing or access unrelated candidate conversations.

### 3. Platform Administrator

An administrator can view platform dashboard metrics, search and filter users, activate or deactivate non-admin accounts and moderate opportunity status. Admin registration is disabled through the public registration endpoint; the initial local admin is created by the seed script.

### Authorization summary

| Capability | Student | Recruiter | Admin |
|---|:---:|:---:|:---:|
| Register / log in | Yes | Yes | Seeded account |
| Edit own profile | Yes | Yes | Yes |
| Browse active opportunities | Yes | Yes | Yes |
| Save opportunities | Yes | No | No |
| Publish / edit own opportunities | No | Yes | Yes |
| Apply to opportunities | Yes | No | No |
| View own applications | Yes | No | No |
| Review applicants for owned listing | No | Yes | Yes |
| Change application status | No | Owned listings | Yes |
| Application chat | Own applications | Own listing applicants | No direct participation |
| Manage user status | No | No | Yes |
| Moderate opportunity status | No | Own listings | Yes |

## E. Actor-Wise API Documentation

**Base URL:** `http://localhost:5000/api`  
**Authentication:** Protected endpoints require `Authorization: Bearer <JWT>` unless marked Public.  
**Content type:** Send JSON bodies using `Content-Type: application/json`.

All REST responses use a JSON envelope. Successful examples use `{ "success": true, ... }`. Errors use `{ "success": false, "message": "..." }` with suitable HTTP status codes (400, 401, 403, 404, 409 or 500).

### Shared authentication endpoints

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/register` | Create a student or recruiter account | Public |
| POST | `/auth/login` | Verify credentials and issue JWT | Public |
| GET | `/auth/me` | Return the authenticated account | Any authenticated user |
| PATCH | `/auth/profile` | Update own name and profile fields | Any authenticated user |

**Register request** — `POST /auth/register`

```json
{
  "name": "Aarav Sharma",
  "email": "aarav@example.com",
  "password": "StrongPass123",
  "role": "student"
}
```

`role` must be `student` or `recruiter`. The API hashes the password with bcrypt and does not return the password.

**Example response — 201 Created**

```json
{
  "success": true,
  "message": "Account created successfully.",
  "data": {
    "user": { "_id": "<userId>", "name": "Aarav Sharma", "email": "aarav@example.com", "role": "student" },
    "token": "<jwt>"
  }
}
```

**Login request** — `POST /auth/login`

```json
{ "email": "aarav@example.com", "password": "StrongPass123" }
```

**Example response — 200 OK**

```json
{
  "success": true,
  "message": "Welcome back.",
  "data": { "user": { "_id": "<userId>", "name": "Aarav Sharma", "role": "student" }, "token": "<jwt>" }
}
```

### Shared authenticated Notes API

All signed-in roles can manage their own private notes. Every query includes the authenticated owner ID, so one account cannot read, edit or delete another account's notes.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/notes` | Create a private note | Any authenticated user |
| GET | `/notes` | List own notes; optional `q` search and `sort` (`newest`, `oldest`, `title`) | Any authenticated user |
| GET | `/notes/:id` | Read one own note | Owner |
| PATCH | `/notes/:id` | Update title, content or pinned state | Owner |
| DELETE | `/notes/:id` | Delete own note | Owner |

**Example: create a private note** — `POST /api/notes`

```json
{
  "title": "Frontend interview preparation",
  "content": "Revise React rendering, accessibility, browser events and JavaScript fundamentals.",
  "pinned": true
}
```

Expected response: `201 Created` with `success: true` and the created note in `data.note`. A `GET /api/notes?q=frontend&sort=newest` request returns the matching notes owned by the signed-in user.

### Actor: Student / Candidate

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/opportunities` | Browse active opportunities; query params: `q`, `type`, `location`, `skill`, `workMode`, `sort`, `page`, `limit` | Public |
| GET | `/opportunities/:id` | View opportunity details | Public |
| POST | `/opportunities/:id/save` | Save or unsave an opportunity | Student |
| GET | `/opportunities/saved/list` | View saved opportunities | Student |
| POST | `/applications` | Submit an application | Student |
| GET | `/applications/mine` | View own applications and status | Student |
| GET | `/applications/:id` | View an application to which the user belongs | Applicant / recruiter participant / admin |
| PATCH | `/auth/profile` | Update own profile | Student |
| GET | `/dashboard/summary` | Student dashboard counts and recent activity | Student |
| See shared Notes API | `/notes` and `/notes/:id` | Manage personal career-preparation notes | Student (owner) |
| GET | `/notifications` | View personal notifications | Student |
| PATCH | `/notifications/:id/read` | Mark one notification as read | Owner |
| PATCH | `/notifications/read-all` | Mark all notifications as read | Student |
| GET | `/chat/:applicationId/messages` | Load messages for own application chat | Applicant / recruiter participant |

**Example: filter and paginate opportunities**

```http
GET /api/opportunities?q=frontend&type=Internship&workMode=Remote&page=1&limit=9&sort=newest
```

Example response data contains `items` and `pagination` (`page`, `limit`, `total`, `pages`).

**Example: save an opportunity**

```http
POST /api/opportunities/65f000000000000000000001/save
Authorization: Bearer <studentToken>
```

```json
{ "success": true, "message": "Opportunity saved.", "data": { "saved": true } }
```

**Example: submit an application** — `POST /api/applications`

```json
{
  "opportunityId": "65f000000000000000000001",
  "coverLetter": "I have built projects with React and JavaScript and would like to contribute to your team.",
  "resumeUrl": "https://example.com/aarav-resume.pdf"
}
```

**Example response — 201 Created**

```json
{
  "success": true,
  "message": "Application submitted.",
  "data": { "application": { "_id": "<applicationId>", "status": "Submitted", "opportunity": "<opportunityId>" } }
}
```

### Actor: Recruiter / Hiring Team

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/opportunities/mine` | List own opportunity listings | Recruiter / admin |
| POST | `/opportunities` | Publish a new opportunity | Recruiter / admin |
| PATCH | `/opportunities/:id` | Edit or change status of own listing | Owner / admin |
| DELETE | `/opportunities/:id` | Delete own listing | Owner / admin |
| GET | `/applications/opportunity/:opportunityId` | View applicants for a listing | Listing owner / admin |
| PATCH | `/applications/:id/status` | Update applicant status | Application recruiter / admin |
| GET | `/applications/:id` | View application details | Applicant / recruiter participant / admin |
| GET | `/dashboard/summary` | View listing and applicant summary | Recruiter |
| See shared Notes API | `/notes` and `/notes/:id` | Manage private hiring and interview notes | Recruiter (owner) |
| GET | `/notifications` | View personal notifications | Recruiter |
| GET | `/chat/:applicationId/messages` | Load messages for a candidate conversation | Recruiter participant |

**Example: create opportunity** — `POST /api/opportunities`

```json
{
  "title": "Frontend Engineering Intern",
  "company": "Northstar Labs",
  "description": "Build accessible product interfaces with the frontend team.",
  "type": "Internship",
  "workMode": "Hybrid",
  "location": "Gurugram, India",
  "skills": ["React", "JavaScript", "CSS"],
  "stipend": 18000,
  "stipendPeriod": "month",
  "openings": 2,
  "deadline": "2027-02-28T00:00:00.000Z"
}
```

**Example: update application status** — `PATCH /api/applications/:id/status`

```json
{ "status": "Shortlisted", "statusNote": "Please share your availability for an interview." }
```

**Example response**

```json
{
  "success": true,
  "message": "Application status updated.",
  "data": { "application": { "_id": "<applicationId>", "status": "Shortlisted" } }
}
```

### Actor: Platform Administrator

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/dashboard/summary` | Platform counts and role distribution | Admin |
| See shared Notes API | `/notes` and `/notes/:id` | Manage personal admin notes | Admin (owner) |
| GET | `/admin/users` | Search/filter users (`q`, `role`) | Admin |
| PATCH | `/admin/users/:id/status` | Activate/deactivate a non-admin account | Admin |
| PATCH | `/admin/opportunities/:id/status` | Set opportunity status to Active, Closed or Draft | Admin |
| GET | `/opportunities` | Browse public active opportunities | Public |
| GET | `/opportunities/mine` | List all listings in admin context | Admin |

**Example: deactivate a user** — `PATCH /api/admin/users/:id/status`

```json
{ "isActive": false }
```

**Example response**

```json
{
  "success": true,
  "message": "Account deactivated.",
  "data": { "user": { "_id": "<userId>", "isActive": false } }
}
```

### Additional endpoint request / response reference

The following contracts complete the actor-wise endpoint reference. Endpoints without a request body use URL path parameters and/or query parameters as shown.

**Student — update own profile**

`PATCH /api/auth/profile` — Bearer token required. Fields are optional; accepted profile fields include `headline`, `bio`, `location`, `skills` (string array), `resumeUrl` and `portfolioUrl`. The `name` field can also be updated.

```json
{
  "headline": "B.Tech CSE Student | Frontend Developer",
  "location": "Delhi, India",
  "skills": ["JavaScript", "React", "Node.js"],
  "resumeUrl": "https://example.com/resume.pdf"
}
```

Expected response: `200 OK`, `success: true`, and the updated user object inside `data.user`.

**Student — view own applications**

`GET /api/applications/mine` — Bearer token required; no query parameters or body. Expected response: `200 OK` and `data.items`, where each item contains the opportunity summary, application status and submission timestamps. Only the authenticated student's records are returned.

**Recruiter — edit an owned opportunity**

`PATCH /api/opportunities/:id` — Bearer token required; recruiter must own the opportunity. The body may contain any subset of `title`, `company`, `description`, `type`, `workMode`, `location`, `skills`, `stipend`, `stipendPeriod`, `openings`, `deadline` and `status`.

```json
{ "description": "Updated role responsibilities and learning outcomes.", "openings": 3 }
```

Expected response: `200 OK`, `success: true`, and the updated record inside `data.opportunity`.

**Recruiter — delete an owned opportunity**

`DELETE /api/opportunities/:id` — Bearer token required; recruiter must own the opportunity. No body. Expected response: `200 OK` with `{ "success": true, "message": "Opportunity deleted." }`. Applications and chat messages attached to the deleted listing are removed, and the opportunity is also removed from users' saved lists.

**Recruiter — view applicants**

`GET /api/applications/opportunity/:opportunityId` — Bearer token required; recruiter must own the opportunity. No body. Expected response: `200 OK` with the opportunity and applicant records in `data`.

**Recruiter — update an applicant status**

`PATCH /api/applications/:id/status` — Bearer token required; the recruiter must be assigned to the application. Body fields: `status` (Submitted, Under review, Shortlisted, Rejected or Hired) and optional `statusNote`.

```json
{ "status": "Shortlisted", "statusNote": "Please share your availability for an interview." }
```

Expected response: `200 OK`, `success: true`, and the updated application. An EventEmitter event records a notification for the candidate.

**Admin — search the user directory**

`GET /api/admin/users?q=aarav&role=student` — Admin Bearer token required. Both query parameters are optional; `role` may be `student`, `recruiter` or `admin`. Expected response: `200 OK` with a `data.users` array.

**Admin — moderate opportunity status**

`PATCH /api/admin/opportunities/:id/status` — Admin Bearer token required. Body:

```json
{ "status": "Closed" }
```

`status` must be `Active`, `Closed` or `Draft`. Expected response: `200 OK`, `success: true`, and the updated opportunity in `data.opportunity`.

**Notifications — all signed-in actors**

- `GET /api/notifications` — Bearer token required; no body. Returns the signed-in user's latest notifications and an unread count.
- `PATCH /api/notifications/:id/read` — Bearer token required; marks one notification owned by the signed-in user as read. No body.
- `PATCH /api/notifications/read-all` — Bearer token required; no body. Marks all of the signed-in user's unread notifications as read.

Expected response for read operations: `200 OK` with `success: true` and a confirmation message or updated notification.

**Application details and chat history**

- `GET /api/applications/:id` — Bearer token required; only the applicant, assigned recruiter or admin can view the application. No body. Returns `data.application` with related opportunity and participant summaries.
- `GET /api/chat/:applicationId/messages` — Bearer token required; only the applicant or assigned recruiter can read the conversation. No body. Returns messages oldest-first in `data.items`.

### Real-time chat events (Socket.IO)

Socket.IO connects to the server origin `http://localhost:5000` using the JWT in the handshake:

```js
const socket = io('http://localhost:5000', {
  auth: { token: '<jwt>' }
});
```

| Event | Direction | Payload / purpose |
|---|---|---|
| `chat:join` | Client → Server | `{ applicationId }`; validates that the user is the applicant or recruiter and joins that application's room |
| `chat:message` | Client → Server | `{ applicationId, body }`; validates membership and persists the message |
| `chat:message:new` | Server → Room | Saved message, including sender and timestamp |
| `connect` / `disconnect` | Socket lifecycle | Connection state |

A chat room is named `application:<applicationId>`. A client must join after authentication before sending a message. The server derives the sender from the verified JWT; it does not accept a sender ID from the browser.

### Data models

- **User:** name, unique email, bcrypt password hash, role, profile, saved opportunities and account status.
- **Opportunity:** title, company, description, type, work mode, location, skills, compensation, openings, deadline, status, creator and application count.
- **Application:** opportunity, applicant, recruiter, cover letter, resume URL, status and status note. A compound unique index prevents a candidate applying twice to the same opportunity.
- **ChatMessage:** application, authenticated sender and message body.
- **Notification:** recipient, title, message, kind, link and read timestamp.

### Validation and access rules

- Public registration cannot create an admin account.
- Passwords are hashed with bcrypt and are excluded from normal user responses.
- JWT-protected middleware reloads the account and checks whether it remains active.
- Recruiters can change only listings they own; they can review and update applicants only for those listings.
- Students can view only their own applications and participate only in conversations connected to those applications.
- An opportunity must be active and within its deadline to accept a new application.
- Duplicate applications are prevented by a MongoDB unique compound index.
- Centralized error middleware formats validation, duplicate-key, invalid-ID and application errors.

## Evaluation walkthrough

1. Run the seed script and log in as the **student**. Browse opportunities, save one, open its detail page and submit an application.
2. Sign out and log in as the **recruiter**. Open Manage listings, review the applicant and update the application to Shortlisted.
3. Open the application chat from the candidate or recruiter workspace and send a message from each account in two browser sessions.
4. Sign in as **admin** and open User directory to search users and change a non-admin account's active status.
5. Create, edit, pin and delete a private note from My notes.
6. Use Postman to test the API request/response flows and the authorization cases.

## Course concept coverage

| Web Development 3 concept | CareerDock implementation |
|---|---|
| Node.js and Express server | `server/src/index.js` and modular REST routes |
| Modular routing and middleware | Auth, validation, request logger, rate limiting and centralized error handler |
| CRUD operations | Opportunity listings and private Notes APIs |
| Custom logger middleware | `requestLogger.js` logs request method, route, status and duration |
| MongoDB and Mongoose | User, Opportunity, Application, Note, ChatMessage and Notification models |
| Schema and field validation | Required fields, enums, string limits, numeric/date constraints and unique indexes |
| Filtering, sorting and pagination | `GET /api/opportunities` query parameters; notes search and sort |
| Aggregation pipelines | Role-specific dashboard counters and status/role groupings |
| Password security | bcrypt hash and compare methods on the User model |
| JWT authentication | Signed access tokens and protected REST / Socket.IO connections |
| Authorization / RBAC | Student, recruiter and admin route guards plus record ownership checks |
| dotenv | MongoDB URI, JWT secret, ports and allowed frontend origin |
| Socket.IO / WebSockets | Authenticated, application-scoped private chat |
| Node.js EventEmitter | Application created/status events trigger notification records |
| API testing | Importable Postman collection with response assertions and captured IDs |
| Frontend development | React components, React Router, role-specific workspaces and Vite build |

## Scope and notes

- Resume and portfolio fields store URLs; the application does not upload files.
- Real-time chat is available only to the two parties connected through an application.
- The seed credentials are demonstration credentials and must not be used for production.
- For a public deployment, configure a production MongoDB URI, a strong JWT secret, the deployed frontend origin and HTTPS. Do not publish environment secrets.
