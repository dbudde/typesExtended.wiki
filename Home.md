**typesExtended** is a library that extends the base Javascript types by adding helper methods to the base types safely. The base types are first examined to see if a method already exists and if it does not exist, then the method is added.

# Static vs Instance
Each method that is added to a base type can be **static** based, **instance** based, or both. A static based method means that you do not need an instance of the object in order to run the method. The method can be called like:

`*Boolean.doSomething();*`

An instance based method on the other hand can only be called on an instance of a type:

`*var myNum = Number(1);*`

`*myNum.doSomething();*`

# Boolean
* **toBoolean()** / (static)

   Converts the following into a Boolean. String case does not matter. (true, false, "true", "false", 0, 1, "0", "1", "Yes", "No)

   Ex: `Boolean.toBoolean("Yes");`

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

* **addDays**(days) / (instance)

   Adds the number days given to the date. Convenience method for **add()**.

   `myDate.addDays(24);`

* **convertToDate**(dateString) / (both)

   Converts multiple date string formats to a Date object. (2019-01-22, 2019-01-22 19:23:33, 2/5/2019, 10/17/2019 22:32:00) 

   `myDate.convertToDate("10/17/2019 22:32:00");`

* **dateDiff**(datePart, date) or **diff**(datePart, date) / (instance)

   Compares two dates and determines the **datePart** difference between the two. Will round down to the nearest whole **datePart**.

   `myDate.dateDiff("d", compareDate)` - The difference in days between two dates.

   `myDate.diff("h", compareDate)` - The difference in hours between two dates.




