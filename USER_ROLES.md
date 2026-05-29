# KLAS - User Roles & Permissions Matrix

## Role Hierarchy

```
SUPER_ADMIN (Platform Level)
  └── SCHOOL_ADMIN (School Level)
        ├── TEACHER
        ├── STUDENT
        └── PARENT
```

## Detailed Roles & Permissions

### 1. **SUPER_ADMIN** - Platform Administrator
**Scope**: Global (All Schools)

**Permissions**:
- ✅ Manage all schools/tenants
- ✅ View analytics across all schools
- ✅ Manage billing and subscriptions
- ✅ Create and manage school admins
- ✅ System configuration
- ✅ Access audit logs
- ✅ User support and account recovery

**UI Access**:
- Admin Dashboard
- Schools Management
- Users Management
- Billing Dashboard
- System Analytics
- Support Center

---

### 2. **SCHOOL_ADMIN** - School Administrator
**Scope**: Single School/Tenant

**Permissions**:
- ✅ Manage all users in school (Teachers, Students, Parents)
- ✅ Create and manage classes
- ✅ Create and manage subjects
- ✅ View all attendance records
- ✅ Generate reports
- ✅ Manage school settings
- ✅ View school analytics
- ✅ Manage school profile
- ✅ Create and manage teacher accounts
- ✅ View and download reports
- ❌ Access billing (Super Admin only)
- ❌ Manage other schools

**UI Access**:
- Dashboard (School Overview)
- Student Management
- Teacher Management
- Parent Management
- Class Management
- Subject Management
- Attendance Management
- Reports & Analytics
- School Settings

---

### 3. **TEACHER** - Educator
**Scope**: Assigned Classes & Subjects

**Permissions**:
- ✅ View assigned classes
- ✅ View students in their classes
- ✅ Mark attendance for their classes
- ✅ View attendance reports for their students
- ✅ Update their own profile
- ✅ View class schedule
- ✅ View assigned subjects
- ✅ Access teaching resources
- ❌ Modify student data
- ❌ Modify class information
- ❌ Access other teachers' classes
- ❌ Access admin functions

**UI Access**:
- Dashboard (My Classes)
- My Classes
- My Students
- Attendance Marking
- Attendance Reports
- Profile
- Schedule

---

### 4. **STUDENT** - Learner
**Scope**: Own Profile & Class

**Permissions**:
- ✅ View own profile
- ✅ View own class information
- ✅ View class schedule
- ✅ View own attendance record
- ✅ View assigned subjects
- ✅ Update own password
- ✅ View announcements
- ❌ Modify any records
- ❌ Access other students' data
- ❌ Access admin functions

**UI Access**:
- Dashboard (My Class)
- My Profile
- My Attendance
- My Class
- Schedule
- Announcements

---

### 5. **PARENT** - Guardian
**Scope**: Children's Data Only

**Permissions**:
- ✅ View child's profile
- ✅ View child's class information
- ✅ View child's attendance
- ✅ View child's schedule
- ✅ Communicate with teachers
- ✅ Update own profile
- ✅ Update own password
- ✅ View child's subjects
- ❌ Modify student records
- ❌ Access other parents' data
- ❌ Access admin functions

**UI Access**:
- Dashboard (Children's Overview)
- My Children
- Child Profile
- Child Attendance
- Child Schedule
- Teacher Communication
- Profile

---

## Permission Matrix

| Operation | Super Admin | School Admin | Teacher | Student | Parent |
|-----------|:-----------:|:------------:|:-------:|:-------:|:------:|
| **Users** |
| Create User | ✅ | ✅ | ❌ | ❌ | ❌ |
| View All Users | ✅ | ✅ | ❌ | ❌ | ❌ |
| Edit User | ✅ | ✅ | 🔒* | ❌ | 🔒* |
| Delete User | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Students** |
| Create Student | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Students | ✅ | ✅ | 🔒** | 🔒** | 🔒*** |
| Edit Student | ✅ | ✅ | ❌ | 🔒** | ❌ |
| Delete Student | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Teachers** |
| Create Teacher | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Teachers | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit Teacher | ✅ | ✅ | 🔒* | ❌ | ❌ |
| Delete Teacher | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Parents** |
| Create Parent | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Parents | ✅ | ✅ | ❌ | ❌ | 🔒* |
| Edit Parent | ✅ | ✅ | ❌ | ❌ | 🔒* |
| Delete Parent | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Classes** |
| Create Class | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Classes | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit Class | ✅ | ✅ | ❌ | ❌ | ❌ |
| Delete Class | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Subjects** |
| Create Subject | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Subjects | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit Subject | ✅ | ✅ | ❌ | ❌ | ❌ |
| Delete Subject | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Attendance** |
| Create Attendance | ✅ | ✅ | ✅ | ❌ | ❌ |
| View Attendance | ✅ | ✅ | ✅ | ✅ | ✅ |
| Edit Attendance | ✅ | ✅ | ✅ | ❌ | ❌ |
| Delete Attendance | ✅ | ✅ | 🔒† | ❌ | ❌ |
| **Reports** |
| View All Reports | ✅ | ✅ | 🔒 | 🔒 | 🔒 |
| Export Reports | ✅ | ✅ | 🔒 | 🔒 | 🔒 |
| **Settings** |
| System Settings | ✅ | ❌ | ❌ | ❌ | ❌ |
| School Settings | ✅ | ✅ | ❌ | ❌ | ❌ |
| User Settings | ✅ | ✅ | ✅ | ✅ | ✅ |

**Legend**:
- ✅ = Full Access
- ❌ = No Access
- 🔒 = Restricted (with conditions)

**Conditions**:
- `*` = Own profile only
- `**` = Own data + assigned class students
- `***` = Own children only
- `†` = Only own records (within grace period)

## Implementation Details

### RBAC Configuration File

```typescript
// src/lib/permissions.ts

export const ROLE_PERMISSIONS = {
  SUPER_ADMIN: [
    'manage:tenants',
    'manage:users',
    'view:analytics',
    'manage:billing',
    'manage:settings',
    'view:audit_logs',
  ],
  SCHOOL_ADMIN: [
    'manage:students',
    'manage:teachers',
    'manage:parents',
    'manage:classes',
    'manage:subjects',
    'view:attendance',
    'create:attendance',
    'view:reports',
    'manage:school_settings',
    'view:school_analytics',
  ],
  TEACHER: [
    'view:my_classes',
    'view:my_students',
    'create:attendance',
    'edit:my_attendance',
    'view:attendance_reports',
    'edit:my_profile',
  ],
  STUDENT: [
    'view:own_profile',
    'view:own_class',
    'view:own_attendance',
    'view:own_subjects',
    'edit:own_profile',
  ],
  PARENT: [
    'view:child_profile',
    'view:child_class',
    'view:child_attendance',
    'view:child_subjects',
    'edit:own_profile',
  ],
};

export function hasPermission(role: string, permission: string): boolean {
  return ROLE_PERMISSIONS[role]?.includes(permission) ?? false;
}
```