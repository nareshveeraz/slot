# Ex04 Time Table
## Date:8/12/26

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
...

from django.db import models

class TimeSlot(models.Model):
    DAY_CHOICES = [
        ('Monday', 'Monday'),
        ('Tuesday', 'Tuesday'),
        ('Wednesday', 'Wednesday'),
        ('Thursday', 'Thursday'),
        ('Friday', 'Friday'),
        ('Saturday', 'Saturday'),
    ]

    day = models.CharField(max_length=10, choices=DAY_CHOICES)
    start_time = models.TimeField()
    end_time = models.TimeField()
    subject_name = models.CharField(max_length=100)
    faculty_name = models.CharField(max_length=100)

    class Meta:
        ordering = ['day', 'start_time']

    def __str__(self):
        return f"{self.day} | {self.start_time} - {self.end_time} | {self.subject_name}"

  
from django.db.models import Case, When, Value, IntegerField
from django.shortcuts import render
from .models import TimeSlot

def timetable_view(request):
    day_order = Case(
        When(day='Monday', then=Value(1)),
        When(day='Tuesday', then=Value(2)),
        When(day='Wednesday', then=Value(3)),
        When(day='Thursday', then=Value(4)),
        When(day='Friday', then=Value(5)),
        When(day='Saturday', then=Value(6)),
        output_field=IntegerField(),
    )

    slots = TimeSlot.objects.annotate(
        day_num=day_order
    ).order_by('day_num', 'start_time')

    return render(request, 'SemTT/timetable.html', {'slots': slots})

<!DOCTYPE html>
<html>
<head>
    <title>Class Timetable</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f4f6f9;
            padding: 30px;
        }

        h1 {
            text-align: center;
            color: #2c3e50;
        }

        table {
            width: 90%;
            margin: 25px auto;
            border-collapse: collapse;
            background: white;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: #2c3e50;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
    </style>
</head>

<body>

    <h1>Class Timetable</h1>

    {% if slots %}

    <table>
        <tr>
            <th>Day</th>
            <th>Time Slot</th>
            <th>Subject</th>
            <th>Faculty Name</th>
        </tr>

        {% for slot in slots %}
        <tr>
            <td>{{ slot.day }}</td>

            <td>
                {{ slot.start_time|time:"h:i A" }}
                -
                {{ slot.end_time|time:"h:i A" }}
            </td>

            <td>{{ slot.subject_name }}</td>
            <td>{{ slot.faculty_name }}</td>
        </tr>
        {% endfor %}

    </table>

    {% else %}

    <p>No timetable records are available.</p>

    {% endif %}

</body>
</html>



...
## OUTPUT
<img width="1440" height="1120" alt="image" src="https://github.com/user-attachments/assets/3aa5b1db-a593-4d23-b991-fbe6a97cbd58" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
