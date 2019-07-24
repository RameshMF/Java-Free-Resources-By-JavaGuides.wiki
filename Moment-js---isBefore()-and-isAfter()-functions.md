This post shows how to use isBefore() and isAfter() functions of moment.js library with an example.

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
We are using node js to demonstrates this example.

# Moment.js - isBefore() and isAfter() functions
The isBefore() and isAfter() functions can be used to determine if a date is before or after another date. In the example, we compare three dates using isBefore() and isAfter() functions.
```javascript
const moment = require('moment');

let d1 = moment("2019-07-19");
let d2 = moment("2019-07-20");
let d3 = moment("2019-07-22");

if (d1.isAfter(d2)) {

    console.log(`${d1.format('ll')} is after ${d2.format('ll')}`);
} else {

    console.log(`${d1.format('ll')} is before ${d2.format('ll')}`);
}

if (d2.isBefore(d3)) {

    console.log(`${d2.format('ll')} is before ${d3.format('ll')}`);
} else {

    console.log(`${d2.format('ll')} is after ${d3.format('ll')}`);
}
```
Run above JavaScript code with the following command:
```
C:\javascript\momentjs-demo>node test.js
Jul 19, 2019 is before Jul 20, 2019
Jul 20, 2019 is before Jul 22, 2019
```