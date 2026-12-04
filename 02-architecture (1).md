# 02 - Architecture Decisions

**Course:** BU-SEN 209 – Backend Engineering
**Product:** uniScan – Lecture Attendance Management System
**Group:** GROUP 6 DAEMON
**Member:** Ladenika Daraloba 25/1299

This file covers three decisions: the shape of the system, the database and how we plan to host it, and what we will buy (or use ready-made) versus what we will build ourselves. It builds on the layers and components described in our backend architecture document.

Prices and limits in this file were checked on 30 November 2026. They change often, so we will check them again before we sign up for anything.

---

## 1. Shape of the System

**Decision: a single backend application, built in separate modules (a "modular monolith").**

This means uniScan runs as one backend program, not many small services. Inside that program, the code is still split into modules that match our components: Accounts, Courses, Sessions, QR Tokens, Attendance, Reports and Audit Log. The three-tier layering from our architecture document still applies. This decision is about how the backend itself is packaged and deployed.

The same Express application will also serve the web pages students and lecturers use. So there is one project and one deployment, not a separate front end and back end.

### Why we chose it

- **Our team is small.** There are five of us, and microservices would mean setting up and connecting many separate services before any of them does anything useful.
- **Our time is short.** One app means one thing to build, test and deploy.
- **The size of the problem is modest.** One university, with at most a few hundred students scanning at the same time in a big hall. One server can handle that.
- **Consistency matters for attendance.** A scan has to check the session, the enrollment and duplicates, and then save. Doing that inside one app and one database is simpler and safer than passing it between services over a network.
- **Other schools need to install it.** A single app with one database is much easier for another school's ICT staff to set up than a group of services.

### What we considered and didn't pick

| Option | Why not (for now) |
|---|---|
| Microservices | More setup, harder testing, and more things that can fail. It solves scaling problems we don't have yet |
| Serverless functions | Serverless functions on platforms like Vercel can't act as WebSocket servers, which we may want for the live attendance count, and they have short time limits. They are also harder for another school to copy onto its own server |
| Separate front end and back end | Two projects to deploy and connect, which is extra work for a team our size. Our pages are simple, so we don't need it |

### What keeps the door open

Because the code is split into modules with clear boundaries, any module (for example, Reports) could later be moved into its own service if the system grows to many schools. The front end could also be moved to its own host later. We just don't need that in version 1.

---

## 2. Database and Hosting

### 2.1 Database decision

**Decision: PostgreSQL (a relational database).**

| Reason | Explanation |
|---|---|
| The data is connected | Students belong to courses, sessions belong to courses, and attendance records connect a session to a student. A relational database is built for this |
| It blocks duplicate scans | We can add a rule that the same student can't be saved twice for the same session. The database refuses the second one, even if two requests arrive at the same moment |
| Records stay consistent | Transactions make sure a scan is either fully saved or not saved at all |
| Reports are easy | Attendance percentages and course reports are queries over related tables, which SQL does well |
| It is free and runs almost anywhere | A school can run it on its own server or use it from a cloud provider, with no license cost |
| Good support with Node.js | There are well-used libraries for connecting to it |

**Why not MongoDB or another document database?** Our data has clear relationships, and the duplicate-scan rule is easier to guarantee in a relational database. We would lose those protections for little benefit.

### 2.2 Hosting plan

**Decision: Railway for the app, Supabase for the PostgreSQL database, and Resend for email later.**

| Part | Provider | Plan for the pilot | Cost |
|---|---|---|---|
| Backend app (Express, also serves the web pages) | Railway | Hobby plan | About $5 per month (it includes $5 of usage) |
| Database | Supabase (used only as PostgreSQL) | Free plan | $0 |
| Email (not in version 1) | Resend | Free plan | $0 |
| Front end host | Not needed | The Express app serves the pages | $0 |

**Why Railway for the app.** It runs a normal always-on Node.js server, which is what an Express app is. Its free plan only gives $1 of usage a month and services sleep when idle, and a sleeping server is a problem when a whole class scans at the same moment. The Hobby plan keeps the app awake and lets us choose a region and use a custom domain. We will pick the region closest to Nigeria that is offered.

**Why Supabase for the database.** Underneath, it is standard PostgreSQL, so it matches our database decision. We will use it only as a database and keep our own login system in Express. The free plan gives 500 MB per project, which is plenty for attendance records, and costs nothing.

**Why Resend later.** It is simple to use from Node.js and the free plan is enough for small amounts of email. It is not part of version 1 because email alerts are out of scope for now (see the PRD).

### 2.3 Known limits of these choices

