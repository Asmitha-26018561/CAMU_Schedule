# Ex08 CAMU Schedule using Bootstrap
## Date:30.11.26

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
<html>
<head>
  <title>SLOT TIMETABLE - V. ASMITHA (26018561)</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body {
      background-image: url('bgimage.avif');
      background-size: cover;
      background-repeat: no-repeat;
      background-position: center;
      font-family: sans-serif;
    }
    .timetable-table {
      width: 90%;
      margin: 20px auto;
      border-collapse: collapse;
    }
    .timetable-table th,
    .timetable-table td {
      border: 1px solid black;
      padding: 8px;
    }
    /* Default td aqua, first-child th/td #ffeb3b, timing row #ffeb3b */
    .slot-table td {
      background-color: aqua;
    }
    .slot-table tr:first-child th,
    .slot-table th:first-child,
    .slot-table td:first-child {
      background-color: #ffeb3b;
    }
    /* Override for .white-table */
    .white-table th,
    .white-table td {
      background-color: white !important;
    }
  </style>
</head>
<body>
  <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-02 120538.png"
       alt="Timetable Screenshot"
       class="d-block mx-auto img-fluid my-2"
       style="width: 60%;">

  <h2 class="text-center">SLOT TIMETABLE - V. ASMITHA (26018561)</h2>

  <table class="table table-bordered text-center fw-bold timetable-table slot-table">
    <tr>
      <th>DAY/TIME</th>
      <th>8.00-9.30</th>
      <th>9.45-11.15</th>
      <th>11.30-1.00</th>
      <th>1.00-3.00</th>
    </tr>
    <tr>
      <td>MONDAY</td>
      <td>WEB APPLICATION</td>
      <td>python</td>
      <td rowspan="6">B<br>R<br>E<br>A<br>K</td>
      <td>FREE SLOT</td>
    </tr>
    <tr>
      <td>TUESDAY</td>
      <td>WEB APPLICATION</td>
      <td>PRODUCTS AND MECHANICS</td>
      <td>DESIGN</td>
    </tr>
    <tr>
      <td>FRIDAY</td>
      <td>DIGITAL</td>
      <td>FREE SLOT</td>
      <td>FREE SLOT</td>
    </tr>
    <tr>
      <td>SATURDAY</td>
      <td>CALCULUS</td>
      <td>DESIGN</td>
      <td>WEB APPLICATION</td>
    </tr>
  </table>

  <table class="table table-bordered text-center fw-bold timetable-table white-table">
    <tr>
      <th>S.NO</th>
      <th>SUBJECT CODE</th>
      <th>SUBJECT NAME</th>
    </tr>
    <tr>
      <td>1.</td>
      <td>19AI414</td>
      <td>Fundamentals of Web Application Development</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>19MA201</td>
      <td>Calculus and Matrix</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>19AI302</td>
      <td>Design and Modeling</td>
    </tr>
    <tr>
      <td>4.</td>
      <td>19AI303</td>
      <td>Mechanics and Product Development</td>
    </tr>
    <tr>
      <td>5.</td>
      <td>19AI301</td>
      <td>Python Programming</td>
    </tr>
    <tr>
      <td>6.</td>
      <td>19EE404</td>
      <td>Digital Electronics</td>
    </tr>
  </table>
</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-09 172031.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
