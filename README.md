# Ex02 Time Table
## Date: 09-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slot Time Table</title>
     <center>
        <img src="/static/logo.png" height="100" width="340">
    </center>
    <br>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
        }

        .college-logo {
            display: block;
            width: 430px;
            max-width: 95%;
            height: auto;
            margin: 10px auto;
        }

        table {
            width: 650px;
            max-width: 98%;
            margin: 12px auto;
            border: 4px solid #526b22;
            border-spacing: 2px;
            background-color: #11a6a8;
            table-layout: fixed;
        }

        caption {
            font-weight: bold;
            padding: 8px;
        }

        th,
        td {
            border: 1px solid #526b22;
            padding: 8px 4px;
            text-align: center;
            vertical-align: middle;
            overflow-wrap: break-word;
        }

        th {
            background-color: #d9c51c;
        }

        .time {
            width: 58px;
        }

        .lunch {
            font-weight: bold;
            letter-spacing: 2px;
        }
    </style>
</head>
<body>

    <table>
        <caption>SLOT TIME TABLE - KHANISHK D N (212226230090)</caption>

        <tr>
            <th class="time">Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <th class="time">8-10</th>
            <td>FUNDAMENTALS OF C PROGRAMMING</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>PHYSICS FOR QUANTUM COMPUTATION</td>
            <td>STATISTICS AND NUMERICAL METHODS</td>
            <td>FUNDAMENTALS OF C PROGRAMMING</td>
        </tr>

        <tr>
            <th class="time">10-12</th>
            <td>FREE SLOT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
            <td>FREE SLOT</td>
            <td>STATISTICS AND NUMERICAL METHODS</td>
        </tr>

        <tr>
            <th class="time">12-1</th>
            <td class="lunch" colspan="5">LUNCH</td>
        </tr>

        <tr>
            <th class="time">1-3</th>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>SOFT SKILLS</td>
        </tr>

        <tr>
            <th class="time">3-5</th>
            <td>STATISTICS AND NUMERICAL METHODS</td>
            <td>FREE SLOT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>PHYSICS FOR QUANTUM COMPUTATION</td>
            <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
        </tr>
    </table>

</body>
</html>
```

## OUTPUT
```
<img width="1915" height="970" alt="Screenshot 2026-12-09 205018" src="https://github.com/user-attachments/assets/77bf030c-dd53-4bc1-958f-5f2cc79966af" />
```

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
