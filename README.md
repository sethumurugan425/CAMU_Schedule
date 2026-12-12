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
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            background-color: #f4f6f9;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #343aeb;
        }

        .navbar-brand {
            color: white;
            font-weight: bold;
        }

        .schedule-title {
            color: #343aeb;
            font-weight: bold;
            text-align: center;
            margin: 30px 0;
        }

        .table {
            background-color: white;
            text-align: center;
            vertical-align: middle;
        }

        .table thead {
            background-color: #343aeb;
            color: white;
        }

        .table th {
            background-color: #343aeb;
            color: white;
        }

        .subject {
            background-color: #dbeafe;
            padding: 8px;
            border-radius: 5px;
        }

        .lunch {
            background-color: #ffe5b4;
            font-weight: bold;
        }

        footer {
            background-color: #343aeb;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg">
        <div class="container">
            <a class="navbar-brand" href="#">CAMU SCHEDULE</a>

            <button class="navbar-toggler bg-light" type="button"
                data-bs-toggle="collapse" data-bs-target="#menu">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="menu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link text-white" href="#">Home</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link text-white" href="#">Schedule</a>
                    </li>

                    <li class="nav-item">
                        <a class="nav-link text-white" href="#">Contact</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Main Heading -->
    <div class="container">

        <h2 class="schedule-title">MY WEEKLY CLASS SCHEDULE</h2>

        <div class="card shadow p-3">

            <h5 class="text-center mb-3">Semester Time Table</h5>

            <!-- Responsive Table -->
            <div class="table-responsive">

                <table class="table table-bordered table-hover">

                    <thead>
                        <tr>
                            <th>Day</th>
                            <th>9:00 - 10:00</th>
                            <th>10:00 - 11:00</th>
                            <th>11:00 - 12:00</th>
                            <th>12:00 - 1:00</th>
                            <th>1:00 - 2:00</th>
                            <th>2:00 - 3:00</th>
                        </tr>
                    </thead>

                    <tbody>

                        <tr>
                            <th>Monday</th>
                            <td>Python</td>
                            <td>Mathematics</td>
                            <td>English</td>
                            <td class="lunch">Lunch</td>
                            <td>DBMS</td>
                            <td>Computer Lab</td>
                        </tr>

                        <tr>
                            <th>Tuesday</th>
                            <td>Java</td>
                            <td>Python</td>
                            <td>Mathematics</td>
                            <td class="lunch">Lunch</td>
                            <td>English</td>
                            <td>DBMS</td>
                        </tr>

                        <tr>
                            <th>Wednesday</th>
                            <td>Mathematics</td>
                            <td>Java</td>
                            <td>Python</td>
                            <td class="lunch">Lunch</td>
                            <td>Computer Lab</td>
                            <td>English</td>
                        </tr>

                        <tr>
                            <th>Thursday</th>
                            <td>DBMS</td>
                            <td>English</td>
                            <td>Java</td>
                            <td class="lunch">Lunch</td>
                            <td>Python</td>
                            <td>Mathematics</td>
                        </tr>

                        <tr>
                            <th>Friday</th>
                            <td>Python</td>
                            <td>DBMS</td>
                            <td>Java</td>
                            <td class="lunch">Lunch</td>
                            <td>Mathematics</td>
                            <td>Computer Lab</td>
                        </tr>

                    </tbody>

                </table>

            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p class="mb-0">© 2026 CAMU Schedule | All Rights Reserved</p>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```


## OUTPUT:
<img width="1913" height="697" alt="Screenshot 2026-12-12 203638" src="https://github.com/user-attachments/assets/299c2a9a-b20a-4e89-aa57-51c57619b76e" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
