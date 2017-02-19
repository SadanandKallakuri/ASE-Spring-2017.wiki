<h1 align="center"><b>Lab Assignment 4</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

##<b><u> Objective:</u></b><br>
To develop an android application using Android Studio that uses an API. And this app should have a login page, registration page and on successful login it must take the user to the application interaction page.<br><br>
##<b><u> Android:</u></b><br>
Android is a mobile operating system developed by Google, based on the Linux kernel and designed primarily for touchscreen mobile devices such as smartphones and tablets.It offers a unified approach to development of applications for mobile devices and these applications should be able to run on different devices.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/android.jpg"  height 200 /></div><br><br>
##<b><u> Software used:</u></b><br>
Android Studio,java.<br><br>
### <b>Android Studio:</b><br>
Android Studio is the official integrated development environment (IDE) for Android platform development.It is available for download on Windows, Mac OS X and Linux and replaced Eclipse Android Development Tools (ADT) as Google's primary IDE for native Android application development.<br><br>
Features:<br>
Gradle-based build support.<br>
Support for building Android Wear apps.<br>
An Android Virtual Device that is used to run and debug apps.<br>
Template-based wizards to create common Android designs and components.<br>
A rich layout editor that allows users to drag-and-drop UI components, option to preview layouts on multiple screen configurations.<br><br>
##<b><u> API used:</u></b><br>
Clarifai API.<br><br>
### <b>Clarifai</b><br>
Clarifai is a self-service API that allows developers to make audio and video files actionable via search, extracted keywords, and topics. The Clarifai API provides a RESTful API to extract knowledge from audio and video content and is building the bridge for audio and video to become just as searchable as textual information. Clarifai automatically tags all your images and video so you can quickly organize, manage, and search through your content. It can also be used to find content by visual similarity, keyword tag, or a combination of both so you can serve powerful image-based recommendations and related content in real-time.<br><br>
##<b><u> Description:</u></b><br>
* This android application retrieves all the information about an image, that has been uploaded by the user.<br>
* The app uses Clarifai api to extract all the information embedded in the image.<br>
* The application can be launched on clicking on the app icon in our phone.The user must give permissions to allow the app to access his photos, whenever the popup indicating the same comes up.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/App.jpg"  height="500" width="280" /></div><br><br>
<h2><b><u>Login:</u></b><br>
* Below image shows the login page of the application.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Login.png"  height="500" width="280" /></div><br><br>
* In this page the user can log into the application using their credentials. New users have the option to register by clicking the sign up button.<br><br>
<h2><b><u>Registration:</u></b><br>
* Below image shows the registration page of the application.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Signup.png"  height="500" width="280" /></div><br><br>
* In the registration page, if the entered passwords do not match, a popup message will be displayed , as shown below.<br><br>.
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Pwds.png"  height="500" width="280" /></div><br><br>
* We have filled the user information as shown above in the registration page and using these info we can login to our application.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Login%20entry.png"  height="500" width="280" /></div><br><br>
* On successful login, we are redirected to the home page of our application.<br><br>
<h2><b><u>Image Recognition:</u></b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Upload1.png"  height="500" width="280" /></div><br><br>
* In this screen, the user can upload a image of his choice by clicking the button on the bottom-right corner.<br><br>
* The user has the option to choose the image from his gallery.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Select%20pic.png" height="500" width="280" /></div><br><br>
* Once the image is uploaded all the information is extracted and displayed in the form of a list.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Panda%201.png" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Panda%202.png" alt="Android" height=500px hspace="30"  />
* When we upload image of pandas, information related to it such as mammal, nature , wildlife and endangered are displayed along with their respective index.<br><br>
* The results for some other random images are shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Rocket%201.png" alt="Android" height="500" >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Rocket%202.png" alt="Android" height="500" hspace="30"/><br><br>
Similarly the recognization is done for Gandhi and for a mathematical picture.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Gandhi.png" alt="Android" height="500" />
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/Math.png" alt="Android" height="500" hspace="30" /></h3><br><br>
<h2><b><u> SQL Lite Database:</u></b><br></h2>
SQLite  is a relational database management system contained in a C programming library. In contrast to many other database management systems, SQLite is not a client–server database engine. Rather, it is embedded into the end program.
SQLite is ACID-compliant and implements most of the SQL standard, using a dynamically and weakly typed SQL syntax that does not guarantee the domain integrity.
SQLite is a popular choice as embedded database software for local/client storage in application software such as web browsers. It is arguably the most widely deployed database engine, as it is used today by several widespread browsers, operating systems, and embedded systems (such as mobile phones), among others. SQLite has bindings to many programming languages.<br>
* I have used the SQLite database for storing the details of the users, so that only registered users can use the app. A sample code snippet is shown below.<br><br> 
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%204-Android%20Application/Documentation/SQLite.png" height="600"/><br><br>
<h2><b><u> References:</u></b><br></h2>
Lab tutorial 4.<br>
https://www.clarifai.com/<br>
https://www.youtube.com/watch?v=NT1qxmqH1eM<br>




