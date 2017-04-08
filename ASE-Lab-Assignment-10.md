<h1 align="center"><b>Lab Assignment 10</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

### <b><u> Objective:</u></b><br>
1.Create	REST	services	for	CRUD	operation	in	MongoDB2.<br>Use	this	REST	services	and	create	Web	Application	which	should	have	following	features:<br>•User	can	sign	up	or	login<br>•After	signup/login,	in	next	page	display	all	the	users	and	details	of	user<br>•Provide	options	for	update	or	delete	user	data3.<br>Deploy	your	application	on	to	Amazon	instance	and	share the url.<br><br>
### MongoDB CRUDE Operation
CRUD stands for create, read, update, and delete. These terms are the foundation for all interactions with the database. An
introduction to the MongoDB data model as well as queries and data manipulations. The core documentation of query and
data manipulation.
A main page has been created with a login and register button.The user will be redirected to corresponding pages based on his choice.<br>
### Main Page Screenshot:<br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/landing.JPG" width="650"/>. <br><br>
If the user clicks the login page he will be redirected to login page.
### Login Page Screenshot:<br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/login.JPG" width="650"/>. <br><br>
The user will enter the username and password.And the details are stored in the MongoDB<br>
Next the user clicks the register page and he is directed to the register page.<br><br>

<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/register.JPG" width="650"/>. <br><br>
Then the user will enter the details that needs to be stored.Then the details will be added to the mongodb.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/mongo.JPG" width="650"/>. <br><br>
After sucessfully registration the user will be directed to the home page where a table is displayed to show the added details in the registration page.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/users.JPG" width="650"/>. <br><br>
Next the user can update the tuples in the table based on the First Name which is considered as an unique id and the updated tuples are reflected in the tuple.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/update1.JPG" width="650"/>. <br><br>
A sucessful update will give the below screenshots and will be reflected back in the table.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/upsucc.JPG" width="650"/>. <br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/updatedsuccs.JPG" width="650"/>. <br><br>
Next Similarly the user can delete a tuple based on the name.Here the name test is specified.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/del1.JPG" width="650"/>. <br><br>
After successful operation the entire tuple is deleted.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/succdel.JPG" width="650"/>. <br><br>
Now after the successful operation the tuple isnt available in the table.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/deletedsuccessful.JPG" width="650"/>. <br><br>
AWS Deployment.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/LAB%2010-%20MONGO%20CRUD/documentation/aws.JPG" width="650"/>. <br><br>

