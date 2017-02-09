# Lab Assignment 3

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

<b><u>Objective:</b></u><br><br>
<b>1. Create Login to your application using Social login by using any of the OAuth 2.0 Service from Social Networking Service Providers like (Facebook, Google, LinkedIn, Yahoo, Twitter, Instagram, etc.)</b><br><br>
<b><u>API's Used:</b></u><br>
<b>Social Login:</b> Facebook API, Google API.<br>
<b>Mashup:</b> Google Geocode API, Here API, Alchemy Sentiment Analysis API .<br><br>
<b><u>Languages Used:</b></u><br>
Webstorm, HTML, CSS, JavaScript, Angular JS<br><br>
<b><u>App Description:</b></u><br>
* Initially a home page is displayed, where the user can either login or register.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Home.png"  height 600 /><br><br>
* On clicking the Login/Register button the user is re-directed to the login page of our application.<br>
* In this page, the user can login or signup, if he is a new user.
* Here, the user can login to the application using his credential, upon which he will be redirected to the home page of the application<br>
* New users can register into the application by filling the necessary details.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Login.png"  height 600 /><br><br>
<b><u>OAuth Social Login:</b></u><br>
* In our application, we have also included other various ways for the user to login, such as by Facebook, Google+ and Twitter logins.<br>
* The user can login to the application by giving his corresponding ids and passwords associated with his social networking sites.<br>
* To do this, a developer account is created in facebook, google and twitter, upon which, client ids and secret keys are generated.<br>
* These id's are appended in Facebook API, Google API URL, helping us in implementing social login.<br>
* While creating the developer account,the redirect URL also need to be specified, which will be the destination page that is redirected once the user successfully logs in.<br>
* In the login page, when the user hits on log in with facebook button, the facebook login page will pop-up, where he can give his details to login to the application.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Oauth.png"  height 600 /><br><br>
* On successful login he is re-directed to the home page of our application.<br><br>
<b>2. Create a Mashup application using at least Two Web Services.<b><br>
* In this application, three apis's have been used, those are Google Geocode api, Here api and the Alchemy Sentiment Analysis api.<br>
* The <b>Here API</b> is used to get list of universities, list of parks in a location (set by the user) along with some  information about each of the results retrieved. The here api only accepts the latitude and longitude details for a place, not the location name, hence google geocode api is used to translate the location entered by the user into latitude and longitude information, which is then passed to here api to get the desired results.<br> 
* The <b>Alchemy Sentiment Analysis API</b> is used to retrieve sentiment of a text passed to it. In our application the results retrieved from here api are sent for sentiment analysis.<br>
* The <b>Google Geocode API,/b> is used to get the latitude and longitude details of the place selected by the user. The JSON data showing this is shown in below image.<br><br> 
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Geocode%20JSON.png"  height 600 /><br><br>
* As shown in the image, when we give New York, the corresponding latitude and logitude details are displayed.<br>
* These details are then passed to the here api, and when given a desired search query, it returns a list of results. This implementation in JSON format is shown in the below image.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Here%20Happy.png"  height 600 /><br><br>
* Then the results retrieved from the here api are sent to the Alchemy Sentiment Analysis api.This implementation in JSON format is shown in the below image.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Alchemy%20JSON.png"  height 600 /><br><br>
* Once, the user is successfully logged in to the application, he is re-directed to the home page of the application. The home page is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Enter.png"  height 600 /><br><br>
* In the home page, the user can enter his desired location, and his search query.<br>
* The results retrieved when the user enters Dallas in the location box and parks in the search button, are shown in the below image.<br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Parks%20sentiment.png"  height 600 /><br><br>
* Here, firstly the latitude and the longitude details of Dallas are displayed(using Google Geocode API), then the list of parks are displayed(using the Here API) and finally, the sentiment of each park is displayed(using Alchemy Sentiment Analysis API).<br>
* The results of some other search queries are also shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Happy%20Sentiment.png"  height 600 /><br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Universities%20Sentiment.png"  height 600 /><br><br>
<b>3. Design a good UI using a wireframe tool</b><br>
* <b>Welcome Page:</b> This is the wireframe for the home page used in our application. It has option for user to log inn or register, if they are new users.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Home%20wireframe.png"  height 600 /><br><br>
* <b>Login & Register Page:</b> This is the wireframe used for the login or register page of the application where the user can login using his credentials or can register into the application, if they are new users.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/Register%20Wireframe.png"  height 600 /><br><br> 
* Finally the code quality is checked in JSLint.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%203%20-%20Mashup%20Application/Documentation/JSLint.png"  height 600 /><br><br> 






 


 



