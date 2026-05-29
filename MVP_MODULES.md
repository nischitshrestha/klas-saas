# KLAS - MVP Modules Specification

## Module Overview

The MVP consists of 8 core modules that cover the essential school management functions.

---

## 1. **Authentication Module**

### Overview
Secure multi-tenant authentication system with JWT tokens and session management.

### Features
- User registration (Email-based signup)
- Login with email/password
- JWT token-based authentication
- Refresh token mechanism
- Password reset via email
- Email verification
- Multi-factor authentication (Future)
- Session management

### API Endpoints
```
POST   /api/auth/signup         # Register new user
POST   /api/auth/login          # Login user
POST   /api/auth/logout         # Logout user
POST   /api/auth/refresh        # Refresh JWT token
POST   /api/auth/forgot-password # Initiate password reset
POST   /api/auth/reset-password # Reset password with token
GET    /api/auth/verify-email   # Verify email address
```

### UI Pages
- `/auth/login` - Login page
- `/auth/signup` - Registration page
- `/auth/forgot-password` - Password recovery
- `/auth/reset-password/[token]` - Reset password form

### Database Tables
- `users` - Core user table
- `sessions` - Session management
- `password_resets` - Password reset tokens

### Key Files
```
src/
├── app/api/auth/
│   ├── login/route.ts
│   ├── signup/route.ts
│   ├── logout/route.ts
│   ├── refresh/route.ts
│   └── verify-email/route.ts
├── app/(auth)/
│   ├── login/page.tsx
│   ├── signup/page.tsx
│   └── forgot-password/page.tsx
├── components/auth/
│   ├── LoginForm.tsx
│   ├── SignupForm.tsx
│   └── ForgotPasswordForm.tsx
├── lib/auth.ts
└── schemas/auth.ts
```

---

## 2. **Dashboard Module**

### Overview
Centralized hub showing relevant information based on user role.

### Features
- Role-based dashboard customization
- Quick stats and KPIs
- Recent activities
- Announcements
- Quick actions
- Calendar integration

### Role-Specific Views

**Super Admin Dashboard**:
- Total schools
- Active users
- Revenue/Subscriptions
- System health
- Recent activities

**School Admin Dashboard**:
- Total students
- Total teachers
- Classes overview
- Attendance summary
- Recent activities

**Teacher Dashboard**:
- My classes
- Today's schedule
- Attendance status
- Students summary
- Quick attendance marking

**Student Dashboard**:
- My class info
- Today's schedule
- Attendance status
- My subjects
- Announcements

**Parent Dashboard**:
- Children overview
- Attendance summary
- Recent activities
- Teacher communications

### API Endpoints
```
GET    /api/dashboard/stats      # Get dashboard statistics
GET    /api/dashboard/activities # Get recent activities
GET    /api/dashboard/announcements # Get announcements
```

### UI Pages
- `/dashboard` - Main dashboard
- `/dashboard/settings` - Settings

### Key Files
```
src/
├── app/(dashboard)/page.tsx
├── components/
│   ├── layout/DashboardLayout.tsx
│   ├── common/StatsCard.tsx
│   ├── common/ActivityList.tsx
│   └── common/AnnouncementCard.tsx
└── services/dashboard.service.ts
```

---

## 3. **Students Module**

### Overview
Manage student profiles, enrollment, and linked parents.

### Features
- Create/Update/Delete student profiles
- Bulk import students
- Assign students to classes
- Link parents to students
- Student search and filtering
- Student details view
- Deactivate/Archive students

### Key Data
- Personal Information (Name, DOB, Gender, Blood Type)
- Contact Information (Address, Email, Phone)
- Academic Info (Roll Number, Student ID, Admission Date)
- Emergency Contact
- Parent/Guardian Links

### API Endpoints
```
GET    /api/students             # List students (with filters, pagination)
POST   /api/students             # Create student
GET    /api/students/[id]        # Get student details
PUT    /api/students/[id]        # Update student
DELETE /api/students/[id]        # Delete/Archive student
POST   /api/students/[id]/assign-class # Assign to class
POST   /api/students/bulk-import # Bulk import students
GET    /api/students/[id]/parents # Get student's parents
```

### UI Pages
- `/dashboard/students` - Student list
- `/dashboard/students/new` - Create student
- `/dashboard/students/[id]` - Student details
- `/dashboard/students/[id]/edit` - Edit student

