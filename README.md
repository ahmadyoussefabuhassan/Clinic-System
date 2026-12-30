# Patient-ClientPro — Clinic Management System

A Windows desktop application for managing clinic administration and appointment workflows. It is built with C# Windows Forms, .NET Framework, and Microsoft SQL Server.

## Features
### Manager Module
- Administrative sign-in.
- Add, update, search, and remove doctor records.
- Review and approve or reject requests submitted by doctors.
- View staff information and status.

### Doctor Module
- Add, update, search, and manage patient records.
- Track appointments and daily patient queues.
- Submit internal requests such as leave requests to the manager.

## Technology Stack
- **Language:** C#
- **UI:** Windows Forms
- **Framework:** .NET Framework 4.7
- **Database:** Microsoft SQL Server
- **Data access:** ADO.NET and LINQ
- **Additional integrations:** XML and Microsoft Word reporting

## Database Overview
The documented relational database includes login, manager, doctor, patient, appointment, and request records.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/Clinic-System.git
   ```
2. Import the database script from the `Dictionary` folder into SQL Server.
3. Update the connection string in `Data/ConnectionSql.cs` for your local SQL Server instance.
4. Open the solution in Visual Studio 2019 or later.
5. Build and run the application.

## Security and Screenshots
- Test login values have been removed from this public README. Do not publish real credentials. If any previously documented password is still active, rotate it; the previous value may remain in Git history.
- Add screenshots to this README when sanitized application images are available; no broken placeholder images are included.

---
Author: Ahmad Youssef Abu Hassan.
