# P.K Coaching
### Learn Today. Lead Tomorrow.

**P.K Coaching** is a fullstack Learning Management System (LMS) designed to make quality education accessible through an online learning platform. Students can explore courses across multiple categories, enroll in courses, watch lessons and track their learning progress. Instructors can create and manage courses, while administrators control users, course approvals and platform operations.

> **Capstone Project:** ProDesk Sprint 13 – Phase 4: Advanced Integration  
> **Project Track:** Fullstack Development  
> **Project Type:** Enterprise Learning Management System  
> **Initial Course Model:** Free courses  
> **Future Business Model:** Free and paid courses

---

## 1. Project Overview

P.K Coaching aims to provide a centralized online education platform for students, instructors and administrators.

The platform will support multiple learning categories, including:

- Programming and Information Technology
- Data Science and Artificial Intelligence
- Business and Finance
- School and College Education
- English and Communication Skills
- Design and Creativity
- Career Development and Interview Preparation

The initial version will focus on free course enrollment and learning. Paid courses and payment gateway integration may be introduced as future enhancements.

## 2. Problem Statement

Students often need to visit multiple websites to find courses, learning resources and structured educational content.

Instructors also need a centralized system to publish courses and manage their learning materials.

P.K Coaching addresses these challenges by providing a single platform where students can discover and complete courses, instructors can manage educational content, and administrators can supervise platform operations.

## 3. Project Objectives

1. Build a responsive and user-friendly online learning platform.
2. Provide secure authentication and role-based access.
3. Allow students to discover and enroll in courses.
4. Enable instructors to create and manage courses and lessons.
5. Provide video-based learning and progress tracking.
6. Allow administrators to review and approve courses.
7. Generate course completion certificates.
8. Design the architecture to support future paid courses.

## 4. Designated Development Track

**Fullstack Developer**

The project will include both frontend and backend development, database integration, authentication, API development, testing and deployment.

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js with Vite |
| Styling | Tailwind CSS |
| UI Components | Shadcn UI |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB Atlas |
| ODM | Mongoose |
| Authentication | JWT |
| Password Security | bcrypt |
| Video Lessons | Embedded YouTube videos |
| Charts | Recharts |
| API Testing | Postman |
| Version Control | Git and GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| UI/UX Design | Figma |
| Architecture Diagrams | Draw.io |

## 6. User Roles and Permissions

### 6.1 Student

Students will be able to:

- Register and log in securely.
- Explore published courses.
- Search and filter courses by category and level.
- View course descriptions and instructor information.
- Enroll in free courses.
- Watch course video lessons.
- Access available learning resources.
- Track lesson completion and course progress.
- Continue learning from the last completed lesson.
- View completed courses.
- Access earned certificates.
- Manage their profile.

### 6.2 Instructor

Instructors will be able to:

- Register and log in.
- Access an instructor dashboard.
- Create new courses.
- Edit course details.
- Upload course thumbnails.
- Add course sections and lessons.
- Add video links and PDF learning resources.
- Submit courses for administrator approval.
- View their published courses.
- View enrolled students and course statistics.

### 6.3 Administrator

Administrators will be able to:

- Access the admin dashboard.
- Manage students and instructors.
- View all platform courses.
- Approve or reject submitted courses.
- Edit or soft-delete courses.
- Manage course categories.
- View enrollment statistics.
- Manage reported content.
- Monitor overall platform activity.

## 7. Core Features – Prioritized Development Scope

### P0 – Essential MVP Features

1. User registration and login.
2. Secure password hashing.
3. Role-based access control.
4. Student, instructor and admin dashboards.
5. Course creation and management.
6. Course catalog and category browsing.
7. Course search and filtering.
8. Course details page.
9. Free course enrollment.
10. Video lesson player.
11. Lesson completion tracking.
12. Student learning progress.

### P1 – Advanced Features

1. Instructor course submission workflow.
2. Admin course approval and rejection.
3. PDF learning resources.
4. Student profile management.
5. Course completion certificates.
6. Dashboard analytics.
7. Mobile-responsive layouts.
8. Course and user management controls.

### P2 – Future Enhancements

