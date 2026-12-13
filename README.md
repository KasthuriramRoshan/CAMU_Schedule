# Ex08 CAMU Schedule using Bootstrap
## Date: 10-12-2026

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
table.html

<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>
    <h1 class="text-center h1">Slot Time Table - KASTHURIRAM ROSHAN G B(26018672)</h1>
    <table class="table">
        <tr  class="bg-primary">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr class="bg-danger">
            <th>8-10</th>
            <td>FREE SLOT</td>
            <td>CL</td>
            <td>SNM</td>
            <td>PP</td>
            <td>SE</td>
            <td>SNM</td>
        </tr>

        <tr class="bg-warning">
            <th>10-12</th>
            <td>PP</td>
            <td>SE</td>
            <td>FREE SLOT</td>
            <td>CL</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
        </tr>

        <tr class="bg-success">
            <th>12-1</th>
            <td colspan="6">L U N C H</td>
        </tr>

        <tr class="bg-danger">
            <th>1-3</th>
            <td>FREE SLOT</td>
            <td>FCC</td>
            <td>FREE SLOT</td>
            <td>FCC</td>
            <td>FWAD</td>
            <td>FWAD</td>
        </tr>

        <tr class="bg-info">
            <th>3-5</th>
            <td>FREE SLOT</td>
            <td>PP</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
    </table>

    <br>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot (79).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