### Components
```
src/components/students/
├── StudentForm.tsx
├── StudentTable.tsx
├── StudentCard.tsx
├── StudentFilters.tsx
├── BulkImportModal.tsx
└── StudentDetails.tsx
```

### Database Tables
- `students` - Student profiles
- `student_classes` - Student-Class enrollment
- `student_parents` - Student-Parent relationships

---

## 4. **Teachers Module**

### Overview
Manage teacher profiles and class assignments.

### Features
- Create/Update/Delete teacher profiles
- Assign teachers to classes and subjects
- View assigned classes and students
- Teacher details and qualifications
- Department and designation management
- Class teacher assignment

### Key Data
- Personal Information (Name, Email, Phone)
- Professional Details (Qualifications, Specialization, Experience)
- Employment Info (Employee ID, Hire Date, Designation, Department)
- Class Assignments
- Subject Assignments

### API Endpoints
```
GET    /api/teachers             # List teachers (with filters, pagination)
POST   /api/teachers             # Create teacher
GET    /api/teachers/[id]        # Get teacher details
PUT    /api/teachers/[id]        # Update teacher
DELETE /api/teachers/[id]        # Delete teacher
GET    /api/teachers/[id]/classes # Get assigned classes
GET    /api/teachers/[id]/subjects # Get assigned subjects
POST   /api/teachers/[id]/assign-class # Assign to class
```

### UI Pages
- `/dashboard/teachers` - Teacher list
- `/dashboard/teachers/new` - Create teacher
- `/dashboard/teachers/[id]` - Teacher details
- `/dashboard/teachers/[id]/edit` - Edit teacher

### Components
```
src/components/teachers/
├── TeacherForm.tsx
├── TeacherTable.tsx
├── TeacherCard.tsx
├── TeacherFilters.tsx
└── TeacherDetails.tsx
```

### Database Tables
- `teachers` - Teacher profiles
- `class_subjects` - Subject assignments

---

## 5. **Parents Module**

### Overview
Manage parent/guardian profiles and their children.

### Features
- Create/Update/Delete parent profiles
- Link parents to students
- Manage relationship type (Father, Mother, Guardian)
- Parent details and contact information
- Multiple parents per student
- Parent communication preferences

### Key Data
- Personal Information (Name, Email, Phone)
- Relationship (Father, Mother, Guardian, Other)
- Contact Details (Address, Phone)
- Linked Children
- Occupation

### API Endpoints
```
GET    /api/parents              # List parents (with filters, pagination)
POST   /api/parents              # Create parent
GET    /api/parents/[id]         # Get parent details
PUT    /api/parents/[id]         # Update parent
DELETE /api/parents/[id]         # Delete parent
GET    /api/parents/[id]/children # Get linked children
POST   /api/parents/[id]/link-student # Link to student
```

### UI Pages
- `/dashboard/parents` - Parent list
- `/dashboard/parents/new` - Create parent
- `/dashboard/parents/[id]` - Parent details
- `/dashboard/parents/[id]/edit` - Edit parent

### Components
```
src/components/parents/
├── ParentForm.tsx
├── ParentTable.tsx
├── ParentCard.tsx
├── ParentFilters.tsx
└── ParentDetails.tsx
```

### Database Tables
- `parents` - Parent profiles
- `student_parents` - Student-Parent relationships

---

## 6. **Classes Module**

### Overview
Manage classes/grades and student enrollment.

### Features
- Create/Update/Delete classes
- Assign class teachers
- Manage class strength and capacity
- Academic year tracking
- Class schedule management
- Bulk student assignment
- Section management

### Key Data
- Class Name (e.g., "10-A", "Grade 5")
- Grade Level
- Section
- Class Teacher
- Academic Year
- Max Students
- Status (Active/Inactive)

### API Endpoints
```
GET    /api/classes              # List classes (with filters, pagination)
POST   /api/classes              # Create class
GET    /api/classes/[id]         # Get class details
PUT    /api/classes/[id]         # Update class
DELETE /api/classes/[id]         # Delete class
GET    /api/classes/[id]/students # Get class students
GET    /api/classes/[id]/subjects # Get class subjects
POST   /api/classes/[id]/assign-students # Bulk assign students
GET    /api/classes/[id]/attendance # Get class attendance
```

### UI Pages
- `/dashboard/classes` - Class list
- `/dashboard/classes/new` - Create class
- `/dashboard/classes/[id]` - Class details
- `/dashboard/classes/[id]/edit` - Edit class
- `/dashboard/classes/[id]/students` - Class students

