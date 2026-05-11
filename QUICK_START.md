# 🚀 Quick Start Guide - Authentication & Student Management

## What's New

Your School ERP system now includes:

✅ **Separate Authentication** for Principal and Admin roles
✅ **Student Parent Information** - Father's name, Mother's name, and contact details
✅ **Expanded Student Records** with detailed view
✅ **Secure Login System** with JWT authentication

---

## 🔧 Setup (First Time Only)

### Step 1: Configure Environment
Create `.env.local` file in the root directory:
```
MONGODB_URI=mongodb://localhost:27017/school_erp
JWT_SECRET=change_this_to_a_secure_random_string_in_production
NODE_ENV=development
```

### Step 2: Install & Run
```bash
npm install
npm run dev
```

### Step 3: Create Your First Account
1. Navigate to `http://localhost:3000/login`
2. Click "Sign up"
3. Fill in the registration form:
   - Email: `admin@school.com`
   - Password: `admin@123` (or your choice)
   - Name: `School Administrator`
   - Role: `Admin` (or `Principal`)
   - Workplace ID: `school_001`
   - Workplace Name: `ABC Public School`
4. Click "Create Account"

### Step 4: You're In!
You'll be automatically logged in and redirected to the dashboard.

---

## 📝 Adding Students

### New Fields Available
When adding a student, you now have:
- **Father's Name** (optional)
- **Mother's Name** (optional)
- **Parent Name** (required - primary contact)
- **Contact Number** (required)
- **Address** (required)

### Adding a Student
1. Click "Add Student" button
2. **Step 1**: Fill in basic info + parent details
3. **Step 2**: Upload student photo and principal's signature
4. **Step 3**: Review and submit

---

## 👥 Viewing Student Details

### Expanded Student List
1. Go to **Students** section
2. Click the **chevron (▼)** icon next to any student
3. View detailed information:
   - Father's name
   - Mother's name
   - Contact number
   - Address
   - Attendance summary

### Quick Actions
- **▼ Icon**: Expand/collapse details
- **📄 Icon**: View student report
- **🗑️ Icon**: Delete student

---

## 🔐 Authentication Features

### Login
- Click **"Sign In"** on login page
- Enter email and password
- Automatically redirected to dashboard

### Role-Based Access
- **Principal**: Full school management
- **Admin**: Administrative functions
- Each role can have separate workplace

### User Menu
Top-right corner shows:
- Your name
- Your role
- Click profile → **Logout** when done

### Sessions
- Sessions expire after 24 hours
- Secure HTTP-only cookies
- Automatic re-login redirect

---

## 🔗 Important Links

| Link | Purpose |
|------|---------|
| `/login` | Login/Registration |
| `/students` | Student directory |
| `/students/add` | Add new student |
| `/reports/:id` | Student report |
| `/tasks` | Task management |

---

## ⚠️ Important Notes

1. **Keep JWT_SECRET Safe**: In production, use a strong, unique secret
2. **Password Requirements**: Minimum 6 characters
3. **Email Uniqueness**: Each email can only be registered once
4. **Workplace ID**: Use unique identifier for your school
5. **Parent Fields**: Father's and Mother's names are optional, but recommended

---

## 🆘 Troubleshooting

### Can't Log In
- Check that MongoDB is running
- Verify `.env.local` is configured correctly
- Make sure you registered an account first

### Parent Fields Not Showing
- Refresh the page
- Check that you're on the updated version
- Clear browser cache

### Database Issues
- Ensure MongoDB is running locally or connection string is correct
- Check `.env.local` MONGODB_URI

### Lost Password?
- No password reset yet - contact system admin
- (Future feature to implement)

---

## 📚 For More Details
See [AUTHENTICATION_FEATURES.md](./AUTHENTICATION_FEATURES.md) for complete documentation.

---

## 💡 Tips & Tricks

1. **Search**: Use the search bar to quickly find students
2. **Batch Checking**: Expand multiple students to compare details
3. **Mobile Friendly**: The interface works on tablets too
4. **Dark Mode**: Already enabled by default

---

Happy Teaching! 🎓
