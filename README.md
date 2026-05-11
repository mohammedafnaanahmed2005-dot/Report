# Nexus ERP - AI-Powered Student Progress Report & Analytics System

Nexus ERP is a futuristic, professional-grade School Management System designed for tracking student performance, generating academic reports, and providing AI-driven insights and predictions.

## 🚀 Key Features

- **Futuristic Dashboard**: Glassmorphism UI with real-time stats and performance trends.
- **Secure Authentication**: Role-based login for Principal and Admin with separate workplaces.
- **Smart Student Profiles**: Add students with photo and principal signature uploads + parent information.
- **Enhanced Student Records**: Track father's name, mother's name, and contact details.
- **Academic Evaluation**: Comprehensive marks entry for core subjects.
- **AI Analytics**: Automatic generation of subject-wise performance analysis, strengths, and weaknesses.
- **Prediction Engine**: Deterministic & AI-based prediction of future performance based on current trends and attendance.
- **PET & Extra-Curricular Reports**: Specialized evaluation for sports and soft skills.
- **PDF Report Export**: Professional, printable report cards with charts and digital signatures.
- **Staff Task Management**: Integrated task tracker for school staff.

## 🛠️ Tech Stack

- **Frontend**: Next.js 15 (App Router), Tailwind CSS v4, Framer Motion.
- **Authentication**: JWT with bcryptjs, HTTP-only cookies.
- **Charts**: Recharts & Chart.js.
- **Backend**: Next.js API Routes.
- **Database**: MongoDB (via Mongoose).
- **PDF Generation**: jsPDF & html2canvas.

## 📋 Getting Started

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Environment Setup**:
    Create a `.env.local` file and add your MongoDB URI and JWT Secret:
    ```env
    MONGODB_URI=your_mongodb_connection_string
    JWT_SECRET=your-secret-key-change-in-production
    NODE_ENV=development
    ```

3.  **Run Locally**:
    ```bash
    npm run dev
    ```

4.  **Create Your First Account**:
    Open `http://localhost:3000/login` and register as Principal or Admin.

5.  **Access the Dashboard**:
    You'll be automatically logged in after registration.

## 🔐 Authentication System

### Features
- **Role-Based Access**: Separate Principal and Admin roles
- **Multi-Workplace Support**: Each user has their own workplace/school
- **JWT Tokens**: Secure token-based authentication
- **Session Management**: 24-hour expiration with secure cookies
- **Password Security**: Bcryptjs hashing with 10 salt rounds

### Login/Registration
- Navigate to `/login`
- Register with your school details
- Login with email and password
- Automatic session management

See [AUTHENTICATION_FEATURES.md](./AUTHENTICATION_FEATURES.md) for detailed documentation.

## 👥 Student Management Enhancements

### New Parent Information Fields
- **Father's Name** (optional)
- **Mother's Name** (optional)
- **Parent Name** (primary contact)
- **Contact Number**
- **Address**

### Enhanced Student List
- Expandable detail view showing all parent information
- Quick access to student contacts and address
- Attendance summary at a glance
- Search and filter functionality

See [QUICK_START.md](./QUICK_START.md) for a quick guide.

## 🧠 AI Prediction Logic

The system uses a sophisticated scoring engine that analyzes:
- **Historical Consistency**: Subject-wise trends.
- **Attendance Impact**: Correlates attendance with final grades.
- **Improvement Potential**: Predicts future marks if attendance and assignment quality improve by 15-20%.

## 🎨 Design Aesthetic

The application features a **"Midnight Slate"** theme with glassmorphism components, vibrant emerald accents, and smooth Framer Motion transitions to ensure a premium, ERP-level experience.
