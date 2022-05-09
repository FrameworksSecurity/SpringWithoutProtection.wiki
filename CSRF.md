_In this section, you will learn how to make an unauthorized POST petition from any external web pages, programs, or mobile apps to this application (MVCBlogSpring)._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8080_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/gZfZmnn"><img src="https://i.ibb.co/Kxfxb11/springxssunpro1.png" alt="springxssunpro1" border="0"></a>

4. Write whatever you want (Both post title and post description fields are both required) and click on "Submit".

<a href="https://ibb.co/wSY1h0F"><img src="https://i.ibb.co/dP7y4Ww/ccc11.jpg" alt="ccc11" border="0"></a>

**_You just check that the application works normally._**

## Postman

_In the previous section, you added a post successfully but it's necessary to check that the last form will be the **only** option to add a post by forbidding to add information from other sources like web pages or mobile apps to do it. So you're going to add a post from an external app, in this case, you can use the **Postman** program._

1. Download and Install it: **https://www.postman.com/downloads/**.

2. Change HTTP Method (By Clicking) from "**GET**" to "**POST**".

<a href="https://ibb.co/QMPRh23"><img src="https://i.ibb.co/L1xWBLX/csrf1.png" alt="csrf1" border="0"></a>

3. Copy the following URL on the _"Request URL" field._ 

`http://127.0.0.1:8080/posts/save`

<a href="https://ibb.co/DkW0Zdb"><img src="https://i.ibb.co/2PhGTJ6/springcsrfunpro1.png" alt="springcsrfunpro1" border="0"></a>

4. Click on the "Body" tab, then click on "form-data".

<a href="https://ibb.co/0ZgYvzy"><img src="https://i.ibb.co/P4710VG/springcsrfunpro22.png" alt="springcsrfunpro22" border="0"></a>

5. Write "title" and "description" on the **KEY** Fields, write whatever you want on the **VALUE** fields, and click on the "Send" button.

<a href="https://ibb.co/KV01qGH"><img src="https://i.ibb.co/ygf3yRJ/springcsrfunpro4.png" alt="springcsrfunpro4" border="0"></a>

6. You'll see a status code **200:OK**, which means the HTTP request was accepted

<a href="https://ibb.co/VxKf0KL"><img src="https://i.ibb.co/w7v5Zvd/springcsrfunpro5.png" alt="springcsrfunpro5" border="0"></a>

## Checking HTTP request

1. After sending the request, go back to http://127.0.0.1:8080/posts. 

<a href="https://ibb.co/KW8CR2H"><img src="https://i.ibb.co/2dpXmvB/pruebahacked.jpg" alt="pruebahacked" border="0"></a>

_As you can see, the data was saved, which indicates you were able to send information through an external app besides the application's form, which means there's a CSRF vulnerability because you were not supposed to do it._

2. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_2a. Expand "**blog.**"_

_2b. Expand "**blog_spring.**"_

_2c. Click on "**post.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/MsBcBWg/springxssunpro3.png" alt="springxssunpro3" border="0"></a>

<a href="https://ibb.co/GpDpN8P"><img src="https://i.ibb.co/yPCP7Zs/springcsrfunpro6.png" alt="springcsrfunpro6" border="0"></a>

**_Now you can see the data added from the external app, which indicates there's a CSRF vulnerability._**

## CSRF Vulnerability 

Spring Boot doesn't use to come with automatical protection against CSRF attacks, so you need to install specialized libraries, add files, dependencies, etc... if you want to see the protection, go to [CSRF Protection Spring Boot](https://github.com/FrameworksSecurity/SpringWithProtection/wiki/CSRF).