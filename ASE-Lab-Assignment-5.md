<h1 align="center"><b>Lab Assignment 5</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

##<b><u> Objective:</u></b><br>
To create an android application for users signup, which will manage a user's profile such as First name, Last name, Image, Address etc. Image should be populated by using Camera or Gallery.Address should be populated using Location Manager. After Signup the home page should have a Map with Custom Marker i.e image from Signup form at current location.<br>
## <b><u> Software used:</u></b><br>
Android Studio, Google maps API.<br><br>
##<b><u> Description:</u></b><br>
On launching the application, a blank registration page is displayed for storing the user details.Also, the location will be auto populated after 20 sec. <br><br> 
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/App%20drawer.jpeg" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Login%20Page.jpeg" alt="Android" height=500px hspace="30"  /><br><br>
In this page, there are fields for storing the user details. Also, the user can add a photo. For this, he can either take a photo using the camera or choose an image from the gallery.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Photo%20options.jpeg" height="500" width="280" /></div><br><br>
If the user selects **Take Photo** then he can capture image using Camera as show below and the same will be stored in Local Storage also.<br><br>
<b>Code:</b><br>

                    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);<br><br>

<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Photo%20Correct.jpeg" height="500" width="280" /></div><br><br>
Once, the image is captured it will be displayed on the signup page. Here,the user can enter his details as shown below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Signup%20Camera1.jpeg" height="500" width="280" /></div><br><br>
If the **Choose from Library** is opted then the image can be selected from Gallery as shown below.<br><br>
<b>Code:</b><br>

                    Intent intent = new Intent(
                            Intent.ACTION_PICK,
                            android.provider.MediaStore.Images.Media.EXTERNAL_CONTENT_URI);<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Select%20from%20gallery.jpeg" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Select%20gallery2.jpeg" alt="Android" height=500px hspace="30"  /><br><br>
Once, the image is selected it will be displayed on the signup page. Here,the user can enter his details as shown below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Signup%20Gallery.jpeg" height="500" width="280" /></div><br><br>
After, adding the photo, inserting the user details and the address field been auto populated with current location, the user can hit on the <b>SIGN UP</b> button. Then the user will be redirected to Home page that contain Google Map with Marker at the Address selected in Signup page. Also at the marker the image that is selected during registration will be displayed as shown below. Location Manager is used to display the selected address on Google Maps based on Latitude and Longitude of the Address.<br><br>

<b>Code for Auto-Filling Address</b><br>

        locationManager = (LocationManager) this.getSystemService(Context.LOCATION_SERVICE);
        latitute = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER).getLatitude();
        longitude = locationManager.getLastKnownLocation(LocationManager.GPS_PROVIDER).getLongitude();<br><br>

The screenshots showing the markers as photos selected(using camera and selecting from gallery) in the registration pages are shown below.<br><br>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Marker%20on%20map%201.jpeg" alt="Android" height="500" >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%205-Android%20App%20Image%20and%20Map/Documentation/Marker%20map%20gallery.jpeg" alt="Android" height="500" hspace="30"/><br><br>
<h2><b><u> References:</u></b><br></h2>
Lab tutorial 5.<br>
https://console.developers.google.com<br>
http://stackoverflow.com">http://stackoverflow.com/<br>


   
