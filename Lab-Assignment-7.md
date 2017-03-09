<h1 align="center"><b>Lab Assignment 7</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

##<b><u> Objective:</u></b><br>
The main aim of this tutorial is to develop a mashup application in Ionic Framework using two APIs and also to write unit test cases for the developed application using Karma/Jasmine. The application should contain Login,Register and Home page.
Also, create a mobile application related to the project.<br><br>
<h3><b><u>About Ionic:</u></b></h3>
Ionic is open source framework used for developing mobile applications. It provides tools and services for building mobile UI with native look and feel. Ionic framework needs native wrapper to be able to run on mobile devices.Ionic is front end HTML framework built on top of AngularJS and Cordova.

Ionic application can be deployed on web using **ionic serve** command. On android device using **ionic emulate android** command.

<h3><b><u>Softwares/Languages Used:</u></b></h3> 

Ionic, WebStorm, Karma, Jasmine, Brackets, Angular JS, HTML, CSS<br><br>
<h3><b><u>APIs Used:</u></b></h3> 

Google Geocoding API, OpenWeatherMap API, Foursquare API <br><br>
<h3><b><u>Description:</u></b></h3>
**CineGo!** is a user-friendly application, used for searching cinemas at a user-provided location. The application also returns the address of the selected cinemas, along with the corresponding weather information.This application contains mainly Login and Registration Page, Home Page where user can search for multiplexes. The in-detail view of application is explained below. <br><br>
<h4><b><u>Wireframes:</u></b></h4>
These are the wireframes for the landing page, login page and register page used in our application.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/WireframeLanding.png" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/WireframeLogin.png" alt="Android" height=500px hspace="30"  /><br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/WireframeRegister.png" height=500px /></div><br><br>
Below images show the landing and login pages of the application, where the user has the options to either login into the application or to register. Once the user clicks on Login button he will be redirected to Login page, where user has to enter email id or password for successful login. Both web and android views are shown below.<br><br>
<b>Web View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/LandingWeb.JPG" height=500px ><br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/LoginWeb.JPG" height=500px  /><br><br></div>
<b>Android View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/LandingAndroid.JPG" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/LoginAndroid.JPG" alt="Android" height=500px hspace="30"  /></div><br><br>
In the sidebar menu, options such as login, change password and profile picture along with other settings are provided for the user.<br><br>
<b>Web View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/SidebarLandWeb.JPG" height=500px ><br><br></div>

<b>Android View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/SidebarLandAndroid.JPG" alt="Android" height=500px ></div><br><br>
New users can register from home page or login page using the **(New Users Register Here)** button. The user has to give his name, username, password along with the email id for successful user creation.<br><br>
<b>Web View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/RegisterWeb.JPG" height=500px ></div><br><br>
<b>Android View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/registerAndroid.JPG"  height=500px ></div><br><br>
Once the user successfully logs in, he is redirected to the home page, where user enters a city name and markers will be displayed on the map corresponding to the cinema's location.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/MapsKansasWeb.JPG" height=500px ></div><br><br>
When the users clicks on the marker, that cinema's name, address along with temperature and weather conditions are displayed as shown below.<br><br>
<b>Web View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/KansasAddWeb2.JPG" height=500px ></div><br><br>
<b>Android View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/KansasAddAndroid3.JPG"  height=500px ></div><br><br>
Autocomplete feature has also been incorporated into the application.<br><br> 
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/AutocompleteWeb.JPG" height=500px ></div><br><br>
Below images show another working example of the app.<br><br>
<b>Web View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/TexasMapsWeb.JPG" height=500px ></div><br><br>
<b>Android View:</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/TexasMapsAndroid.JPG"  height=500px ></div><br><br>
The below are few test cases that are executed on the application using Karma.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%207%20-%20Ionic%20Framework/documentation/TestCases.jpg" "alt="Android"><br><br>
<img src="https://github.com/cmoulika009/ASE-Lab-Assignments/blob/master/Lab-5-Ionic-Framework/Documentation/karma.JPG" "alt="Android">
<h3><b><u>References</u></b></h3>
ASE Tutorial-5

<a href="http://stackoverflow.com">http://stackoverflow.com</a> 

<a href="http://www.tutorialspoint.com/ionic/">http://www.tutorialspoint.com/ionic/</a>

<a href="http://ionicframework.com/">http://ionicframework.com/</a>













  

