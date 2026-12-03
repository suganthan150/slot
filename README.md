# Ex03 Time Table
## Date:30/11/2026
## Ref no: 26012354


## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weekly Timetable</title>
<style>
body {
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    padding: 20px;
    color: #222;
}
.container {
    max-width: 1200px;
    margin: auto;
    background: white;
    padding: 20px;
}
h1, p { text-align: center; }

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 25px;
}

th, td {
    border: 1px solid #ccc;
    padding: 12px 8px;
    text-align: center;
    vertical-align: middle;
    font-size: 13px;
}

th {
    background: #e8e8e8;
}

.day {
    background: #f1f1f1;
    font-weight: bold;
}

small {
    display: block;
    color: #555;
    margin-top: 5px;
}

@media(max-width: 700px) {
    .container { overflow-x: auto; }
    table { min-width: 950px; }
}

@media print {
    body { background: white; padding: 0; }
}
</style>
</head>
<body>

<div class="container">
<img src="logo.png" alt="Saveetha Engineering College Logo" style="display: block; margin: auto; width: 500px; height: auto;">
<h1>WEEKLY TIMETABLE</h1>
<p><b>Saveetha Engineering College</b></p>
<p>SUGANTHAN V | Register No: 26012354</p>

<table>
<thead>
<tr>
<th>DAY</th>
<th>08:00–09:29</th>
<th>09:45–11:14</th>
<th>11:30–12:14</th>
<th>01:15–02:44</th>
<th>03:00–04:29</th>
</tr>
</thead>

<tbody>

<tr>
<td class="day">MONDAY</td>
<td>19MA211 – Statistics and Numerical Methods<small>Room: 4454</small></td>
<td>19AI414 – Web Application Development<small>Room: 4582</small></td>
<td>ECA-SCOFT-M – Mentor Meet<small>12:15–12:59 PM | Room: 1371</small></td>
<td>—</td>
<td>—</td>
</tr>

<tr>
<td class="day">TUESDAY</td>
<td>—</td>
<td>19AI301 – Python Programming<small>Room: 2651</small></td>
<td>ECA-SCOFT-M – Mentor Meet<small>Room: 2681</small></td>
<td>19AI303 – Engineering Mechanics<small>Room: 4331</small></td>
<td>—</td>
</tr>

<tr>
<td class="day">WEDNESDAY</td>
<td>19MA211 – Statistics and Numerical Methods<small>Room: 4582</small></td>
<td>—</td>
<td>ECA-SCOFT-M – Mentor Meet<small>Room: 5451</small></td>
<td>—</td>
<td>19AI303 – Engineering Mechanics<small>Room: 2512</small></td>
</tr>

<tr>
<td class="day">THURSDAY</td>
<td>—</td>
<td>19AI301 – Python Programming<small>Room: 2651</small></td>
<td>ECA-SCOFT-M – Mentor Meet<small>Room: 2371</small></td>
<td>19CS418 – Cyber Law and Compliance<small>Room: 3481</small></td>
<td>19AI414 – Web Application Development<small>Room: 2853</small></td>
</tr>

<tr>
<td class="day">FRIDAY</td>
<td>19CS305 – Computer Architecture<small>Room: 3654</small></td>
<td>—</td>
<td>ECA-SCOFT-M – Mentor Meet<small>Room: 2651</small></td>
<td>—</td>
<td>—</td>
</tr>

<tr>
<td class="day">SATURDAY</td>
<td>19CS418 – Cyber Law and Compliance<small>Room: 3481</small></td>
<td>19AI301 – Python Programming<small>Room: 2331</small></td>
<td>—</td>
<td>19CS305 – Computer Architecture<small>Room: 4613</small></td>
<td>19AI414 – Web Application Development<small>Room: 2831</small></td>
</tr>

</tbody>
</table>

</div>
</body>
</html>

```

## OUTPUT
![alt text](image.png)
![alt text](image-1.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
