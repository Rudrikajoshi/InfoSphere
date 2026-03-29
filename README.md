# InfoSphere: AI-Powered RSS Aggregator

InfoSphere is a full-stack web application designed to be a central hub for all your news and articles. It allows users to subscribe to RSS feeds, read articles in a clean and unified interface, and leverage the power of AI to get summaries and keywords for each article.

## 🌟 Features in Detail

### User Authentication

*   **Email & Password Signup:** Users can create an account using their email and a password. A One-Time Password (OTP) is sent to their email for verification, ensuring the validity of the email address.
*   **Google OAuth 2.0:** For a quicker and more seamless experience, users can sign up or log in using their Google account.
*   **Secure Sessions:** User sessions are managed using JSON Web Tokens (JWT), which are generated upon successful login and are required for accessing protected routes.

### RSS Feed Management
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:5173',
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true, // agar cookies ya authorization header bhejna ho
}));

*   **Add Feeds:** Users can add any valid RSS feed by providing its URL. The system fetches the feed's details and adds it to the user's subscription list.
*   **View Feeds:** All subscribed feeds are displayed in the user's dashboard.
*   **Delete Feeds:** Users can easily unsubscribe from feeds they no longer wish to follow.

### Article Aggregation and Reading

*   **Automated Fetching:** A background scheduler runs every 15 minutes to automatically fetch new articles from all subscribed feeds.
*   **Full Content Scraping:** If an RSS feed only provides a snippet of the article, InfoSphere attempts to scrape the full content from the article's source link using Mozilla's Readability library.
*   **Unified Reader View:** All articles are presented in a consistent and easy-to-read format.
*   **Mark as Read:** Users can mark articles as read to keep track of their reading progress.

### AI-Powered Insights

*   **Article Summarization:** For each new article, the system uses the Google Gemini AI API to generate a concise summary, allowing users to quickly grasp the main points of an article.
*   **Keyword Extraction:** The AI also extracts relevant keywords from each article, which can be used for categorization and search (a potential future feature).

## 🏗️ System Architecture

InfoSphere is built with a modern client-server architecture:

*   **Frontend:** A single-page application (SPA) built with React. It's responsible for rendering the user interface and communicating with the backend via a REST API.
*   **Backend:** A Node.js server built with Express. It handles business logic, user authentication, database interactions, and communication with external services like the Google AI API.
*   **Database:** A MongoDB database is used to store user data, subscribed feeds, and articles.

```
[Frontend (React)] <--> [Backend (Node.js/Express)] <--> [Database (MongoDB)]
       |                                  |
       |                                  +--> [Google AI API]
       |                                  |
       +----------------------------------+--> [External RSS Feeds]
```

## 🔧 Backend Documentation

### API Endpoints

All endpoints are prefixed with `/api`.

| Route                  | Method | Description                                       | Protected |
| ---------------------- | ------ | ------------------------------------------------- | --------- |
| `/users/signup`        | `POST` | Register a new user.                              | No        |
| `/users/login`         | `POST` | Authenticate a user and get a JWT.                | No        |
| `/users/google-login`  | `POST` | Authenticate or register a user with Google.      | No        |
| `/users/verify-otp`    | `POST` | Verify a user's email with an OTP.                | No        |
| `/feeds`               | `POST` | Add a new RSS feed to the user's subscriptions.   | Yes       |
| `/feeds`               | `GET`  | Get all feeds for the logged-in user.             | Yes       |
| `/feeds/:id`           | `DELETE`| Delete a feed from the user's subscriptions.      | Yes       |
| `/articles`            | `GET`  | Get all articles for the logged-in user.          | Yes       |
| `/articles/:id/read`   | `PATCH`| Mark a specific article as read.                  | Yes       |

### Authentication Flow

1.  **Registration:** A new user is created with `isVerified: false`. An OTP is generated, stored in the user's document, and sent via email.
2.  **Verification:** The user submits the OTP. If it's valid and not expired, `isVerified` is set to `true`, and a JWT is issued.
3.  **Login:** On successful login, a JWT is generated and sent to the client.
4.  **Authorization:** The `protect` middleware is used on protected routes. It verifies the `Authorization` header's JWT.

