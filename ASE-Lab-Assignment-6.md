<h1 align="center"><b>Lab Assignment 6</b></h1>

<i> Name : Sadanand Kallakuri<br>
    Class id : 37<br></i>
<hr><br>

##<b><u> Objective:</u></b><br><br>
<b>1)Develop a Cardboard App: 360 Video Viewer with an additional feature such as spatial audio, head tracking, user input event handling or game.</b><br><br>
### <b>Google Cardboard:</b><br><br>
Google Cardboard is a virtual reality platform developed by Google for use with a head mount for a smartphone. Named for its fold-out cardboard viewer, the platform is intended as a low-cost system to encourage interest and development in VR applications.Users can either build their own viewer from simple, low-cost components using specifications published by Google, or purchase a pre-manufactured one. To use the platform, users run Cardboard-compatible applications on their phone, place the phone into the back of the viewer, and view content through the lenses.The Cardboard software development kit (SDK) is available for the Android and iOS operating systems, the SDK's VR View allows developers to embed VR content on the web as well as in their mobile apps.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/cardboard1.jpg" height="300" width="500" /></div><br><br>
### <b>Treasure Hunt Game:</b><br><br>
Treasure Hunt, is a Virtual Reality app which works with any VR viewer and uses touch events to interact with the system. Treasure Hunt requires the target machine to be running KitKat or newer verisons.
Here, we extend the GvrActivity, GvrActivity is the starting point for coding an app using the Google VR SDK. It is the base activity that provides easy integration with Google VR devices. It exposes events to interact with the VR environment and handles many of the details commonly required when creating an activity for VR rendering.Cardboard viewers include a trigger button which uses a touch simulator. When you pull the trigger, the viewer touches your phone's screen. These trigger events are detected by the Google VR SDK for you.<br><br>
<b>Screenshot of the page when the game is first opened.</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/1.png" height="300" width="500" /></div><br><br>
<b>Screenshots of the game when the player searches for the treasure.</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/4.png" alt="Android" height=300px width=450px>
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/5.png" alt="Android" height=300px width=450px hspace="30"  /></div><br><br>
<b>Screenshots of game when player successfully finds the treasure.</b><br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/3.png" alt="Android" height=300px width=400px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/6.png" alt="Android" height=300px width=400px hspace="30"  /></div><br><br>
As shown in the screenshots, when the treasure is successfully found, its color changes to yellow.<br><br>
<b>2) Create an innovative application and deploy it on smart watch emulator.</b><br><br>
### <b>Smart Watch:</b><br><br>
A smartwatch is a computerized wristwatch with functionality that goes beyond timekeeping. Today, smartwatches are effectively wearable computers. Some models, also called 'watch phones', feature full mobile phone capability, and can make or answer phone calls or text messages.Software may include digital maps, schedulers and personal organizers, calculators, and various kinds of watch faces. The watch may communicate with external devices such as sensors, wireless headsets, or a heads-up display. A smartwatch may collect information from internal or external sensors and it may control, or retrieve data from, other instruments or computers. It may support wireless technologies like Bluetooth, Wi-Fi, and GPS. The smart watch serves as a front end for a remote system such as a smartphone, communicating with the smartphone using various wireless technologies.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/sw1.jpg" height="300" width="500" /></div><br><br>
### <b>Android Wear:</b><br><br>
Android Wear is a version of Google's Android operating system designed for smartwatches and other wearables. By pairing with mobile phones running Android version 4.3 or newer, or iOS version 8.2 or newer with limited support from Google's pairing application, Android Wear integrates Google Now technology and mobile notifications into a smartwatch form factor. It also adds the ability to download applications from the Google Play Store. Android Wear supports Bluetooth, Wi-Fi, 3G and LTE connectivity, as well as a range of features and applications.<br><br>
### <b>Byte Converter:</b><br><br>
For this assignment, I have created an android application for converting bytes into nibbles. The screenshots of the application on the android device are provided below.<br><br> 
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/App%20Drawer.jpeg" alt="Android" height=500px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/App1.jpeg" alt="Android" height=500px hspace="30"  /></div><br><br>
Here, the user enters the byte value, which he desires to convert, and when he hits the convert button, the converted value is sent to the smart watch and displayed there.<br><br>
In this application, a smart watch emulator is created using AVD Manager. The below image shows the emulator.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/Smart%20Watch%201.png" height="300" width="300" /></div><br><br>
The emulator is connected to the android device, using Android Wear application in the device. A connection is established using the command in the command line in the folder, whose path is retrieved from the sdk manager:<br><br>
<div align="center"><b>adb -d forward tcp:5601 tcp:5601</b></div> <br>
 The screenshots showing the working of Byte Converter app are provided below.<br><br>
<div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/App2.jpeg" alt="Android" height=300px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/Smart%20watch%203.png" alt="Android" height=300px hspace="30"  /></div><br><br>
As, shown above, when we give 5 as byte value in our device, the corresponding nibble value is displayed on the smart watch emulator.<br><br>
The screenshots of the app, when we give bytes value as 15, are provided below.<br><br>
 <div align="center">
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/App 3.jpeg" alt="Android" height=300px >
<img src="https://github.com/SadanandKallakuri/ASE-Spring-2017/blob/master/Lab%206-Google%20Cardboard%20and%20Smart%20Watch/documentation/Smart%20Watch%202.png" alt="Android" height=300px hspace="30"  /></div><br><br>