1. Paid course enrollment.
2. Razorpay or Stripe payment integration.
3. Course ratings and reviews.
4. Course quizzes and assessments.
5. Email notifications.
6. AI-powered course recommendations.
7. Advanced learning analytics.

**Scope Control:** P2 features will not block the initial MVP or Sprint 17 deployment.

## 8. Main Application Modules

| Module | Description |
|---|---|
| Authentication | Registration, login and authorization |
| Home Page | Platform introduction and featured courses |
| Course Catalog | Search, categories and course discovery |
| Course Details | Course information and enrollment |
| Student Dashboard | Enrolled courses and progress |
| Learning Interface | Video lessons and learning resources |
| Instructor Portal | Course and lesson management |
| Admin Dashboard | User, course and platform management |
| Certificates | Course completion certificates |

## 9. Database Architecture

The initial application will use five primary MongoDB collections.

### 9.1 Users

Stores student, instructor and administrator information.

Fields:
- `_id`
- `name`
- `email`
- `passwordHash`
- `role`
- `profileImage`
- `createdAt`
- `updatedAt`

### 9.2 Courses

Stores course information and publishing status.

Fields:
- `_id`
- `title`
- `description`
- `category`
- `level`
- `thumbnail`
- `instructorId`
- `status` (draft, pending, published, rejected, archived)
- `createdAt`
- `updatedAt`

### 9.3 Lessons

Stores course sections and learning content.

Fields:
- `_id`
- `courseId`
- `title`
- `description`
- `videoUrl`
- `resourceUrl`
- `order`
- `duration`
- `createdAt`

### 9.4 Enrollments

Stores student enrollments and learning progress.

Fields:
- `_id`
- `studentId`
- `courseId`
- `completedLessonIds`
- `progress`
- `enrolledAt`
- `updatedAt`

A unique student-course combination will prevent duplicate enrollment.

### 9.5 Certificates

Stores course completion certificate records.

Fields:
- `_id`
- `studentId`
- `courseId`
- `certificateCode`
- `issuedAt`

A unique certificate code will identify each issued certificate.

### Database Relationships

- One instructor can create multiple courses.
- One course can contain multiple lessons.
- One student can enroll in multiple courses.
- One course can have multiple student enrollments.
- A student can earn certificates for completed courses.

References between collections will use MongoDB ObjectIds.

## 10. Planned REST API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Get current user profile |

### Courses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/courses` | Get published courses |
| GET | `/api/courses/:id` | Get course details |
| POST | `/api/courses` | Create a course |
| PUT | `/api/courses/:id` | Update a course |
| DELETE | `/api/courses/:id` | Soft-delete or archive a course |
| PATCH | `/api/courses/:id/status` | Update course approval status |

### Lessons

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/courses/:id/lessons` | Get course lessons |
| POST | `/api/courses/:id/lessons` | Add a lesson |
| PUT | `/api/lessons/:id` | Update a lesson |
| DELETE | `/api/lessons/:id` | Delete a lesson |

### Student Learning

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/courses/:id/enroll` | Enroll in a course |
| GET | `/api/my-learning` | Get enrolled courses |
| PATCH | `/api/lessons/:id/progress` | Update lesson progress |
| GET | `/api/certificates` | Get earned certificates |

### Instructor

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/instructor/courses` | Get instructor courses |
| GET | `/api/instructor/dashboard` | Instructor statistics |

### Administration

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/dashboard` | Admin statistics |
| GET | `/api/admin/users` | Manage platform users |
| GET | `/api/admin/courses` | Review all courses |
| PATCH | `/api/admin/courses/:id/status` | Approve or reject a course |

All protected endpoints will enforce authentication and role-based authorization.

## 11. UI/UX Design Requirements

The application will use a clean, modern and responsive design.

### Planned Core Viewports

1. **Authentication Screen**
   - Login and registration.
   - Clear form validation.
   - Responsive layout.

2. **Student Dashboard**
   - Sidebar navigation.
   - Welcome section.
   - Enrolled course cards.
   - Learning progress.
   - Recommended courses.