### Database Schema

*   **User (`users` collection):**
    *   `name`: `String`
    *   `email`: `String` (unique)
    *   `password`: `String` (hashed)
    *   `googleId`: `String`
    *   `isVerified`: `Boolean`
    *   `otp`: `String`
    *   `otpExpires`: `Date`
*   **Feed (`feeds` collection):**
    *   `userId`: `ObjectId` (references `User`)
    *   `feedUrl`: `String`
    *   `title`: `String`
    *   `description`: `String`
    *   `link`: `String`
    *   `lastFetched`: `Date`
*   **Article (`articles` collection):**
    *   `feedId`: `ObjectId` (references `Feed`)
    *   `userId`: `ObjectId` (references `User`)
    *   `title`: `String`
    *   `link`: `String` (unique)
    *   `content`: `String`
    *   `publishedAt`: `Date`
    *   `summary`: `String` (AI-generated)
    *   `keywords`: `[String]` (AI-generated)
    *   `isRead`: `Boolean`

### Services

*   **`aiService.js`:** Communicates with the Google Gemini API to generate summaries and keywords.
*   **`rssFetcher.js`:** Fetches RSS feeds, parses them, and stores new articles. It orchestrates the scraping and AI services.
*   **`scheduler.js`:** Uses `node-cron` to schedule the `rssFetcher` to run every 15 minutes.
*   **`scraper.js`:** Uses `JSDOM` and `@mozilla/readability` to extract the full text of an article from a URL.
*   **`sendEmail.js`:** (Assumed) A utility for sending emails, used for OTP verification.

## 🎨 Frontend Documentation

### Component Structure

*   **`pages/`:** Contains the top-level components for each page (route).
    *   `LandingPage.jsx`: The application's homepage.
    *   `Login.jsx`: The user login page, including the Google login button.
    *   `Signup.jsx`: The user registration page.
    *   `OtpVerification.jsx`: The page for users to enter their OTP.
*   **`components/`:** (Assumed) Contains reusable UI components (e.g., buttons, inputs, modals).
*   **`api/`:**
    *   `axios.js`: A pre-configured Axios instance for making API requests to the backend.
*   **`App.jsx`:** The root component that sets up the application's routing using `react-router-dom`.

### Routing

| Path                  | Component              | Description                               |
| --------------------- | ---------------------- | ----------------------------------------- |
| `/`                   | `LandingPage`          | The main landing page.                    |
| `/login`              | `Login`                | The user login page.                      |
| `/signup`             | `Signup`               | The user registration page.               |
| `/verify-otp/:email`  | `OtpVerification`      | The OTP verification page.                |
| `/dashboard`          | (Not yet implemented)  | The main dashboard after login.           |

## 🚀 Getting Started

### Prerequisites

*   Node.js (v18 or higher) and npm
*   MongoDB (local or a cloud instance like MongoDB Atlas)
*   A Google account for setting up OAuth and the Gemini AI API.

### Backend Setup

1.  Navigate to the `backend` directory: `cd backend`
2.  Install dependencies: `npm install`
3.  Create a `.env` file and add the following variables:
    ```
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=a_strong_secret_key
    FRONTEND_URL=http://localhost:5173
    PORT=8081
    GEMINI_API_KEY=your_google_gemini_api_key
    GOOGLE_CLIENT_ID=your_google_oauth_client_id
    # Add your email service credentials (e.g., for Nodemailer)
    EMAIL_HOST=...
    EMAIL_PORT=...
    EMAIL_USER=...
    EMAIL_PASS=...
    ```
4.  Start the server: `npm run dev`

### Frontend Setup

1.  Navigate to the `frontend` directory: `cd frontend`
2.  Install dependencies: `npm install`
3.  Create a `.env` file and add the following variable:
    ```
    VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
    ```
4.  Start the development server: `npm run dev`

The application should now be running, with the frontend accessible at `http://localhost:5173` and the backend at `http://localhost:8081`.
