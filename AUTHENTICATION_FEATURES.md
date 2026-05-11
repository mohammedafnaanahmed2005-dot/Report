# Authentication & Student Management Features

## Overview
This document outlines the new authentication system and enhanced student management features added to the School ERP system.

## 🔐 Authentication System

### Features
1. **Role-Based Authentication**
   - Principal Role
   - Admin Role
   - Separate workplaces for each role

2. **Secure Login/Registration**
   - JWT token-based authentication
   - Password hashing with bcryptjs
   - Session management with HTTP-only cookies
   - Token expiration (24 hours)

3. **Multi-Workplace Support**
   - Each user has a unique `workplaceId`
   - Each user has a `workplaceName` (school name)
   - Role-based access control

### API Endpoints

#### Login
- **Endpoint**: `POST /api/auth/login`
- **Body**: 
  ```json
  {
    "email": "user@example.com",
    "password": "password"
  }
  ```
- **Response**: 
  ```json
  {
    "success": true,
    "user": {
      "id": "...",
      "email": "...",
      "name": "...",
      "role": "principal|admin",
      "workplaceId": "...",
      "workplaceName": "..."
    },
    "token": "..."
  }
  ```

#### Register
- **Endpoint**: `POST /api/auth/register`
- **Body**: 
  ```json
  {
    "email": "user@example.com",
    "password": "password",
    "name": "John Doe",
    "role": "principal|admin",
    "workplaceId": "school_001",
    "workplaceName": "ABC Public School"
  }
  ```

#### Verify Authentication
- **Endpoint**: `GET /api/auth/verify`
- **Returns**: Current user info if authenticated

#### Logout
- **Endpoint**: `POST /api/auth/logout`
- **Clears**: Authentication cookie and token

### Login Page Features
- Clean, modern authentication UI
- Toggle between Login and Registration
- Role selection (Principal/Admin)
- Workplace ID and name fields
- Password visibility toggle
- Error handling and validation
- Loading states

**Access**: Visit `/login` to access the login/registration page

## 👥 Enhanced Student Management

### New Student Fields

1. **Father's Name** - Optional field for father's information
2. **Mother's Name** - Optional field for mother's information
3. **Parent Name** - Primary contact parent name (required)
4. **Contact Number** - Primary contact number
5. **Address** - Student's residential address

### Student Form Updates

The "Add Student" form has been enhanced with:
- **Step 1**: Basic information including new parent fields
- **Step 2**: Photo and signature uploads
- **Step 3**: Review and confirmation

#### New Parent Fields Section
- Father's Name (optional)
- Mother's Name (optional)
- Parent Name (required)
- Contact Number (required)
- Address (required)

### Student List Features

1. **Expandable Detail View**
   - Click the chevron icon to expand student details
   - View all parent information
   - See complete student record

2. **Detailed Information Displayed**
   - Father's Name
   - Mother's Name
   - Parent Name
   - Contact Number
   - Date of Birth
   - Admission Number
   - Residential Address
   - Attendance Summary

3. **Search Functionality**
   - Search by student name
   - Search by roll number
   - Search by class

4. **Quick Actions**
   - View Details (expand)
   - View Report (link to reports)
   - Delete Student
   - Clear All Data (admin only)

### Student Model Updates

```typescript
{
  // ... existing fields
  fatherName: { type: String, required: false },
  motherName: { type: String, required: false },
  parentName: { type: String, required: true },
  contactNumber: { type: String, required: true },
  address: { type: String, required: true },
}
```

## 🛡️ Security Features

1. **JWT Authentication**
   - Secure token-based authentication
   - 24-hour expiration
   - Token stored in HTTP-only cookies

2. **Password Security**
   - Passwords hashed with bcryptjs (10 salt rounds)
   - Never stored in plain text
   - Password validation (minimum 6 characters)

3. **Authorization**
   - Role-based access control
   - Workplace-scoped data
   - Protected API routes

4. **Protected Pages**
   - Automatic redirect to login if not authenticated
   - Session persistence across page reloads
   - Loading state during authentication check

## 🔧 Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Configuration
Create a `.env.local` file in the root directory:
```
MONGODB_URI=mongodb://localhost:27017/school_erp
JWT_SECRET=your-secret-key-change-in-production
NODE_ENV=development
```

### 3. Create First User (Admin)

Use the registration form at `/login`:
- Email: admin@school.com
- Password: admin@123
- Name: School Administrator
- Role: Admin
- Workplace ID: school_001
- Workplace Name: ABC Public School

### 4. Start the Application
```bash
npm run dev
```

## 🔑 Key Files

### Authentication Files
- `/src/lib/auth.ts` - JWT token utilities
- `/src/lib/useAuth.ts` - React hook for authentication
- `/src/app/api/auth/login/route.ts` - Login endpoint
- `/src/app/api/auth/register/route.ts` - Registration endpoint
- `/src/app/api/auth/logout/route.ts` - Logout endpoint
- `/src/app/api/auth/verify/route.ts` - Verification endpoint
- `/src/app/login/page.tsx` - Login page
- `/src/components/AuthProvider.tsx` - Auth wrapper component

### Student Management Files
- `/src/models/Student.ts` - Updated Student model with parent fields
- `/src/models/User.ts` - New User model for authentication
- `/src/app/students/add/page.tsx` - Updated student form with parent fields
- `/src/app/students/page.tsx` - Enhanced student list with details view
- `/src/components/layout/Navbar.tsx` - Updated navbar with user info and logout

## 📋 Workflow

### For Principals
1. Register/Login with Principal role
2. Add students to their school
3. Fill student details including parent information
4. View student records with expandable details
5. Access student reports
6. Logout when done

### For Admins
1. Register/Login with Admin role
2. Manage students and records
3. View detailed student information
4. Manage system data

## 🚀 Future Enhancements

1. Role-based permissions (different access levels)
2. Student parent portal login
3. Parent-student communication
4. Mobile app for parent access
5. Advanced analytics
6. Bulk student import

## 📞 Support

For issues or questions, please refer to the API documentation or create an issue in the project repository.
