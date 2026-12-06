# Ex08 CAMU Schedule using Bootstrap
## Date:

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
~~~

<!DOCTYPE html>
<html>
<head>
    <title>MONISH V - SLOT TIME TABLE</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #f8f9fa;
        }

        .header {
            background-color: #0d6efd;
            color: white;
            padding: 15px;
        }

        .container {
            margin-top: 25px;
        }

        .college-logo {
            width: 450px;
            height: auto;
            margin-bottom: 15px;
        }

        .table th,
        .table td {
            text-align: center;
            vertical-align: middle;
        }

        .subject-title {
            margin-top: 30px;
            margin-bottom: 20px;
        }

        footer {
            background-color: #212529;
            color: white;
            padding: 12px;
            margin-top: 30px;
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <div class="header text-center">
        <h2>SLOT TIME TABLE</h2>
        <p>MONISH V (YOUR REGISTER NUMBER)</p>
    </div>

    <div class="container text-center">

        <!-- COLLEGE LOGO -->
        <img src="logo.png"
             class="img-fluid college-logo"
             alt="Saveetha Engineering College Logo">

        <!-- WEEKLY TIMETABLE -->
        <table class="table table-bordered table-hover">

            <thead class="table-dark">
                <tr>
                    <th>Time</th>
                    <th>Sunday</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>

                <tr class="table-warning">
                    <td>8-9 AM</td>
                    <td></td>
                    <td rowspan="2">Fundamentals of Artificial Intelligence</td>
                    <td></td>
                    <td rowspan="2">Career Development Skills</td>
                    <td></td>
                    <td></td>
                    <td rowspan="2">Fundamentals of Web Application Development</td>
                </tr>

                <tr class="table-warning">
                    <td>9-10 AM</td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td></td>
                </tr>

                <tr class="table-info">
                    <td>10-11 AM</td>
                    <td></td>
                    <td rowspan="2">Fundamentals of Web Application Development</td>
                    <td rowspan="2">Fundamentals of Web Application Development</td>
                    <td rowspan="2">Fundamentals of Artificial Intelligence</td>
                    <td rowspan="2">Abroad Studies Entry Preparation</td>
                    <td></td>
                    <td rowspan="2">Fundamentals of Artificial Intelligence</td>
                </tr>

                <tr class="table-info">
                    <td>11-12 AM</td>
                    <td></td>
                    <td></td>
                </tr>

                <tr class="table-danger">
                    <td>12-1 PM</td>
                    <td colspan="7"><b>LUNCH BREAK</b></td>
                </tr>

                <tr class="table-primary">
                    <td>1-2 PM</td>
                    <td></td>
                    <td rowspan="2">Career Development Skills</td>
                    <td rowspan="2">Fundamentals of Web Application Development</td>
                    <td rowspan="2">Abroad Studies Entry Preparation</td>
                    <td></td>
                    <td rowspan="2">Fundamentals of Artificial Intelligence</td>
                    <td rowspan="2">Reasoning Ability</td>
                </tr>

                <tr class="table-primary">
                    <td>2-3 PM</td>
                    <td></td>
                    <td></td>
                </tr>

                <tr class="table-warning">
                    <td>3-4 PM</td>
                    <td></td>
                    <td></td>
                    <td></td>
                    <td rowspan="2">Fundamentals of C Programming</td>
                    <td rowspan="2">Fundamentals of C Programming</td>
                    <td rowspan="2">Fundamentals of C Programming</td>
                    <td rowspan="2">Fundamentals of C Programming</td>
                </tr>

                <tr class="table-warning">
                    <td>4-5 PM</td>
                    <td></td>
                    <td></td>
                    <td></td>
                </tr>

            </tbody>
        </table>

        <!-- SUBJECT DETAILS -->
        <h3 class="subject-title"><b>SUBJECT DETAILS</b></h3>

        <table class="table table-bordered table-hover">

            <thead class="table-secondary">
                <tr>
                    <th>S.NO</th>
                    <th>Subject Code</th>
                    <th>Subject Name</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1</td>
                    <td>19AI405</td>
                    <td>Fundamentals of Artificial Intelligence</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>19EY708</td>
                    <td>Career Development Skills</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>19TD609</td>
                    <td>Abroad Studies Entry Preparation</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>19EY709</td>
                    <td>Reasoning Ability</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>19AI304</td>
                    <td>Fundamentals of C Programming</td>
                </tr>
            </tbody>

        </table>

    </div>

    <!-- FOOTER -->
    <footer class="text-center">
        <p>© 2026 Designed by Monish V</p>
    </footer>

</body>
</html>

~~~


## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
