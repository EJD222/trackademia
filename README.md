<a id="readme-top"></a>

<div align="center">

# Trackademia 👩‍🎓👨‍🎓

A mobile app for managing student records, built with .NET MAUI, a PHP API and MySQL.

</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#screenshots">Screenshots</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#collaborators">Collaborators</a></li>
  </ol>
</details>

## About The Project

Trackademia manages student records from a mobile interface. It was our final requirement for the PDC50 course (BSIT, Year 4) at Angeles University Foundation.

* Log in and view a dashboard with student counts per program
* Add, edit, delete and filter students
* View each student's personal information, academic history and attendance records

### Built With

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

| Area | Technology |
| --- | --- |
| App | C#, XAML, .NET 8 MAUI (MVVM) |
| Libraries | CommunityToolkit.Maui, Syncfusion MAUI Charts |
| API | PHP |
| Database | MySQL |

## Screenshots

### LoginPage
<p align="center">
    <img src="Screenshots/1-LoginScreen.png" alt="1-LoginScreen" width="185" height="521">
    <img src="Screenshots/2-LoginScreen.png" alt="2-LoginScreen" width="185" height="521">
</p>

### Dashboard
<p align="center">
    <img src="Screenshots/3-Dashboard.png" alt="3-Dashboard" width="185" height="521">
    <img src="Screenshots/4-Dashboard.png" alt="4-Dashboard" width="185" height="521">
</p>

### Student List with Filter and CRUD
<p align="center">
    <img src="Screenshots/5-StudentList.png" alt="5-StudentList" width="185" height="521">
    <img src="Screenshots/6-AddStudent.png" alt="6-AddStudent" width="185" height="521">
</p>
<p align="center">
    <img src="Screenshots/7-EditStudent.png" alt="7-EditStudent" width="185" height="521">
    <img src="Screenshots/8-UpdatedStudentList.png" alt="8-UpdatedStudentList" width="185" height="521">
</p>

### Student Details (Personal Information, Academic History, and Attendance Records)
<p align="center">
    <img src="Screenshots/9-StudentDetails.png" alt="9-StudentDetails" width="185" height="521">
    <img src="Screenshots/10-PersonalInformation.png" alt="10-PersonalInformation" width="185" height="521">
</p>
<p align="center">
    <img src="Screenshots/11-AcademicHistory.png" alt="11-AcademicHistory" width="185" height="521">
    <img src="Screenshots/12-AddAcademicHistory.png" alt="12-AddAcademicHistory" width="185" height="521">
</p>
<p align="center">
    <img src="Screenshots/13-AddDetailsOnAcademicHistory.png" alt="13-AddDetailsOnAcademicHistory.png" width="185" height="521">
    <img src="Screenshots/14-UpdatedAcademicHistory.png" alt="14-UpdatedAcademicHistory.png" width="185" height="521">
</p>
<p align="center">
    <img src="Screenshots/15-AttendanceRecords.png" alt="15-AttendanceRecords.png" width="185" height="521">
    <img src="Screenshots/16-UpdatedAttendanceRecords.png" alt="16-UpdatedAttendanceRecords.png" width="185" height="521">
</p>

## Getting Started

### Prerequisites

* Visual Studio 2022 with the .NET MAUI workload
* XAMPP, or another PHP and MySQL server

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/EJD222/trackademia.git
   ```
2. Create a MySQL database named `trackademia` and import `Database/trackademia.sql`.
3. Copy `APIs/trackademia` into your web root (`htdocs` in XAMPP).
4. Set your own database username and password in `db.php`.
5. Open `Trackademia.sln` and run the app.

The app calls `http://localhost/trackademia/`, set as `BaseUrl` in `Trackademia/Services/UserService.cs`. An Android emulator reaches your computer at `10.0.2.2`, so change the address there if you run it on Android.

## Project Structure

| Folder | Contents |
| --- | --- |
| `Trackademia/Model`, `View`, `ViewModel` | App code (MVVM) |
| `Trackademia/Services` | Calls to the API |
| `APIs/trackademia` | PHP endpoints |
| `Database` | MySQL schema and data |

## Collaborators

* Joshua Benneth P. Daguio ([@JoshDaguio](https://github.com/JoshDaguio))
* Elmalia Jane S. Diaz ([@EJD222](https://github.com/EJD222))
* Kristine Angeli B. Basilio ([@tinebasilio](https://github.com/tinebasilio))
* Jerico M. Daag ([@jericodaag](https://github.com/jericodaag))

<p align="right">(<a href="#readme-top">back to top</a>)</p>
