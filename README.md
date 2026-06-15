# StudyNotion Edtech Project

StudyNotion is a full-stack EdTech web application that enables instructors to create and publish courses and allows students to browse, purchase, and learn from them. Built with the MERN stack, it supports role-based access for Students, Instructors, and Admins, with integrated payment processing and media management.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Overview](#api-overview)
- [Database Models](#database-models)

---

## Features

**For Students**
- Browse and search courses by category
- Purchase courses via Razorpay payment gateway
- Track enrolled courses and monitor learning progress
- Rate and review completed courses
- Manage profile with avatar and additional details

**For Instructors**
- Create, edit, and publish courses with sections and subsections
- Upload video lectures and thumbnails to Cloudinary
- View an instructor dashboard with course statistics and earnings
- Manage draft and published course states

**For All Users**
- OTP-based email verification on signup
- JWT-based authentication with secure cookie handling
- Password reset via email link
- Contact form with automated email response
- Responsive UI with light/dark-friendly design

---

## Tech Stack

**Frontend**
- React 18, React Router v6
- Redux Toolkit for global state management
- Tailwind CSS for styling
- React Hook Form for form handling
- Axios for HTTP requests
- Chart.js for instructor analytics
- Swiper for carousels, Video React for course playback

**Backend**
- Node.js with Express
- MongoDB with Mongoose ODM
- JWT for authentication, bcrypt for password hashing
- Nodemailer for transactional emails
- Razorpay for payment processing
- Cloudinary for media (images and videos) storage
- express-fileupload for handling file uploads

---

## Project Structure

```
studynotion-edtech-project-main/
├── public/                    # Static assets and HTML entry point
├── src/                       # React frontend source
│   ├── assets/                # Images and logos
│   ├── components/
│   │   ├── Common/            # Shared components (Navbar, Footer, etc.)
│   │   └── core/
│   │       ├── Auth/          # Login, Signup, OTP, Password reset
│   │       ├── HomePage/      # Landing page sections
│   │       ├── AboutPage/     # About page
│   │       ├── Catalog/       # Course catalog listing
│   │       ├── Course/        # Course detail page
│   │       ├── ViewCourse/    # In-course video player
│   │       ├── Dashboard/     # Student and instructor dashboards
│   │       └── ContactUsPage/ # Contact form
│   ├── hooks/                 # Custom React hooks
│   ├── pages/                 # Top-level page components
│   ├── reducer/               # Redux root reducer
│   ├── services/operations/   # API call functions (auth, course, payment, etc.)
│   ├── slices/                # Redux slices (auth, cart, course, etc.)
│   └── utils/                 # Utility helpers
├── server/                    # Express backend
│   ├── config/                # DB, Cloudinary, and Razorpay configuration
│   ├── controllers/           # Route handler logic
│   ├── mail/templates/        # HTML email templates
│   ├── middleware/            # JWT auth middleware, role guards
│   ├── models/                # Mongoose schemas
│   ├── routes/                # Express route definitions
│   ├── utils/                 # Mail sender, image uploader, helpers
│   └── index.js               # Server entry point
├── package.json               # Frontend dependencies and scripts
└── .env                       # Frontend environment variables (see below)
```

---

## Getting Started

### Prerequisites

- Node.js v16 or higher (see `.nvmrc`)
- npm v8 or higher
- A MongoDB database (local or Atlas)
- Cloudinary account
- Razorpay account (for payment features)
- An SMTP email account (Gmail or similar)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/studynotion-edtech-project.git
   cd studynotion-edtech-project
   ```

2. **Install frontend dependencies**

   ```bash
   npm install
   ```

3. **Install backend dependencies**

   ```bash
   cd server
   npm install
   cd ..
   ```

4. **Configure environment variables**

   Copy the example env file and fill in your values:

   ```bash
   cp server/.env.example server/.env
   ```

   See the [Environment Variables](#environment-variables) section for details.

5. **Run the application**

   To start both the frontend and backend concurrently:

   ```bash
   npm run dev
   ```

   Or start them separately:

   ```bash
   # Terminal 1 — frontend (runs on port 3000)
   npm start

   # Terminal 2 — backend (runs on port 4000)
   cd server && npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

Create a `.env` file inside the `server/` directory with the following variables:

```env
# JWT Secret Key used for signing and verifying JSON Web Tokens
JWT_SECRET=
s
# MongoDB connection string
MONGODB_URL=

# Email server settings (used for OTP, password reset, enrollment emails)
MAIL_HOST=
MAIL_USER=
MAIL_PASS=

# Cloudinary credentials (for image and video uploads)
CLOUD_NAME=
API_KEY=
API_SECRET=

# Razorpay credentials (for payment processing)
RAZORPAY_KEY=
RAZORPAY_SECRET=
```

For the React frontend, create a `.env` file in the project root if you need to override the default API base URL:

```env
REACT_APP_BASE_URL=http://localhost:4000/api/v1
```

---

## Available Scripts

From the project root:

| Script | Description |
|--------|-------------|
| `npm start` | Start the React development server on port 3000 |
| `npm run build` | Build the frontend for production |
| `npm run dev` | Start both frontend and backend concurrently |
| `npm run server` | Start the backend server only (via nodemon) |
| `npm test` | Run frontend tests |

---

## API Overview

All backend routes are prefixed with `/api/v1`.

**Auth** — `/api/v1/auth`
- `POST /sendotp` — Send OTP to email for verification
- `POST /signup` — Register a new user
- `POST /login` — Login and receive a JWT cookie
- `POST /changepassword` — Change the logged-in user's password

**Profile** — `/api/v1/profile`
- `PUT /updateProfile` — Update user's additional details
- `GET /getUserDetails` — Fetch the logged-in user's profile
- `GET /getEnrolledCourses` — Fetch all courses a student is enrolled in
- `DELETE /deleteProfile` — Delete the user's account

**Courses** — `/api/v1/course`
- `POST /createCourse` — Create a new course (Instructor only)
- `GET /getAllCourses` — List all published courses
- `GET /getCourseDetails/:id` — Get details of a specific course
- `POST /addSection` — Add a section to a course
- `POST /addSubSection` — Add a subsection (video lecture) to a section
- `POST /createRating` — Submit a rating and review for a course

**Payments** — `/api/v1/payment`
- `POST /capturePayment` — Initiate a Razorpay order for course purchase
- `POST /verifyPayment` — Verify payment signature and enroll the student
- `POST /sendPaymentSuccessEmail` — Send a payment confirmation email

**Contact** — `/api/v1/reach`
- `POST /contact` — Submit the contact form

---

## Database Models

| Model | Description |
|-------|-------------|
| `User` | Stores user info, account type (Student, Instructor, Admin), enrolled courses, and course progress references |
| `Profile` | Additional user details such as gender, date of birth, bio, and contact number |
| `Course` | Course metadata including name, description, price, thumbnail, sections, tags, and enrolled students |
| `Section` | A named section within a course containing multiple subsections |
| `SubSection` | An individual video lecture with title, description, duration, and video URL |
| `Category` | Course categories used to group and browse courses |
| `RatingAndReview` | Student ratings and written reviews linked to a course |
| `CourseProgress` | Tracks which subsections a student has completed within a course |
| `OTP` | Time-limited OTP records used for email verification during signup |
