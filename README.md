# Ex08 CAMU Schedule using Bootstrap
## Date:02/12/2026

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
    <title>Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
   </head>
   <body >

    <caption><h2 TIME TABLE - SURYAPRAKSH P N(26010234)</h2></caption>

    <table border="6" align="center" cellpadding="1" cellspacing="4" height="75" width="45%">
    <table class="table table-bordered">
        <tr class="bg-primary">
            <th>DAY/TIME</th>
            <th>MONDAY</th>
            <th>TUESDAY</th>
            <th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURDAY</th>
        </tr>

        <tr >
            <th class="bg-primary">8.00 TO 9.30</th>
            <td class="bg-success">FCC</td>
            <td class="bg-info">PY</td>
            <td class="bg-warning">FWAD</td>
            <td class="bg-danger">MAT</td>
            <td class="bg-info">PY</td>
            <td class="bg-white">FREE</td>
        </tr>

        <tr >
            <th class="bg-primary">9.45 TO 11.15</th>
            <td class="bg-warning">FWAD</td>
            <td class="bg-white">FREE</td>
            <td class="bg-white">FREE</td>
            <td class="bg-success">FCC</td>
            <td class="bg-white">FREE</td>
            <td class="bg-muted">CDS</td>
        </tr>

        <tr >
            <th class="bg-primary">11.30 TO 1.00</th>
            <td colspan="6" class="bg-success" >L U N C H / ECA-SCOFT-M</td>
        </tr>

        <tr >
            <th class="bg-primary">1.15 TO 2.45</th>
            <td class="bg-info">PY</td>
            <td class="bg-warning">FWAD</td>
            <td class="bg-white">FREE</td>
            <td class="bg-info">EDM</td>
            <td class="bg-white">FREE</td>
            <td class="bg-danger">MAT</td>
            
        </tr>

        <tr >
            <th class="bg-primary">3.00 TO 4.30</th>
            <td class="bg-warning">DE</td>
            <td class="bg-white">FREE</td>
            <td class="bg-info">EDM</td>
            <td class="bg-white">FREE</td>
            <td class="bg-warning">DE</td>
            <td class="bg-white">FREE</td>
        </tr>

    </table>


    <br><br>

    <table border="3"  cellspacing="5" align="center" cellpadding="5" height="75" width="45%">
        <table = class="table table striped">
     
        <tr >
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td align="center" >1.</td>
            <td align="center" >19AI414</td>
            <td >Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <td align="center" >2.</td>
            <td align="center" >19AI302</td>
            <td >Engineering Design and Modelling (EDM)</td>
        </tr>

        <tr>
            <td align="center" >3.</td>
            <td align="center" >19MA201</td>
            <td >Calculus and Matrix Algebra (MAT)</td>
        </tr>

        <tr>
            <td align="center" >4.</td>
            <td align="center" >19CS547</td>
            <td >Fundamentals of Cryptocurrency (FCC)</td>
        </tr>

        <tr>
            <td align="center" >5.</td>
            <td align="center" >19AI301</td>
            <td >Python Programming (PY)</td>
        </tr>

        <tr>
            <td align="center" >6.</td>
            <td align="center" >19EY708</td>
            <td >Career Development Skills (CDS)</td>
        </tr>

        <tr>
            <td align="center" >7.</td>
            <td align="center" >19EE404</td>
            <td >Digital Electronics (DE)</td>
        </tr>

        <tr>
            <td align="center" >8.</td>
            <td align="center" >ECA-SCOFT-M</td>
            <td >SCOFT Mentor Meeting</td>
        </tr>
        </table>
    </table>

</body>
</html>
```

## OUTPUT:
![alt text](boot_timetable.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
