# Ex08 CAMU Schedule using Bootstrap
## Date:18/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">

    <style>
        body {
            background-color: #f4f7fc;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #212529;
        }

        .page-header {
            background: linear-gradient(135deg, #0d6efd, #6610f2);
            color: white;
            padding: 35px 15px;
            border-radius: 12px;
        }

        .section-title {
            color: #0d6efd;
            font-weight: bold;
        }

        .table th, .table td {
            vertical-align: middle;
            font-size: 13px;
        }

        .lunch {
            background-color: #ffc107 !important;
            font-weight: bold;
        }

        .free-slot {
            background-color: #d1e7dd !important;
        }

        footer {
            background-color: #212529;
            color: white;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-dark">
    <div class="container">
        <a class="navbar-brand fw-bold" href="#">
            Student Timetable
        </a>

        <button class="navbar-toggler" type="button"
        data-bs-toggle="collapse" data-bs-target="#navbarMenu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarMenu">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link" href="#home">Home</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#timetable">Timetable</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#subjects">Subjects</a>
                </li>
            </ul>
        </div>
    </div>
</nav>

<!-- Main Content -->
<div class="container my-4" id="home">

    <!-- Header -->
    <div class="page-header text-center mb-4">

        <h2 class="fw-bold">SLOT TIME TABLE</h2>

        <h5>STUDENT NAME - ROLL NO.</h5>

        <p class="mb-0">Academic Weekly Schedule</p>

    </div>

    <!-- Timetable -->
    <section id="timetable" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Weekly Timetable
        </h3>

        <div class="card shadow-sm">
            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered
                    table-striped table-hover text-center">

                        <thead class="table-primary">
                            <tr>
                                <th>Days</th>
                                <th>8:00-9:30</th>
                                <th>9:45-11:15</th>
                                <th>12-1</th>
                                <th>1:15-2:45</th>
                                <th>3:00-4:30</th>
                            </tr>
                        </thead>

                        <tbody>

                            <!-- Monday -->
                            <tr>
                                <th>Monday</th>
                                <td>
                                    Python Programming<br>
                                    <b>Abijith</b>
                                </td>
                                <td>
                                    BEEE<br>
                                    <b>Muthuvel</b>
                                </td>
                                <td class="lunch">LUNCH</td>
                                <td>
                                    Fundamentals of Web App<br>
                                    <b>Kishoth Kumar</b>
                                </td>
                                <td>
                                    Engineering Design and Modelling<br>
                                    <b>Bhavesh</b>
                                </td>
                            </tr>

                            <!-- Tuesday -->
                            <tr>
                                <th>Tuesday</th>
                                <td>
                                    Python Programming<br>
                                    <b>Abijith</b>
                                </td>
                                <td>
                                    Career Development Skill<br>
                                    <b>Nimisha John</b>
                                </td>
                                <td class="lunch">LUNCH</td>
                                <td>
                                    Engineering Mechanics and
                                    Product Development<br>
                                    <b>Bhavesh</b>
                                </td>
                                <td>
                                    Communicative English<br>
                                    <b>Nimisha John</b>
                                </td>
                            </tr>

                            <!-- Wednesday -->
                            <tr>
                                <th>Wednesday</th>
                                <td>
                                    Python Programming<br>
                                    <b>Abijith</b>
                                </td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="lunch">LUNCH</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td>
                                    Engineering Mechanics and
                                    Product Development<br>
                                    <b>Bhavesh</b>
                                </td>
                            </tr>

                            <!-- Thursday -->
                            <tr>
                                <th>Thursday</th>
                                <td class="free-slot">FREE SLOT</td>
                                <td>
                                    Fundamentals of Web
                                    Application Development<br>
                                    <b>Kishoth Kumar</b>
                                </td>
                                <td class="lunch">LUNCH</td>
                                <td>
                                    Communicative English<br>
                                    <b>Nimisha John</b>
                                </td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <!-- Friday -->
                            <tr>
                                <th>Friday</th>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="lunch">LUNCH</td>
                                <td>
                                    Fundamentals of Web
                                    Application Development<br>
                                    <b>Kishoth Kumar</b>
                                </td>
                                <td>
                                    Engineering Design and
                                    Modelling<br>
                                    <b>Bhavesh</b>
                                </td>
                            </tr>

                        </tbody>
                    </table>

                </div>
            </div>
        </div>
    </section>

    <!-- Subject Details -->
    <section id="subjects" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Subject Details
        </h3>

        <div class="card shadow-sm">
            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered
                    table-hover text-center">

                        <thead class="table-dark">
                            <tr>
                                <th>S.NO</th>
                                <th>SUBJECT NAME</th>
                                <th>FACULTY NAME</th>
                            </tr>
                        </thead>

                        <tbody>
                            <tr>
                                <th>1</th>
                                <td>Python Programming</td>
                                <td>Abijith</td>
                            </tr>

                            <tr>
                                <th>2</th>
                                <td>BEEE</td>
                                <td>Muthuvel</td>
                            </tr>

                            <tr>
                                <th>3</th>
                                <td>Career Development Skill</td>
                                <td>Nimisha John</td>
                            </tr>

                            <tr>
                                <th>4</th>
                                <td>Fundamentals of Web Application Development</td>
                                <td>Kishoth Kumar</td>
                            </tr>

                            <tr>
                                <th>5</th>
                                <td>Engineering Mechanics and Product Development</td>
                                <td>Bhavesh</td>
                            </tr>

                            <tr>
                                <th>6</th>
                                <td>Communicative English</td>
                                <td>Nimisha John</td>
                            </tr>

                            <tr>
                                <th>7</th>
                                <td>Engineering Design and Modelling</td>
                                <td>Bhavesh</td>
                            </tr>
                        </tbody>

                    </table>

                </div>
            </div>
        </div>
    </section>

</div>

<!-- Footer -->
<footer class="text-center">
    <div class="container">
        <h5>Student Timetable</h5>

        <p>Designed using HTML, CSS and Bootstrap 5</p>

        <p class="mb-0">
            &copy; 2026 Student Timetable. All Rights Reserved.
        </p>
    </div>
</footer>

<!-- Bootstrap JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
</script>

</body>
</html>

## OUTPUT:
<img width="733" height="850" alt="Screenshot 2026-12-18 220645" src="https://github.com/user-attachments/assets/859483c4-9b8c-475a-9e16-fd145d05f2f4" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