### Components
```
src/components/classes/
├── ClassForm.tsx
├── ClassTable.tsx
├── ClassCard.tsx
├── ClassFilters.tsx
├── ClassDetails.tsx
└── ClassStudentList.tsx
```

### Database Tables
- `classes` - Class definitions
- `student_classes` - Student enrollment
- `class_subjects` - Class-Subject mapping

---

## 7. **Subjects Module**

### Overview
Manage subjects/courses and their assignments.

### Features
- Create/Update/Delete subjects
- Assign subjects to classes
- Assign teachers to subjects
- Subject details and scoring info
- Academic year tracking
- Passing score configuration

### Key Data
- Subject Name and Code
- Description
- Max Score
- Passing Score
- Academic Year
- Assigned Teacher
- Assigned Classes

### API Endpoints
```
GET    /api/subjects             # List subjects (with filters, pagination)
POST   /api/subjects             # Create subject
GET    /api/subjects/[id]        # Get subject details
PUT    /api/subjects/[id]        # Update subject
DELETE /api/subjects/[id]        # Delete subject
GET    /api/subjects/[id]/classes # Get assigned classes
GET    /api/subjects/[id]/teacher # Get assigned teacher
POST   /api/subjects/[id]/assign-class # Assign to class
```

### UI Pages
- `/dashboard/subjects` - Subject list
- `/dashboard/subjects/new` - Create subject
- `/dashboard/subjects/[id]` - Subject details
- `/dashboard/subjects/[id]/edit` - Edit subject

### Components
```
src/components/subjects/
├── SubjectForm.tsx
├── SubjectTable.tsx
├── SubjectCard.tsx
├── SubjectFilters.tsx
└── SubjectDetails.tsx
```

### Database Tables
- `subjects` - Subject definitions
- `class_subjects` - Subject-Class mapping

---

## 8. **Attendance Module**

### Overview
Mark and track student attendance with reporting capabilities.

### Features
- Mark attendance (Present, Absent, Late, Leave)
- Bulk attendance marking
- Attendance history and records
- Attendance reports (by student, class, subject)
- Attendance percentage calculation
- Date-range filtering
- Attendance statistics
- Late submission handling
- Attendance approval workflow

### Key Data
- Student ID
- Class/Section
- Subject (optional)
- Attendance Date
- Status (Present, Absent, Late, Leave)
- Remarks
- Marked By (Teacher)

### API Endpoints
```
GET    /api/attendance           # Get attendance records (with filters)
POST   /api/attendance           # Mark attendance
GET    /api/attendance/[id]      # Get attendance record
PUT    /api/attendance/[id]      # Update attendance
DELETE /api/attendance/[id]      # Delete attendance
POST   /api/attendance/bulk-create # Bulk mark attendance
GET    /api/attendance/reports/student # Student attendance report
GET    /api/attendance/reports/class # Class attendance report
GET    /api/attendance/reports/subject # Subject attendance report
GET    /api/attendance/statistics # Attendance statistics
```

### UI Pages
- `/dashboard/attendance` - Attendance list/records
- `/dashboard/attendance/new` - Mark attendance
- `/dashboard/attendance/[id]` - View attendance record
- `/dashboard/attendance/[id]/edit` - Edit attendance
- `/dashboard/attendance/report` - Attendance reports

### Components
```
src/components/attendance/
├── AttendanceForm.tsx
├── AttendanceTable.tsx
├── AttendanceMarker.tsx
├── AttendanceMarkerBulk.tsx
├── AttendanceFilters.tsx
├── AttendanceReportChart.tsx
├── AttendanceReportTable.tsx
└── AttendanceStatistics.tsx
```

### Database Tables
- `attendance` - Attendance records

---

## Module Dependencies Map

```
Authentication
    |
    v
Dashboard ← Core User Roles
    |
    ├─→ Students
    ├─→ Teachers
    ├─→ Parents
    ├─→ Classes
    ├─→ Subjects
    └─→ Attendance (depends on Students, Classes, Subjects)
```

## Implementation Priority

1. **Phase 1**: Authentication + Dashboard
2. **Phase 2**: Students + Teachers + Parents
3. **Phase 3**: Classes + Subjects
4. **Phase 4**: Attendance + Reports

## Cross-Module Features

- **Filtering & Search**: All modules support advanced filtering
- **Pagination**: All list pages support pagination
- **Export**: Generate CSV/Excel reports
- **Bulk Operations**: Bulk import/export data
- **Audit Logging**: Track all changes
- **Notifications**: Real-time updates for important actions
