# Patient Management System — Backend

A Node.js/Express REST API for managing patients, appointments, and medical histories with JWT authentication and role-based access control.

## Highlights

- JWT authentication
- Role-based access control for Admin, Doctor, and Patient users
- Password hashing with bcryptjs
- RESTful APIs for patients, appointments, and medical histories
- MongoDB/Mongoose data layer
- API testing with Postman
- Designed for secure handling of sensitive patient data

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Password Security | bcryptjs |
| API Testing | Postman |

## Architecture

```text
Client
  │
  ▼
Express REST API
  │
  ├── Authentication / JWT
  ├── Role-Based Access Control
  ├── Patient Routes
  ├── Appointment Routes
  └── Medical History Routes
  │
  ▼
MongoDB / Mongoose
```

## Role-Based Access

| Role | Access |
|---|---|
| Admin | Manage users, patients, appointments, and medical histories |
| Doctor | Manage assigned/accessible patients and appointments/history |
| Patient | Access their own profile, appointments, and medical history |

## API Overview

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Login and receive a JWT |

### Patients

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/patients` | List patients |
| POST | `/api/patients` | Create a patient |
| PUT | `/api/patients/:id` | Update a patient |
| DELETE | `/api/patients/:id` | Delete a patient |

### Appointments

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/appointments` | Schedule an appointment |
| PUT | `/api/appointments/:id` | Update an appointment |
| DELETE | `/api/appointments/:id` | Cancel an appointment |

### Medical History

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/medical-history` | Add a medical history record |
| PUT | `/api/medical-history/:id` | Update a record |
| GET | `/api/medical-history/:patientId` | View patient history |

Protected routes use:

```http
Authorization: Bearer <JWT_TOKEN>
```

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+
- MongoDB local instance or MongoDB Atlas

### Installation

```bash
git clone https://github.com/alira-xk/Patient-Management--Backend.git
cd Patient-Management--Backend
npm install
```

### Environment Variables

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d
```

Never commit real credentials or secrets to the repository.

### Run

```bash
npm start
```

If the project has the development script configured:

```bash
npm run dev
```

The API runs on `http://localhost:5000` by default.

## Example Request

### Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "jane@example.com",
  "password": "StrongP@ssw0rd!"
}
```

## Testing

Use Postman or another API client to test the endpoints. Authenticate first, then include the JWT in the `Authorization` header for protected routes.

## Engineering Focus

This project demonstrates practical backend concepts including authentication, authorization, REST API design, database modeling, password security, and separation of route-level access control.

## Future Improvements

- Add automated unit/integration tests
- Add API documentation with OpenAPI/Swagger
- Add Docker support
- Add request validation and centralized error handling where needed
- Add CI checks for linting and tests