| Limit | What it means for us | What we will do |
|---|---|---|
| Supabase free projects pause after one week of inactivity | If nobody uses uniScan for a week (a break or exam period), the database goes offline until someone restores it from the dashboard. The data is kept | Check the database before each pilot class, and note this as a risk. If the pilot grows, upgrade or move the database to Railway's own PostgreSQL |
| Supabase free plan has no automatic backups | Attendance records could be lost if something goes wrong | Take a manual backup regularly (a database dump), test restoring it once, and consider the Supabase Pro plan (about $25 per month, daily backups) if the pilot goes well |
| Railway and Supabase bill in US dollars | We need a payment card that works for dollar payments | Confirm which team member has one before the pilot |
| Railway's free plan sleeps idle apps | Not suitable for scanning in class | We use the Hobby plan instead |
| Resend is email only, not SMS | SMS alerts would need a different service | Treat SMS as a later question |
| Resend free plan is limited to 100 emails a day | An alert sent to a large class could go over the limit and stop sending | Keep emails to important cases, or move to a paid plan if we need more |
| Resend needs a verified domain we own | We can't send from a Babcock address | We would need a domain of our own, so another reason this stays out of version 1 |

### 2.4 Stage 2: adoption by Babcock or another school

We will package the app with Docker so that a school can run it on its own server, or on any cloud service, without rebuilding it. Because the database is standard PostgreSQL, a school can also run its own database instead of using Supabase. This is what lets other schools adopt uniScan.

### 2.5 Hosting questions we still need answered

- Does Babcock's ICT unit allow a system like this on the school's own servers, or would it need to be hosted elsewhere?
- Does student data (names, matric numbers, location) have to stay on the school's servers? We will keep to the Nigeria Data Protection Act either way.
- How good is the network in the lecture halls? This affects how small we need to keep requests.

---

## 3. What to Buy and What to Build

**Rule we are using:** build the parts that are specific to uniScan and give us our value. Use existing tools for general problems that are already solved well, especially security.

### 3.1 What we will build ourselves

| Part | Why build |
|---|---|
| Rotating QR token logic and scan checks | This is the heart of uniScan and how we stop proxy attendance. Nothing off the shelf matches our exact rules |
| Attendance sessions and duplicate prevention | Specific to how lectures work at Babcock |
| Course and enrollment management | Simple, and tied to our own data |
| Reports and CSV export | Simple to build, and the format needs to match what lecturers and departments need |
| Audit log | Specific to our corrections and device-change rules |
| The web interface for students and lecturers | It has to be simple and fast on phones |

### 3.2 What we will use ready-made

| Part | What we use | Why not build it |
|---|---|---|
| App hosting | Railway (Hobby plan) | Cheaper and faster than buying and running our own server |
| Database | PostgreSQL on Supabase (free plan) | Free, well tested, and managed for us |
| Email (later) | Resend | Sending email reliably is hard to do ourselves |
| Password hashing | An established library (e.g. bcrypt) | Writing our own security code is risky and easy to get wrong |
| Login tokens | An established JWT library | Same reason |
| QR code generation and scanning | Open-source libraries | Already solved, and works in the browser |
| HTTPS | The hosting platform's built-in HTTPS | Free and set up for us. Needed because phone browsers only allow camera and location on secure connections |
| Packaging | Docker | Free and standard |
| Testing and version control | Jest and GitHub | Free and we already use GitHub |

### 3.3 What we are deliberately not buying

| Option | Why not |
|---|---|
| Vercel | Its serverless functions don't suit a long-running Express server or live updates, and its free plan is limited to non-commercial personal use, which could be a problem if a school adopts uniScan. Our pages are simple, so Express can serve them |
| Fingerprint or face-recognition hardware | Expensive, causes queues at the door, and our QR approach already works with phones students own |
| Paid attendance software | Doesn't give us the school-specific rules we want, and defeats the purpose of building our own |
| Our own physical server | Too costly and unnecessary for a pilot |

### 3.4 Things we may buy or add later

- Supabase Pro (about $25 per month) for daily backups and no pausing
- A Resend paid plan if we send more than 100 emails a day
- A domain name of our own, to send email and to have a proper web address
- SMS alerts through a separate messaging service
- Integration with Babcock's student portal, if the school agrees

---

## 4. Summary

| Decision | Choice | Main reason |
|---|---|---|
| Shape of system | Single backend app with separate modules, also serving the web pages | Small team, short time, easy for other schools to install |
| Database | PostgreSQL on Supabase | Connected data, the database can block duplicate scans, and the free plan is enough for a pilot |
| App hosting | Railway, Hobby plan | Always-on Node.js server for about $5 per month |
| Email | Resend, added later | Not needed in version 1 |
| Not used | Vercel | Doesn't suit a long-running Express server, and its free plan is for personal use only |
| Build | QR logic, sessions, attendance, reports, audit log, interface | Specific to our problem |
| Use ready-made | Security libraries, QR libraries, HTTPS, database, hosting | Already solved, and safer than building them ourselves |
| Biggest risks | Supabase pause after a week idle, no free backups, dollar billing | We have a plan for each (section 2.3) |
