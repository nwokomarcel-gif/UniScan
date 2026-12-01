# Backend Architecture and Technology Selection

**Course:** BU-SEN 209 – Backend Engineering
**Assignment:** Second Assignment – Architectural Layers and Steps
**Product:** uniScan – Lecture Attendance Management System
**Group:** GROUP 6 DAEMON
**Members:** MEMBER 1- Nelson Jeremiah 25/1387
**Institution:** Babcock University

## 1. Introduction

uniScan is a Lecture Attendance Management System that our group plans to develop to make taking attendance easier for both students and lecturers at Babcock University.

Currently, attendance is sometimes taken manually through paper sheets, roll calls, or fingerprint machines. These methods can take time, and they do not always make it easy to keep accurate records. Paper sheets also make it easy for a student to sign for a friend who is not in class.

Our proposed system will use QR codes to allow students to mark their attendance by scanning a code displayed by their lecturer. Lecturers will also be able to start attendance sessions, monitor the number of students present, and generate attendance reports.

For this to work properly, we need a backend that can handle users, process attendance requests, check QR codes, and store attendance records. The backend also has to make it hard for one student to mark attendance for another, since that is the main weakness of paper attendance.

This document explains the architecture we have chosen, the components that will make up the backend, how the QR checking works, and the technologies we plan to use.

## 2. Architectural Approach

For uniScan, we propose using a **Three-Tier Architecture**.

We chose it because it separates the system into three parts, each with its own responsibility. This makes the system easier for our group to develop, test and maintain, and it means one part can be changed later (for example, the database) without rewriting the others.

```
  Student / Lecturer phone or laptop
              |
              |  HTTPS, JSON requests
              v
  +---------------------------------+
  |  PRESENTATION LAYER             |
  |  Web app (works on phones)      |
  +---------------------------------+
              |
              |  REST API
              v
  +---------------------------------+
  |  APPLICATION LAYER              |
  |  Node.js + Express              |
  |  Accounts | Courses | Sessions  |
  |  QR Tokens | Attendance         |
  |  Reports | Audit Log            |
  +---------------------------------+
              |
              v
  +---------------------------------+
  |  DATA LAYER                     |
  |  Database                       |
  +---------------------------------+
```

### 2.1 Presentation Layer

This is the part of the system that users interact with directly. We plan to build it as a web app that works well on phones, so students can open it from a link in their browser without installing anything. It will use the phone's camera through the browser to scan QR codes.

Its functions include:

- Letting students and lecturers log into their accounts.
- Letting lecturers start attendance sessions.
- Displaying the QR code for students to scan.
- Letting students scan and see their own attendance records.
- Showing attendance information and reports to lecturers.

It talks to the backend through a REST API, sending and receiving data in JSON.

### 2.2 Application Layer

This is the main backend part of the system. It handles requests from the presentation layer and makes sure the correct rules are followed.

For example, when a student scans a QR code, this layer checks whether the code is valid, whether the student is registered for the course, and whether the student has already marked attendance for that session.

This is the layer where we plan to use Node.js and Express.js. Its components are described in section 4.

### 2.3 Data Layer

The data layer stores and retrieves the information used by the system, including:

- Student and lecturer details.
- Course information and enrollments.
- Attendance sessions and attendance records.
- Registered devices.
- Records of changes made by lecturers.

One rule we want from the data layer, whichever database is chosen, is that the same student cannot be saved twice for the same session. Enforcing this in the database itself protects us even if two scan requests arrive at the same moment.

The final choice of database and hosting will be discussed separately with the team member handling that part of the assignment.

## 3. How the Backend Will Work

Whenever a student or lecturer uses the system, the backend follows these steps:

1. A user performs an action on the system.
2. The request is sent to the backend.
3. The backend checks that the user is logged in and has permission for that action.
4. The system checks that the information provided is correct.
5. The appropriate backend component handles the request.
6. If needed, the backend communicates with the database to save or retrieve information.
7. A response is sent back to the user's device.

### Example: How Student Attendance Will Be Recorded

1. The lecturer starts an attendance session and displays a QR code.
2. The student logs in and scans the QR code.
3. The backend receives the request.
4. The system checks that the QR code is still valid and has not expired.
5. It checks that the student is enrolled in the course.
6. It checks that the student has not already marked attendance for that session.
7. If everything is correct, the attendance is saved.
8. The student receives a confirmation.

If any check fails, the request is rejected and the student sees a clear message (for example, "Code expired" or "You are not registered for this course").

## 4. Backend Components

