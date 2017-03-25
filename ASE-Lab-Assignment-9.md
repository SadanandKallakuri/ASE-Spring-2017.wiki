<h1 align="center"><b>Lab Assignment 9</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

### <b><u> Objective:</u></b><br>
 Using Node.js Express Framework, the below tasks are achieved.<br/>
1. Create a Private REST service that is Mashup of at least two public REST services.<br/>
2. Use this private web service in your web/mobile/hybrid application<br/>
3. Try to use a different web service and create some good use case<br/>
4. Application should have good UI/UX. <br/>
<h3><b><u>Software/Tools Used</u></b></h3>
Webstorm, Angular JS, Node JS, HTML, CSS, Bootstrap

<h3><b><u>API's Used</u></b></h3>
REST Countries API<br>
OpenWeatherMap API<br>
<h3><b><u>Application Description</u></b></h3>
The application is about creating Private REST Service using Mash up of two public service i.e. REST Countries API and OpenWeatherMap API.<br><br>
<h3><b>REST Countries API:</b></h3>
Using this API, the details of a Country is returned in JSON. The returned values of latitude and longitudes are then sent to the other api used in the application, OpenWeatherMap. JSON Objects/Arrays used from this API are Name,Capital,Region,Population and Currency.<br>
Below image shows the details retrieved from the above API for the country ARGENTINA.<br><br> 
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/argenjson.PNG" width="650"/>. <br><br>
<h3><b>OpenWeatherMap API:</b></h3>
Using the latitude and longitude results, from the above API the current weather in that area of the are displayed. JSON Objects/Arrays used here are Condition,Temperature,Pressure and Humidity.<br>
Below image shows the climatic conditions of the place with latitude=65 and longitude=105.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/weatherjson.PNG" width="650"/>. <br><br>
<h3><b>Mashup Description:</b></h3>
Using the JSON Objects/Arrays from the above two services, a new JSON is created which combines all the above mentioned JSON Objects/Arrays into a single JSON.<br>
The code implementing above is shown in below picture.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/MashUp.jpg" width="650"/>. <br><br>
The above created custom service is used for retrieving data for many countries. Some of the examples are shown below.<br>
JSON data retrieved using above service for Argentina is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/mashuparg.PNG" width="650"/>. <br><br>
JSON data retrieved using above service for Australia is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/mashupaus.PNG" width="650"/>. <br><br>
JSON data retrieved using above service for United Kingdom is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/mashupuk.PNG" width="650"/>. <br><br>
JSON data retrieved using above service for New Zealand is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/mashupnz.PNG" width="650"/>. <br><br>
JSON data retrieved using above service for South Africa is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/mashupsa.PNG" width="650"/>. <br><br>
Used the above custom private service in web application <b>WEATHER HERE</b> . AngularJS,HTML and CSS are used to Parse and Display the JSON and to create a good UI. UI was carefully developed to provide clear visibility as well as to attract Users to use the Application.<br>
The code implementing the parse is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/jsparse.PNG" width="650"/>. <br><br>
The home page of <b>WEATHER HERE</b> is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/home.PNG" width="650"/>. <br><br>
Here the user can enter country of his choice to find its details and the corresponding weather conditions of that location.<br>
The application's response for country Argentina is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/apparg.PNG" width="650"/>. <br><br>
As we can see, the results from both api's are displayed indicating successful mashup. Some of the application's screens for other countries are shown below.<br>
The application's response for country Australia is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/appaus.PNG" width="650"/>. <br><br>
The application's response for country United Kingdom is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/appuk.PNG" width="650"/>. <br><br>
The application's response for country New Zealand is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/appnz.PNG" width="650"/>. <br><br>
The application's response for country South Africa is shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%209-%20Rest%20Services/documentation/appsa.PNG" width="650"/>. <br><br>

 
 







