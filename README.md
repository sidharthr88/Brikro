# BRIKRO – Construction Material Reuse & Exchange Platform

**Smart Supplies. Smart Savings. Smarter Sites.**

BRIKRO is a MERN-stack web application designed to simplify the buying and selling of construction materials. It provides a common platform where users can buy or sell new and reusable construction materials, helping reduce material wastage, lower construction costs and encourage sustainable construction practices.

##  Overview

Construction projects often generate surplus materials that go unused or are discarded. At the same time, other projects require similar materials at additional costs.

BRIKRO bridges this gap by connecting buyers and sellers through a single digital marketplace. It also incorporates transporter management, location-based features and administrative controls to support the material exchange process.

##  Key Features

- **Buyer & Seller Accounts:** A single user account can be used for both buying and selling construction materials.
- **Material Marketplace:** Browse, list and exchange construction materials.
- **User Authentication:** Secure authentication using JWT and password hashing with bcrypt.
- **OTP Verification:** Email-based OTP verification.
- **Password Recovery:** Forgot-password functionality with email verification.
- **Transporter Management:** Transporter registration and admin approval workflow.
- **Seller Approval:** Seller verification and approval by the administrator.
- **GPS Integration:** Location-based functionality using maps.
- **Transport Fee Calculation:** Transportation charges are handled separately from material prices.
- **Order Management:** Manage and track material orders.
- **Admin Dashboard:** Administrative controls for managing users, sellers, transporters and platform activities.

##  Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Material UI |
| Backend | Node.js, Express.js |
| Database | MongoDB, MongoDB Atlas |
| Authentication | JSON Web Token (JWT), bcrypt |
| API | REST APIs |
| Maps | GPS / Map Integration |
| Version Control | Git, GitHub |

##  Application Architecture

BRIKRO follows a client-server architecture using the MERN stack.

```text
             USER
               |
               v
       React.js Frontend
               |
          REST APIs
               |
               v
       Node.js + Express
               |
               v
          MongoDB
               |
               v
       Data Management
```

##  Security Features

- Password hashing using bcrypt.
- JWT-based authentication.
- OTP-based email verification.
- Protected routes for authenticated users.
- Role-based access and administrative controls.
- Separate approval workflows for sellers and transporters.

##  Installation & Setup

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account or local MongoDB
- Git

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Brikro
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory and configure the required environment variables.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Add any additional email service and map integration credentials required by your implementation.

Start the backend:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend development server will display its local URL in the terminal.

##  Project Structure

```text
Brikro/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
