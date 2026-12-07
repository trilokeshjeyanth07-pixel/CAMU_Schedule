# Ex08 CAMU Schedule using Bootstrap
## Date:7.12.2026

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
    <title> Timetable</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>

    <h2>Timetable Trilokesh Jeyanth V(26007595)</h2>


    <h2>Weekly Timetable</h2>

    <table class="table">
        <tr class="danger" >
            <th>Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr class="success">
            <th>8-10</th>
            <td>CA</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Python</td>
            <td>Free Slot</td>
            <td>Public Speaking</td>
        </tr>
        <tr class="info">
            <th>10-12</th>
            <td>Python</td>
            <td>FWAD</td>
            <td>Free Slot</td>
            <td>German</td>
            <td>FWAD</td>
            <td>German</td>
        </tr>
        <tr class="warning">
            <th>12-1</th>
            <td colspanv="6">Lunch Break</td>
        </tr>
        <tr class="danger">
            <th>1-3</th>
            <td>FWAD</td>
            <td>C&M</td>
            <td>Free Slot</td>
            <td>Public Speaking</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
        </tr>
        <tr class="info">
            <th>3-5</th>
            <td>C&M</td>
            <td>Python</td>
            <td>BEEE</td>
            <td>CA</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
        </tr>
    </table>

    

    <table class="table">
        <tr class="danger">
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
            <th>Short Name</th>
        </tr>
        <tr class="success">
            <td>1</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application</td>
            <td>FWAD</td>
        </tr>
        <tr class="info">
            <td>2</td>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra</td>
            <td>C&M</td>
        </tr>
        <tr class="warning">
            <td>3</td>
            <td>19AI301</td>
            <td>Python Programming</td>
            <td>Python</td>
        </tr>
        <tr class="danger">
            <td>4</td>
            <td>19CS305</td>
            <td>Computer Architecture</td>
            <td>CA</td>
        </tr>
        <tr class="success">
            <td>5</td>
            <td>19EE305</td>
            <td>Basic Electrical, Electronic and Measurement Engineering</td>
            <td>BEEE</td>
        </tr>
        <tr class="info">
            <td>6</td>
            <td>19GE626</td>
            <td>German</td>
            <td>German</td>
        </tr>
        <tr class="danger">
            <td>7</td>
            <td>19EN105</td>
            <td>Public Speaking</td>
            <td>Public Speaking</td>
        </tr>
    </table>

</body>
</html>
```


## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
