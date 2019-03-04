# Date
The Date type has the largest number of helper methods and they were heavily influenced by my experience with ColdFusion. I have added additional support to the format methods so that PHP formats can be used also. My main goal with this type was to make date formatting easier, date math easier, and add some functionality to make certain string to date conversion easier.

## Date Parts
Date Part is used in quite a few of the date methods listed below. The Date Part represents the portion of the date to show in a format method. What follows is the definitions for the Date Parts.

* **millisecond** (ms, l, milli, millisecond)
* **second** (s, sec, second)
* **minute** (n, min, minute)
* **hour** (h, hour)
* **day** (d, day)
* **week** (w, week)
* **month** (m, mon, month)
* **year** (y, year)

## Date Masks for Formatting
A Date Mask represents the output format of a date. This was heavily influenced by ColdFusion's **dateFormat()** and **timeFormat()** methods, but an attempt has been made here to include PHP formats as well. PHP specific formats are
<u>underlined</u>. Where a PHP format would conflict with an existing format, the PHP format is omitted.

<div>
   <h4>Time</h4>
   <ul>
      <li><strong>t</strong> - Single character time marker (A or P)</li>
      <li><strong>tt</strong>, <strong><u>A</u></strong> - Dual character time marker (AM or PM)</li>
      <li><strong><u>a</u></strong> - Dual character lower case time marker (am or pm)</li>
      <li><strong>l</strong>, <strong><u>u</u></strong>, <strong><u>v</u></strong> - Milliseconds. (<strong><u>u</u></strong> is actually used for microseconds in PHP)</li>
      <li><strong>s</strong> - Seconds without leading zeros.</li>
      <li><strong>ss</strong> - Seconds with leading zeros.</li>
      <li><strong>n</strong> - Minutes without leading zeros.</li>
      <li><strong>nn</strong>, <strong><u>i</u></strong> - Minutes with leading zeros.</li>
      <li><strong>H</strong>, <strong><u>G</u></strong> - 24 hour format without leading zeros. (0 - 24)</li>
      <li><strong>HH</strong> - 24 hour format with leading zeros. (00 - 24)</li>
      <li><strong>h</strong>, <strong><u>g</u></strong> - 12 hour format without leading zeros. (0 - 12)</li>
      <li><strong>hh</strong> - 12 hour format with leading zeros. (00 - 12)</li>
   </ul>
   <h4>Day</h4>
   <ul>
      <li><strong><u>S</u></strong> - The suffix for the day of the month. (1<strong>st</strong>, 2<strong>nd</strong>, 3<strong>rd</strong>, 4<strong>th</strong>)</li>
      <li><strong>d</strong>, <strong><u>j</u></strong> - Day of month without leading zeros. (1 - 31)</li>
      <li><strong>dd</strong> - Day of month with leading zeros. (01 - 31)</li>
      <li><strong>ddd</strong> - Day of week abbreviated. (Mon - Sun)</li>
      <li><strong>dddd</strong> - Day of week. (Monday - Sunday)</li>
      <li><strong>D</strong> - Day of the year. (1 - 365)</li>
   </ul>
   <h4>Month</h4>
   <ul>
      <li><strong>m</strong> - Month as a number without leading zero. (01 - 12)</li>
      <li><strong>mm</strong> - Month as a number with leading zero. (01 - 12)</li>
      <li><strong>mmm</strong>, <strong><u>M</u></strong> - Month as an abbreviated string. (Jan - Dec)</li>
      <li><strong>mmmm</strong>, <strong><u>F</u></strong> - Month as a string. (January - December)</li>
   </ul>
   <h4>Year</h4>
   <ul>
      <li><strong>yy</strong>, <strong><u>y</u></strong> - Two digit year representation. (19)</li>
      <li><strong>yyyy</strong>, <strong><u>Y</u></strong> - Four digit year representation. (2019)</li>
   </ul>
</div>

## Date Methods

* **add**(datePart, amount) / (instance)

   Adds or subtracts time based on the **amount** and **datePart**.

   `myDate.add("d", 24)` - Add 24 days.

   `myDate.add("y", -1)` - Subtract 1 year.

<div><br /></div>

* **addDays**(days) / (instance)

   Adds the number days given to the date. Convenience method for **add()**.

   `myDate.addDays(24);`

<div><br /></div>

