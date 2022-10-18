_In this section, you will learn how to hack a Database through a post-type application by using a malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8080_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/gZfZmnn"><img src="https://i.ibb.co/Kxfxb11/springxssunpro1.png" alt="springxssunpro1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE post RENAME hacked; (SELECT * FROM post where '1'='1`

<a href="https://ibb.co/jfZKwfJ"><img src="https://i.ibb.co/W5p9z5V/Express-1.jpg" alt="Express-1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/6YTyNBG"><img src="https://i.ibb.co/qBcDx5h/Express-1-unprotected.jpg" alt="Express-1-unprotected" border="0"></a>

5.5 If you check the CLI (Command-Line Interface) where the WA was executed you'll see this:

<a href="https://ibb.co/SKwwYMx"><img src="https://i.ibb.co/7GttMZz/Express-1-5-unprotectedpng.png" alt="Express-1-5-unprotectedpng" border="0"></a>

As you can see, there was an error in saving the data because the Web Application has shown that table "**posts**" doesn't exist because you had entered a SQL query to change the "posts" name to "hacked", this is a big and risky problem because the information was saved there before, by entering that SQL query you had made unable to save information from POSTS section. If you try to refresh the page, you will see the same error "**A table was not found**".

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_express.**"_

<a href="https://ibb.co/rsfFbZ7"><img src="https://i.ibb.co/ySBdh8f/Express-2-unprotectedpng.png" alt="Express-2-unprotectedpng" border="0"></a>

_**The table "posts" has been changed to "hacked".**_

_2. Click on "**hacked**" table._

<a href="https://ibb.co/p2WT7bQ"><img src="https://i.ibb.co/kK3T75J/Express-3-unprotected.jpg" alt="Express-3-unprotected" border="0"></a>

**_You just see the data on Description Field is empty, which means that the SQL query that you had sent from the form was executed and altered the database structure. Now it's time to change the table name manually._**

3. Click on the "Operations" tab.

<a href="https://ibb.co/VgXtTWp"><img src="https://i.ibb.co/QPsfMFj/sqlinjectionunprotected4.png" alt="sqlinjectionunprotected4" border="0"></a>

4. Scroll down until you see "**Table Options**", change the name "hacked" to "**posts**" and click on the "Go" button.

<a href="https://ibb.co/2NSW1gP"><img src="https://i.ibb.co/KwDbpF7/Express-4-unprotectedpng.png" alt="Express-4-unprotectedpng" border="0"></a>

_Now you have fixed the problem with the table name, check the database "**blog_express**" or go to "http://127.0.0.1:8000/posts"._

## SQL Injection Vulnerability

Sequelize offers automatic protection against SQL Injection, but it may be vulnerable if we use Raw Expressions and configure the Database Connection. First, we add a feature on Database Connection called _multipleStatements:true_. [src-> db-> sequelize.ts-> (Line 14)](https://github.com/FrameworksSecurity/ExpressWithoutProtection/blob/master/src/db/sequelize.ts).

<a href="https://ibb.co/j3zcQsj"><img src="https://i.ibb.co/0YKg6vz/Express-5-unprotected.jpg" alt="Express-5-unprotected" border="0"></a>

Next, we used the method _sequelize.query()_ to save data. you can check it on [src-> controllers-> PostController.ts-> (Lines 49 and 50)](https://github.com/FrameworksSecurity/ExpressWithoutProtection/blob/master/src/controllers/PostController.ts).

<a href="https://ibb.co/C6nL6Ss"><img src="https://i.ibb.co/XDzHDGk/Express-6-unprotectedpng.png" alt="Express-6-unprotectedpng" border="0"></a>