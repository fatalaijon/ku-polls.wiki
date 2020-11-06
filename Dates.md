## Python Dates

In this project we need to use date objects in polls and tests,
so I need a good understanding of how to use these objects.

This file is a brief summary of what I learned about Python dates.

```datetime``` - Python module for dates    

| Syntax                    | Meaning           |
|---------------------------|-------------------|
| class datetime.date       | Gregorian calendar date |
| class datetime.datetime   | Date with time to microsec precision, tzinfo |
| class datetime.time       | Idealized 24-hour time |
| class datetime.timedelta  | Duration between date, datetime, or times |


### Dates

```python
import datetime 
xmas = datetime.date(2020, 12, 25)
today = datetime.date.today()
# Access the fields
today.year
today.month
today.day
today.isocalendar()
  (2020, 38, 1)      # (year, week_number, iso_weekday)
today.weekday()
  0                  # 0 = Monday, ..., 6 = Sunday
today.isoweekday()
  1                  # ISO standard, 1 = Mon, 7 = Sunday
# Formatting
# List of Format codes in Python Standard Library strftime() doc
today.ctime()
  'Mon Sep 21 00:00:00 2020'   # date does not have time
today.strftime("%y/%m/%d")
  '20/09/21'  
today.strftime("%a")
  'Mon'
# What day is Christmas? (%A or %a)
xmas.strftime("%A")    
  'Friday'
# Is it Christmas yet?
today >= xmas
  False
# How many days until xmas?
delta = xmas - today
type(delta)
   <class 'datetime.timedelta'>
delta.days
   95
# operator overloading
tomorrow = today + datetime.timedelta(days=1)
nextweek = today + datetime.timedelta(days=7)
# dates are immutable but can modify copies
today.year
  2020
nextyear = today.replace(year=2021)
  datetime.date(2021, 9, 21)
```

### Datetime = date + time + tzinfo

```python
now = datetime.datetime.now()
  (2020, 9, 21, 8, 28, 3, 490184)

# String conversion. Requires strftime format
labor_day = datetime.datetime.strptime("2020/5/1", "%Y/%m/%d")
labor_day
  datetime.datetime(2020, 5, 1, 0, 0, 0)
```

### Django ```django.utils.timezone``` 

Methods for working with timezone in a Python `datetime.datetime` object.
```
from django.utils import timezone
import datetime

today = datetime.datetime.now()
# Does it have timezone info?
timezone.is_aware(today)
False

# Django's now() has timezone from application settings.py
d = timezone.now()
timezone.is_aware(d)
True
```
