_In this section, you will learn how to hack a Database through a post-type application by using a malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8080_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/gZfZmnn"><img src="https://i.ibb.co/Kxfxb11/springxssunpro1.png" alt="springxssunpro1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE post RENAME hacked; (SELECT * FROM post where '1'='1`

<a href="https://ibb.co/4mMs037"><img src="https://i.ibb.co/tmcZ1F4/Spring-1.jpg" alt="Spring-1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/LgdzmSg"><img src="https://i.ibb.co/rp2GYkp/Spring-1-unprotected.jpg" alt="Spring-1-unprotected" border="0"></a>

5.5 If you check the CLI (Command-Line Interface) where the WA was executed you'll see this:

<a href="https://ibb.co/Fx6d3Hp"><img src="https://i.ibb.co/3r1PdRK/Spring-1-5-unprotectedpng.png" alt="Spring-1-5-unprotectedpng" border="0"></a>

As you can see, there was an error in saving the data because the Web Application has shown that table "**post**" doesn't exist, because you had entered a SQL query to change the "post" name to "hacked", this is a big and risky problem because the information was saved there before, by entering that SQL query you had made unable to save information from POSTS section.

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_spring.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/3NChQwm/Spring-2-unprotected.jpg" alt="Spring-2-unprotected" border="0"></a>

_**The table "post" has been changed to "hacked".**_

_2. Click on "**hacked**" table._

<a href="https://ibb.co/Ht9F2w4"><img src="https://i.ibb.co/D9jVbcW/Spring-3-unprotected.jpg" alt="Spring-3-unprotected" border="0"></a>

**_You just see the data on Description Field is empty, which means that the SQL query that you had sent from the form was executed and altered the database structure. Now it's time to change the table name manually._**

3. Click on the "Operations" tab.

<a href="https://ibb.co/VgXtTWp"><img src="https://i.ibb.co/QPsfMFj/sqlinjectionunprotected4.png" alt="sqlinjectionunprotected4" border="0"></a>

4. Scroll down until you see "**Table Options**", change the name "hacked" to "**post**" and click on the "Go" button.

<a href="https://ibb.co/MZLLf3y"><img src="https://i.ibb.co/VJ88xP0/Spring-5-unprotectedpng.png" alt="Spring-5-unprotectedpng" border="0"></a>

_Now you have fixed the problem with the table name, check the database "**blog_spring**" or go to "http://127.0.0.1:8080/posts"._

## SQL Injection Vulnerability

For this project, we used a library named _java.sql.Connection_ to establish a Database Connection and added a feature in that Connection called _allowMultiQueries=true_. [src-> main-> resources-> application.properties (Line 2)](https://github.com/FrameworksSecurity/SpringWithoutProtection/blob/master/src/main/resources/application.properties).

<a href="https://ibb.co/FJ9LrQV"><img src="https://i.ibb.co/tcSTG0X/Spring-6-unprotectedpng.png" alt="Spring-6-unprotectedpng" border="0"></a>

Next, we used the methods _createStatement()_ and _executeUpdate()_ to save data. you can check it on [src-> main-> java-> com-> mvcblogs-> blog-> controllers-> PostController.java-> (Line 85)](https://github.com/FrameworksSecurity/SpringWithoutProtection/blob/master/src/main/java/com/mvcblogs/blog/controllers/PostController.java).

<a href="https://ibb.co/Wn59V1p"><img src="https://i.ibb.co/PxjpD8z/Spring-7-unprotectedpng.png" alt="Spring-7-unprotectedpng" border="0"></a>