* **convertToDate**(dateString) / (both)

   Converts multiple date string formats to a Date object. (2019-01-22, 2019-01-22 19:23:33, 2/5/2019, 10/17/2019 22:32:00) 

   `myDate.convertToDate("10/17/2019 22:32:00");`

<div><br /></div>

* **dateDiff**(datePart, date) or **diff**(datePart, date) / (instance)

   Compares two dates and determines the **datePart** difference between the two. Will round down to the nearest whole **datePart**.

   `myDate.dateDiff("d", compareDate);` - The difference in days between two dates.

   `myDate.diff("h", compareDate);` - The difference in hours between two dates.

<div><br /></div>

* **day**() / (instance)

   Returns the day of the month. (1 - 31)

   `myDate.day();`

<div><br /></div>

* **dayOfWeek**() / (instance)

   Returns the day of the week. (1 - 7)

   `myDate.dayOfWeek();`

<div><br /></div>

* **dayOfWeekAsString**(dayOfWeek, abbreviate) / (instance)
   * **dayOfWeek** - (1 - 7) will override the current date.
   * **abbreviate** - (true or false) determines if it should return the abbreviated version of the string.

   Returns the day of the week as a string. (Monday - Sunday or Mon - Sun)

   `myDate.dayOfWeekAsString();`

<div><br /></div>

* **dayOfYear**() / (instance)

   Returns the day of the year. (1 - 365)

   `myDate.dayOfYear();`

<div><br /></div>

* **daysInMonth**(year, month) / (instance)
   * **year** - Overrides the year in the current date.
   * **month** - Overrides the month in the current date.

   Returns the total days in a given month. (1 - 31)

   `myDate.daysInMonth();`

<div><br /></div>

* **daySuffix**() / (instance)

   Returns the suffix for the day of the month. (st, nd, rd, th)

   `myDay = myDate.day() + myDate.daySuffix();`

<div><br /></div>

* **formatDate**(mask) / (instance)
   * **mask** - The mask to use in formatting the date.

   Returns the mask with the appropriate date segments replaced.

   `myDate.formatDate("yyyy-mm-dd");  // 2019-03-04`

<div><br /></div>

* **format**(mask) or **formatDateTime**(mask) / (instance)
   * **mask** - The mask to use in formatting the date. Defaults to (yyyy-mm-dd hh:mm:ss).

   Returns the mask with the appropriate date segments replaced.

   `myDate.format();  // 2019-03-04 02:00:00`

<div><br /></div>

* **formatTime**(mask) / (instance)
   * **mask** - The mask to use in formatting the time.

   Returns the mask with the appropriate time segments replaced.

   `myDate.formatTime("HH:mm");  // 23:04`

<div><br /></div>

* **hour**(twentyFourHour) / (instance)
   * **twentyFourHour** - Determines whether to return (false: 1 - 12) or (true: 0 - 23). Defaults to (true).

   Returns the hour of the day.

   `myDate.hour();`

<div><br /></div>

* **isDate**(date) / (both)
   * **date** - A date to test and override the current date.

   Tests to see if a variables is an instance of Date and is not NaN.

   `Date.isDate(myDate);`

   `myDate.isDate();`

<div><br /></div>

* **millisecond**() / (instance)

   Returns the milliseconds of the current date. (0 - 999)

   `myDate.millisecond();`

<div><br /></div>

* **minute**() / (instance)

   Returns the minute of the current date. (0 - 59)

   `myDate.minute();`

<div><br /></div>

* **month**() / (instance)

   Returns the month of the current date. (1 - 12)

   `myDate.month();`

<div><br /></div>

* **monthAsString**(month, abbreviate) / (instance)
   * **month** - A month to override the current month. (1 - 12)
   * **abbreviate** - Whether to abbreviate (true: Jan - Dec) or not (false: January - December). Default is (false).

   Returns the month as a string.

   `myDate.monthAsString();`

   `myDate.monthAsString(null, true);`

   `myDate.monthAsString(11);`

<div><br /></div>

* **second**() / (instance)

   Returns the second of the current date. (0 - 59)

   `myDate.second();`

<div><br /></div>

* **setDateTime**(datetime) / (instance)
   * **datetime** - The datetime string to use to set the current date object. Expected format (yyyy-mm-dd HH:mm:ss).

   Sets the current date object to the datetime that is given.

   `myDate.setDateTime("2019-03-04 02:00:00");`

<div><br /></div>

* **year**() / (instance)

   Returns the year of the current date. (Ex: 2019)

   `myDate.year();`