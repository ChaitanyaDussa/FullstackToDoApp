# ✅ MERN Task Manager

### A Full-Stack Task Management Application

A simple, full-stack **MERN Task Manager** built to demonstrate frontend and backend development, REST API integration, database connectivity, and independent deployment.

The application uses React with Vite for the frontend and Node.js, Express, and MongoDB for the backend, providing a practical example of how a full-stack web application is structured and deployed.

## 🚀 Features

- ⚛️ **React + Vite Frontend** — A modern frontend development setup.
- 🟢 **Express Backend** — Handles server-side logic and API requests.
- 🍃 **MongoDB Integration** — Uses Mongoose to interact with the database.
- 🔗 **Frontend–Backend Integration** — Connects the React application to the backend through an API URL.
- ☁️ **Deployment Ready** — Includes Vercel configuration for frontend deployment.
- ❤️ **Health Check Endpoint** — Provides `/api/health` for checking backend availability.
- ⚙️ **Environment-Based Configuration** — Supports separate configuration for local development and deployment.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Vite | Frontend development and build tooling |
| Node.js | JavaScript runtime for the backend |
| Express.js | Backend server and API routes |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| Vercel | Frontend deployment configuration |
| Git & GitHub | Version control and source code management |

## 📂 Project Structure

```text
FullstackToDoApp/
├── client/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vercel.json
│   └── .env.example
├── server/
│   ├── package.json
│   └── .env.example
├── .gitignore
└── README.md
```

*Note: This is a representative structure. The exact files and folders may differ in your repository.*

## ⚙️ Environment Variables

Configure the environment variables required by each part of the application.

### Frontend (`client`)

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000
```

Replace the URL with your deployed backend URL in production.

### Backend (`server`)

Create a `.env` file inside the `server` directory:

```env
PORT=5000
DATABASE_URL=your_mongodb_connection_string
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

| Variable | Purpose |
|---|---|
| `PORT` | Port on which the backend listens |
| `DATABASE_URL` | MongoDB connection string |
| `CLIENT_URL` | Permitted frontend origin for CORS configuration |
| `NODE_ENV` | Application environment |

**Security:** Never commit `.env` files containing credentials or database connection strings. Keep secrets in your deployment platform's environment settings.

## 💻 Run Locally

### Prerequisites

- Node.js and npm
- MongoDB database or a MongoDB Atlas connection
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ChaitanyaDussa/FullstackToDoApp.git
cd FullstackToDoApp
```

### 2. Start the backend

```bash
cd server
npm install
```

Configure the backend environment variables, then run:

```bash
npm run dev
```

The backend will start on the configured port, provided the development script is configured correctly.

### 3. Start the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Vite will display the local frontend URL in your terminal, typically `http://localhost:5173`.

Ensure `VITE_API_URL` points to the backend URL before using the application.

## 🔌 API Health Check

The backend includes a health-check endpoint:

```http
GET /api/health
```

Use this endpoint to check whether the backend is responding.

For local development, if the server runs on port `5000`, visit:

```text
http://localhost:5000/api/health
```

The exact response depends on the implementation in the backend.

## ☁️ Deployment

The project demonstrates how to deploy the frontend and backend independently.

### Frontend — Vercel

1. Import the repository into Vercel.
2. Set the project root directory to `client`.
3. Configure `VITE_API_URL` with the deployed backend URL.
4. Confirm the `vercel.json` configuration supports your application's routing.
5. Deploy the frontend.

### Backend — Node.js Hosting

1. Deploy the `server` directory to a Node.js-compatible hosting platform.
2. Configure `PORT`, `DATABASE_URL`, `CLIENT_URL`, and `NODE_ENV` as appropriate.
3. Allow the deployed frontend origin in the backend's CORS configuration.
4. Verify the `/api/health` endpoint.
5. Update the frontend's `VITE_API_URL` with the backend's public URL and redeploy if necessary.

## 🎯 Learning Objectives

This project demonstrates practical experience with:

- Building a React frontend using Vite.
- Developing backend APIs with Express and Node.js.
- Connecting a backend application to MongoDB using Mongoose.
- Managing environment variables.
- Integrating frontend and backend services.
- Configuring cross-origin requests.
- Deploying a full-stack application.
- Understanding health checks and production configuration.

## 🔮 Future Improvements

- Add task creation, editing, completion, and deletion.
- Implement user authentication and personal task lists.
- Add task priorities, deadlines, and status filters.
- Introduce input validation and consistent API error handling.
- Add automated frontend and backend tests.
- Improve accessibility and mobile responsiveness.

*These are potential enhancements; the implemented features depend on the current codebase.*

## 👨‍💻 Author

**Chaitanya Dussa**

Full Stack Developer | MERN Stack | Generative AI Enthusiast

- **GitHub:** [@ChaitanyaDussa](https://github.com/ChaitanyaDussa)
- **Repository:** [FullstackToDoApp](https://github.com/ChaitanyaDussa/FullstackToDoApp)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/chaitanya-dussa-fullstackdevelopment/)

## 📄 License

Check the repository for an existing license. If you intend to publish the project as open source, add a `LICENSE` file specifying the terms of use.

---

⭐ If you find this project useful, consider starring the repository!

**Built with React, Express, Node.js, and MongoDB.** 🚀
