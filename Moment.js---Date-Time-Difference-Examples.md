This post shows how to calculate the difference between two DateTime objects in JavaScript with Moment.js module.

# moment.js
The moment.js is a lightweight JavaScript date library for parsing, validating, manipulating, and formatting dates.

Read more at the official documentation https://momentjs.com/

# Setting up Moment.js

Different ways we can set up the moment.js for your project.
## 1. Include moment.js in Script tag
We can directly include moment.js inside the script tag and start working with MomentJS. 
```javascript
<script src="https://MomentJS.com/downloads/moment.js"></script> 
```
## 2. Using Node.js
If you are opting for this method, make sure you have Node.js and npm installed on your system. You can use the following command to install MomentJS −
```
npm install moment
```
Create a JavaScript file named "test.js" and add the following code to it:
```
var moment = require('moment');
var a = moment().toString();
console.log(a);
```
Now, in the command prompt, run the command node test.js as shown in the below output −
```
C:\javascript\momentjs-demo>node test.js
Wed Jul 24 2019 17:12:22 GMT+0530
```
We are using node js to demonstrates these tutorial examples.
# Moment.js calculating DateTime difference
With the diff() function, we can calculate the difference between two DateTime objects.

Example: Create a JavaScript file named "date-difference.js" file and add the following code to it:
```javascript
const moment = require('moment');

let d1 = moment('2019-07-20');
let d2 = moment('2019-07-24');

let days = d2.diff(d1, 'days');
console.log(`Difference in days: ${days}`);

let hours = d2.diff(d1, 'hours');
console.log(`Difference in hours: ${hours}`);
```
Run above JavaScript code with the following command:
```
C:\javascript\momentjs-demo>node date-difference.js
Difference in days: 4
Difference in hours: 96
```
The above example calculates the difference between two moment objects in days and hours:
```javascript
let days = d2.diff(d1, 'days');
```