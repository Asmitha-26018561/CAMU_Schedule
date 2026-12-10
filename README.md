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
    <title>SLOT TIMETABLE - V.ASMITHA (26018561)</title>
</head>
<body>
    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-11-02 120538.png">
    <h2>SLOT TIMETABLE - V.ASMITHA (26018561)</h2>
    
    <table>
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
            <td>WEDNESDAY</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>CALCULUS</td>
        </tr>
        <tr>
            <td>THURSDAY</td>
            <td>PYTHON</td>
            <td>PRODUCTS AND MECHANICS</td>
            <td>DIGITAL</td>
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

    <table class="white-table">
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
            <td>Design and Modelling</td>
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

    <script>
        // 1. Style the body
        document.body.style.backgroundImage = "url('bgimage.avif')";
        document.body.style.backgroundSize = "cover";
        document.body.style.backgroundRepeat = "no-repeat";
        document.body.style.backgroundPosition = "center";

        // 2. Style all h2 headings
        document.querySelectorAll("h2").forEach(h2 => {
            h2.style.textAlign = "center";
        });

        // 3. Style all images
        document.querySelectorAll("img").forEach(img => {
            img.style.width = "60%";
            img.style.maxWidth = "600px";
            img.style.height = "auto";
            img.style.margin = "10px auto";
            img.style.display = "block";
        });

        // 4. Style all tables
        document.querySelectorAll("table").forEach(table => {
            table.style.fontFamily = "sans-serif";
            table.style.textAlign = "center";
            table.style.fontWeight = "bold";
            table.style.borderCollapse = "collapse";
            table.style.margin = "20px auto";
            table.style.width = "90%";
        });

        // 5. Style table, th, and td borders and padding
        document.querySelectorAll("table, th, td").forEach(el => {
            el.style.border = "1px solid black";
            el.style.padding = "8px";
        });

        // 6. Style all td elements (aqua background)
        document.querySelectorAll("td").forEach(td => {
            td.style.backgroundColor = "aqua";
        });

        // 7. Style first-child th and td (#ffeb3b background)
        document.querySelectorAll("th:first-child, td:first-child").forEach(el => {
            el.style.backgroundColor = "#ffeb3b";
        });

        // 8. Override background to white for .white-table cells
        document.querySelectorAll(".white-table th, .white-table td").forEach(el => {
            el.style.backgroundColor = "white";
        });
        // Make the timing headers (top row of the first table) yellow
document.querySelectorAll("table:first-of-type tr:first-child th").forEach(th => {
    th.style.backgroundColor = "#ffeb3b"; // or "#f7ff15" to match your day cells
});
    </script>
</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-09 172031.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