| Component | What it does |
|---|---|
| **Accounts** (login, roles, users) | Registers and logs in students and lecturers; stores matric numbers and staff IDs; stores passwords safely hashed; separates roles so students can't use lecturer-only features; links each account to a registered device |
| **Course Management** | Creates courses, assigns lecturers, enrolls students, and checks whether a student belongs to a course |
| **Attendance Sessions** | Lets a lecturer start and close a session; only allows scans while a session is active |
| **QR Token Service** | Generates QR codes that change every few seconds and checks that a scanned code is valid, unexpired and belongs to the right session (see section 5) |
| **Attendance Management** | Saves successful scans; blocks duplicates; lets lecturers correct records when needed |
| **Reporting** | Shows records per student, course and session; calculates attendance percentages; exports CSV files |
| **Audit Logging** | Records manual corrections, important lecturer changes, and device changes, so records can't be quietly edited and suspicious activity can be traced |

## 5. How the QR Code and Anti-Proxy Checks Work

The biggest risk to the system is a student scanning for someone who is not in class. A fixed QR code would be easy to cheat with, because a photo of it could be sent to a friend outside the hall. So the code has to change quickly.

**How the rotating code works:**

1. When a session starts, the server creates a token containing the session ID and an expiry time about 20 seconds away, and signs it with a secret key.
2. The lecturer's screen asks for a new token every 20 seconds and shows it as a QR code.
3. When a student scans, the server checks the signature and the expiry time. Because the token is signed, the server does not need to store every token it creates.

**Checks done on every scan:**

| Check | Why it matters |
|---|---|
| Token signature and expiry | A photo of the code stops working within seconds |
| Session is still open | Late scans after the lecturer closes the session are rejected |
| Student is logged in and enrolled in the course | Each scan is tied to a real student account |
| Student has not already been marked | No duplicate records |
| Device matches the one linked to the account | One phone can't be used to log in as several students |
| Location is near the venue | Used only as a warning flag for the lecturer, because GPS indoors is not reliable |

Manual corrections by lecturers and device changes are written to the audit log.

We accept that no system can fully stop two friends who swap phones on purpose. The goal is to make cheating harder, and easier to notice, than signing a paper sheet.

## 6. Technology Selection

For the backend, our group has chosen JavaScript, Node.js and Express.js.

| Technology | Role | Why we chose it for uniScan |
|---|---|---|
| **JavaScript** | Programming language | The same language is used for the backend and for the web app students open on their phones. With a small team and a short timeline, this means everyone can work on any part |
| **Node.js** | Server runtime | It handles many requests at the same time without waiting for each one to finish. This matters because a whole class may scan within a minute or two. It also has many ready-made packages for things like QR codes and login tokens |
| **Express.js** | Web framework | Makes it easier to organize API routes and use middleware for checking login and permissions. It has good documentation and a large community, which helps when we get stuck |
| **REST API with JSON** | Communication between layers | Simple to build and test, and works with any front end |
| **Password hashing (bcrypt)** | Account security | Passwords are never stored in plain text |
| **Token-based login (JWT)** | Keeping users logged in | The server doesn't have to keep a list of logged-in users in memory |
| **HTTPS** | Secure connection | Protects login details, and browsers only allow camera and location access on secure connections, so we need it anyway |

**Why not other options?** Languages like Python (Django) or Java (Spring Boot) could also do this. We chose Node.js mainly because it lets the team use one language across the whole project and learn faster, which suits a student project that other schools may want to adopt later.

## 7. How the Architecture Will Help the System

- **Easy to maintain:** Since the system is divided into layers, changing one part should not unnecessarily affect the others.
- **Better organization:** Each component has its own responsibility, so team members can work on different parts without confusion.
- **Security:** The backend checks identity and permissions before any action, and the rotating code, device check and audit log work together against cheating.
- **Handling many users:** Node.js handles many simultaneous requests, which helps when many students scan at once.
- **Future improvements:** Features like SMS notifications, school portal integration, and administrative dashboards can be added later. Other schools can adopt the system because the layers can be moved or replaced separately.

## 8. Build Order

1. Design the database tables.
2. Build accounts, login and roles.
3. Build courses and enrollment.
4. Build sessions and the QR token service.
5. Build scan checking and attendance saving, then test every way a scan can fail.
6. Add device linking, the location flag and the audit log.
7. Add the live count, reports and CSV export.
8. Build the web app for students and lecturers.
9. Deploy with HTTPS and test in one real class.
10. Try to cheat the system ourselves and record what it catches.

## 9. Conclusion

In conclusion, our group has proposed a three-tier architecture for the uniScan Lecture Attendance Management System.

The architecture separates the system into the presentation layer, application layer, and data layer. This helps us organize the parts of the system and makes development easier. The rotating QR code and the checks on each scan address the main weakness of manual attendance.

We have chosen JavaScript and Node.js for backend development, with Express.js as our framework, because they let a small team build quickly and handle many students scanning at the same time.

We believe this architecture and these technologies provide a good foundation for a system that makes lecture attendance easier to record, manage and monitor at Babcock University.
