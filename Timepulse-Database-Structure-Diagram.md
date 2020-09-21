![Database](https://github.com/ItsThompson/timepulse/blob/master/Database.png)

## Users
- **email**: a regular expression checks if it is a valid email and then stores it in this citext(case-insensitive) [Stack Exchange Reference](https://dba.stackexchange.com/questions/68266/what-is-the-best-way-to-store-an-email-address-in-postgresql)
- **hash**: hashed password using werkzeug's generate password hash function. (```generate_password_hash(request.form.get('password'))```)

## Timetable
- **usersid**: Foreign key of id in users table.
- **name**: Name of timetable.
- **visibility**: Public timetable / private timetable.
- **alertday**: We have removed this because we can just store the time and date in alerttime.
- **alerttime**: Notification will send on this time and date. (timestamptz)

## Items
- **daysofweek**: days of the week.
- **startdate**: Removed (stored in starttime)
- **enddate**: Removed (stored in endtime)
- **starttime**: Start time and date (timestamptz)
- **endtime**: End time and date (timestamptz)
- **title**: Title of event
- **Description**: Description of event