3. **Course Learning Screen**
   - Embedded video player.
   - Lesson navigation.
   - Course content.
   - Progress indicator.
   - Previous and next lesson controls.

Additional designs will include the home page, course catalog, instructor portal and admin dashboard.

### Responsive Design

The platform will support:
- Desktop screens.
- Laptop screens.
- Tablets.
- Mobile phones.

### Figma Design

**Figma Project Link:** `ADD_PUBLIC_FIGMA_LINK_HERE`

The public Figma link will be added after the wireframes are completed.

## 12. System Architecture

The application will follow a client-server architecture.

1. Users interact with the React frontend.
2. The frontend communicates with the Express backend through REST APIs.
3. The backend validates requests and checks user permissions.
4. Mongoose handles database operations.
5. MongoDB Atlas stores application data.
6. Video lessons are delivered through embedded external video links.

### Architecture Diagram

**ERD / Architecture Diagram:** `docs/architecture/erd.png`

The exported Draw.io diagram will be added to this location and embedded below.

![P.K Coaching Database Architecture](docs/architecture/erd.png)

## 13. Security Requirements

- Passwords must be hashed using bcrypt.
- JWT authentication will protect private routes.
- Role-based authorization will restrict access to sensitive operations.
- Input validation will be implemented on frontend and backend.
- Secrets and credentials must be stored in environment variables.
- MongoDB access must use secure connection settings.
- Students must only access their own enrollment and progress records.
- Instructors must only manage their authorized courses.
- Administrators will have restricted administrative access.
- Uploaded files and external resources must be validated.

Only sample or authorized educational content will be used during development.

## 14. Non-Functional Requirements

### Performance
- Efficient API responses.
- Pagination for course listings.
- Optimized images.
- Appropriate database indexes.

### Reliability
- Consistent error handling.
- Input validation.
- Duplicate enrollment prevention.
- Safe database operations.

### Usability
- Clear navigation.
- Consistent visual design.
- Responsive layouts.
- Accessible forms and controls.

### Scalability
- Modular frontend components.
- Separated backend routes, controllers and models.
- Extensible database relationships.
- Future support for paid courses.

## 15. Five-Week Development Roadmap

| Sprint | Deliverables |
|---|---|
| Sprint 13 | PRD, GitHub repository, Figma wireframes, ERD and Prompts.md |
| Sprint 14 | Project setup, authentication, role management and course catalog |
| Sprint 15 | Instructor portal, lessons, enrollment and learning progress |
| Sprint 16 | Admin approval, certificates, analytics and UI improvements |
| Sprint 17 | Testing, bug fixes, deployment and final demonstration |

## 16. Out of Scope for Initial Release

The following features will not be included in the first release:

- Live video conferencing.
- Real-time virtual classrooms.
- Payment gateway integration.
- Native Android or iOS applications.
- Advanced AI tutoring.
- Complex online examination and proctoring.

These may be considered for future versions.

## 17. Deployment Plan

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| Source Code | GitHub |

Production environment variables will be configured separately and sensitive credentials will never be committed to GitHub.

## 18. Project Success Criteria

The initial release will be considered successful when:

1. Students can register and log in.
2. Instructors can create and submit courses.
3. Administrators can approve or reject courses.
4. Students can browse published courses.
5. Students can enroll in free courses.
6. Students can watch lessons and track progress.
7. Certificates can be issued after successful course completion.
8. Role-based permissions work correctly.
9. The application works on desktop and mobile.
10. The frontend and backend are successfully deployed.

## 19. AI Usage Documentation

AI-assisted architectural planning and development queries will be documented in:

**[`Prompts.md`](Prompts.md)**

The document will contain the prompts used for product planning, database design, architecture decisions, UI/UX planning and technical research.

---

## 20. Project Information

**Project Name:** P.K Coaching  
**Project Type:** Learning Management System (LMS)  
**Development Track:** Fullstack  
**Program:** ProDesk – Sprint 13 Capstone  
**Initial Access Model:** Free courses  
**Future Expansion:** Paid courses and additional learning services  
**Repository:** `prodesk-capstone-PK-Coaching`

---

*P.K Coaching – Learn Today. Lead Tomorrow.*