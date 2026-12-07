# Ex08 CAMU Schedule using Bootstrap
## Date:6/12/2026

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
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body >
    <h2 align="center">SLOT TIME TABLE - VIJAYAN M (26018999)</h2>

    <table class="table table-dark" >
        <tr class="bg-primary">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr class="bg-warning" >
            <td><b>8:00-9:30</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>PY</b></td>
            <td><b>PY</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>SNM</b></td>
            <td><b>FREE SLOT</b></td>
        </tr>
        <tr class="bg-danger">
            <td><b>9:45-11:15</b></td>
            <td><b>EMPD</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>SNM</b></td>
            <td colspan="2"><b>FREE SLOT</b></td>
            <td><b>FWAD</b></td>
        </tr>
        <tr class="bg-info" >
            <td><b>11:30-1:00</b></td>
            <td><b>MENTOR MEET</b></td>
            <td><b>FREE SOLT</b></td>
            <td><b>MENTOR MEET</b></td>
            <td><b>MENTOR MEET</b></td>
            <td><b>MENTOR MEET</b></td>
            <td><b>MENTOR MEET</b></td>
        </tr>
        <tr class="bg-dark">
            <td ><b>1:15-2:45</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>EMPD</b></td>
            <td colspan="2"><b>FREE SLOT</b></td>
            <td><b>EDM</b></td>
            <td><b>FWAD</b></td>
        </tr>
        <tr class="success">
            <td ><b>3:00-4:30</b></td>
            <td><b>DE</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>EDM</b></td>
            <td><b>DE</b></td>
            <td><b>FREE SLOT</b></td>
            <td><b>PY</b></td>
        </tr>
    </table>

</body>
</html>

```

## OUTPUT:
![alt text](image-1.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
