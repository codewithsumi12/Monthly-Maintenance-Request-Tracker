# Monthly-Maintenance-Request-Tracker
✅ Project Title

Monthly Maintenance Request Tracker

📌 Project Description

The Monthly Maintenance Request Tracker is a digital platform to streamline reporting, assigning, and tracking of maintenance-related issues. Users can raise requests (with text, images, or documents), and admins can assign them to technicians, track status, and generate monthly summary reports. This system improves transparency, accountability, and efficiency in maintenance workflows.

🎯 Project Objectives

Easy request submission for users.

Centralized system for admins to track all requests.

Status updates & notifications for transparency.

Auto-generated monthly reports for decision-making.

Reduce delays and improve communication.

👤 User Roles
1. User (Employee/Resident/Student etc.)

Submit maintenance request (with description + optional image).

Track status of submitted requests (Pending, In Progress, Completed).

Get notifications when status changes.

2. Admin / Manager

View all requests in a dashboard.

Assign requests to technicians/maintenance staff.

Update status (Pending → In Progress → Completed).

Generate monthly reports (Excel/PDF/Charts).

3. Technician (Optional Role)

View assigned tasks.

Update progress & mark task completed.

🏗️ Core Features
🔹 Frontend (User-facing)

Login/Signup (User Authentication).

Form to submit new request.

Upload image/video of issue.

Dashboard to view request status.

Notifications (email/SMS/alerts).

🔹 Admin Panel

Dashboard with statistics (Total Requests, Pending, Completed).

Request List with filters (By Date, By Status, By User).

Assign request to technician.

Status update panel.

Monthly Reports (Auto-generated, downloadable as PDF/Excel).

🔹 Reports & Analytics

Monthly summary:

No. of requests submitted.

No. of requests resolved.

Average resolution time.

Graphs/Charts for trends.

📂 Database Design (Example – SQL/Firestore)

Tables/Collections:

Users (user_id, name, email, role, password)

Requests (request_id, user_id, title, description, image_url, status, assigned_to, created_at, updated_at)

Technicians (tech_id, name, skills, contact)

Reports (report_id, month, total_requests, resolved_requests, avg_time, generated_on)

⚙️ Tech Stack Suggestions

(Choose based on comfort level)

Option 1 – Web App

Frontend: React / Angular / Vue

Backend: Node.js (Express) / Django / Flask

Database: MySQL / PostgreSQL / MongoDB

Authentication: JWT / Firebase Auth

Option 2 – Mobile App

Frontend: React Native / Flutter

Backend: Firebase / Node.js

Database: Firebase Firestore / SQLite

Option 3 – Simple Prototype

Use Google Forms + Google Sheets + Apps Script to auto-generate reports.

🚫 Kya Nahi Hona Chahiye (Avoid)

Complicated UI (users ko simple aur clean UI chahiye).

Unnecessary features (chat system, payment integration – yeh avoid karo).

Manual report making (automation hona chahiye).

Security ignore mat karo (user data safe rehna chahiye).

📊 Example Dashboard (Admin)

Cards: Total Requests | Pending | Completed | Avg Resolution Time.

Table: List of requests with filters.

Charts: Bar/Line chart for monthly analysis.
