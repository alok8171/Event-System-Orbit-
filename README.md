# 🚀 Orbit | Event Intelligence

**AI-Powered Smart Festival & Event Management Platform**

Orbit is a full-stack platform for planning and managing festivals and events from one place. It supports event creation, venue and resource management, participant registration, scheduling, and AI-assisted event workflows.

## ✨ Features

### Event management
- Create, update, delete, and manage events.
- Upload and display event posters.
- Organize events using categories, venues, brands, and resources.
- Mark featured events and track event status and registration counts.

### Users and registrations
- User registration and authentication.
- Personalized user dashboard.
- Browse upcoming events and register.
- Track registration approval status and cancel registrations.
- Manage personal event schedules.

### AI-powered capabilities
- **Festival Assistant:** Ask event-related questions.
- **Schedule Replanner:** Explore alternative schedules when plans change.
- **Conflict Resolution:** Identify scheduling conflicts and possible solutions.
- **Recommendations:** Discover events based on interests.
- **Feedback Insights:** Analyze participant feedback.
- **Multilingual Translation:** Translate event-related content.

### Admin dashboard and notifications
- Manage events, users, staff, venues, and resources.
- Monitor registrations, participant approvals, statistics, and reports.
- Review scheduling conflicts.
- Receive registration and event-related notifications.

## 🧰 Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| AI integration | Google Gemini API (@google/genai) |
| Image storage | Cloudinary, Multer |
| API communication | Axios, REST APIs |
| Tools | Git, GitHub, VS Code |

## 📁 Project structure

```text
Event-System-Orbit/
├── client/                 # React + Vite frontend
├── server/
│   └── src/
│       ├── config/         # Database configuration
│       ├── controllers/    # Request handlers
│       ├── middleware/     # Authentication and upload middleware
│       ├── models/         # Mongoose models
│       ├── routes/         # API routes
│       ├── seeds/          # Seed scripts
│       ├── utils/          # Shared utilities
│       └── index.js        # Express application entry point
├── package.json
└── README.md
```

## ⚙️ Run locally

### Prerequisites
- Node.js and npm
- A MongoDB Atlas connection string (or a local MongoDB instance)
- Google Gemini API key for AI features
- Cloudinary account credentials for image uploads

### 1. Clone the repository

```bash
git clone https://github.com/alok8171/Event-System-Orbit-.git
cd Event-System-Orbit-
```

### 2. Install dependencies

From the project root:

```bash
npm install
npm run install:all
```

### 3. Configure the backend

Create a file named `.env` inside the `server/` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_google_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
NODE_ENV=development
```

Use your own credentials. Never commit the real `.env` file or share API keys, database credentials, or JWT secrets publicly.

### 4. Start the application

From the project root, run both frontend and backend:

```bash
npm run dev
```

Alternatively, run them in separate terminals:

```bash
npm run dev:server
npm run dev:client
```

### 5. Open the application

- Frontend: http://localhost:5173
- Backend health check: http://localhost:5000/api/health

The health endpoint should return a JSON response indicating that the API is running.

## 🔐 Environment and security

- Keep `server/.env` private; it is excluded through `.gitignore`.
- Use placeholder values in any example environment file.
- Use a strong, unique `JWT_SECRET` outside local development.
- Do not expose Gemini, Cloudinary, or MongoDB credentials in frontend code or commits.

## 🚀 Possible future enhancements

- QR-code-based event attendance.
- Real-time event updates and reminders.
- More advanced event recommendations.
- Enhanced analytics and reporting.
- Further improvements to the mobile experience.

## 👨‍💻 Repository

Maintained by [@alok8171](https://github.com/alok8171).

**Orbit | Event Intelligence** — making festival and event management smarter. 🚀
