# Trackfolio — Career Management Platform

**Your career journey, all in one place.**

Trackfolio is a full-stack career management platform designed to help students and job seekers organize their job applications, track interview progress, manage resumes, and stay on top of important career-related deadlines.

## Features

- **Authentication:** Secure user registration and login with password hashing and JWT authentication.
- **Dashboard:** Overview of applications, interviews, reminders, and career activity.
- **Job Application Tracking:** Add, edit, delete, search, and filter job applications.
- **Interview Management:** Track interview rounds, schedules, formats, status, and meeting links.
- **Calendar & Reminders:** Manage important dates, interview schedules, and application deadlines.
- **Resume Management:** Upload, organize, download, and manage multiple resume versions.
- **Analytics:** Visualize application statistics, interview progress, application status, and career activity.
- **Data Persistence:** Store application data in PostgreSQL using Prisma ORM.
- **Protected APIs:** JWT-based authentication and user-specific data access.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend |
| CSS | Styling and responsive UI |
| Node.js | Backend runtime |
| Express.js | REST API |
| PostgreSQL | Database |
| Prisma ORM | Database access and migrations |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Multer | Resume file uploads |
| Git & GitHub | Version control |

## Project Structure

```text
Trackfolio/
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── App.jsx
│       ├── App.css
│       ├── index.css
│       └── main.jsx
│
├── server/
│   ├── prisma/
│   │   ├── migrations/
│   │   └── schema.prisma
│   ├── server.js
│   ├── prisma7.config.ts
│   ├── package.json
│   └── .gitignore
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/shantipriya-2005/CareerOS.git Trackfolio
cd Trackfolio
```

### 2. Set up the backend

```bash
cd server
npm install
```

Create a `.env` file inside the `server` folder:

```env
DATABASE_URL="postgresql://USERNAME:PASSWORD@localhost:5432/careeros"
JWT_SECRET="your_secure_random_secret"
```

Replace the database credentials with your local PostgreSQL configuration.

### 3. Set up the database

Run the Prisma migrations:

```bash
npx prisma migrate deploy
```

Generate the Prisma Client if required:

```bash
npx prisma generate
```

### 4. Start the backend

```bash
node server.js
```

The backend runs at:

`http://localhost:5000`

### 5. Set up the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Open the local URL displayed by Vite, usually:

`http://localhost:5173`

## Security

- Passwords are hashed using bcryptjs.
- JWT authentication protects application APIs.
- User-specific records are isolated by authenticated user ID.
- Environment variables are excluded from version control.
- Resume downloads require authentication and ownership verification.

## Future Improvements

- Email and browser notifications.
- Advanced analytics and reporting.
- Cloud deployment.
- Automated testing.
- Enhanced resume parsing and job matching.

## Author

**Shantipriya Shastry**

B.Tech — Computer Science and Engineering (AI & ML)  
KIIT, Bhubaneswar

GitHub: [shantipriya-2005](https://github.com/shantipriya-2005)

---

*Trackfolio is an independent full-stack development project. Your career journey, all in one place.*