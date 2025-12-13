# Patient-ClientPro 🏥

**Patient-ClientPro** is a robust **Appointment Management System** designed to streamline administrative and medical operations within a clinic. Built using **C# Windows Forms (.NET Framework)** and **SQL Server**, this application facilitates communication and data management between Clinic Managers and Doctors through a secure and modern user interface.

## 🚀 Key Features

The system is divided into two main modules based on user roles:

### 1. Manager Module (Admin) 👨‍💼
*   **Authentication:** Secure login for administrative access.
*   **Doctor Management:**
    *   **Add New Doctor:** Register new doctors with full details (Specialization, Working hours, etc.).
    *   **Update/Delete:** Modify doctor profiles or remove them from the system.
    *   **Search:** Advanced search functionality to find doctors easily.
*   **Request Handling:** Review and approve/reject administrative requests sent by doctors (e.g., Leave requests, Resignations).
*   **Reporting:** View lists of staff and their current status.

### 2. Doctor Module 👨‍⚕️
*   **Patient Management:**
    *   **Add New Patient:** Create profiles for new patients with medical history.
    *   **Update/Delete:** Manage patient records securely.
    *   **Search:** Quickly retrieve patient information.
*   **Appointment Tracking:** View and manage daily patient queues and visit times.
*   **Internal Requests:** Send formal requests (holidays, urgent leave) directly to the Manager via the system.

## 🛠 Technologies Used
*   **Language:** C#
*   **Framework:** .NET Framework 4.7 (Windows Forms)
*   **Database:** MS SQL Server 2022
*   **Data Access:** ADO.NET & LINQ
*   **Other:** XML integration, MS Word reporting.
*   **UI/UX:** Custom modern User Interface design.

## 🗄️ Database Architecture
The system uses a relational database designed with **SQL Server**, featuring:
*   **Role-Based Tables:** `LOGINU`, `MANAGER`, `DECTOR`, `PATIENT`.
*   **Operational Tables:** `APPOINTMENTS`, `REQUESTS`.
*   **Relationships:** Implements One-to-One and One-to-Many relationships to ensure data integrity (e.g., Doctors to Requests).

## 📸 Screenshots
*(Here you can upload screenshots of your new UI design)*
![Login Screen](link-to-image)
![Manager Dashboard](link-to-image)

## 🔑 Default Login Credentials (For Testing)
To test the Manager functionalities, you can use the following seeded credentials:
*   **User:** `Mohammad`
*   **Password:** `Bassam`

## ⚙️ How to Run
1.  Clone the repository.
2.  Import the Database script (included in the `Dictionary` folder) to your MS SQL Server.
3.  Update the connection string in `ConnectionSql.cs` (located in the `Data` folder) to match your local server instance.
4.  Build and run the solution via Visual Studio 2019+.

---
**Developed by:** [Your Name/Team Members Names]
**Supervised by:** Dr. Mohammad Muaz Al-Khabaz
**University:** SVU - IPG201
