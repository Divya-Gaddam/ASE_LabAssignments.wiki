### Name - Divya Gaddam ; Class ID - 24 ; Lab5 - Register form with picture and location options

Question - Create an Android application for user’s signup. This will manage a user’s profile such as First name, Last name, Image, Address etc. Image should be populated by using Camera or Gallery. Address should be populated using Location Manager. After Signup, show an Activity named “Home” which has a Map with Custom Marker (Use the image from Signup form) at current location.

Answer:

The Register page screen shot is given below. It has the options to take a picture or fetch address of the user using maps. Register page is 


![](![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/RegisterBasic.jpeg))









If you click on the profile picture mark, it will give options to take a picture or select it from gallery. The associated screenshot is below:
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/ImageOptions.jpeg)

If the Take a photo button is clicked, it will take you to the camera application. For this to happen, required permissions to access camera has to be given for the app.
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/Camera.jpeg)

After taking the picture with camera, it will be populated on the image view as shown below:
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/CameraPicUploaded.jpeg)

If select from gallery option is selected, it will open the gallery options to select an image.
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/GalleryOption.jpeg)

If select from gallery option is selected, it will open the gallery to select an image.
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/GalleryOpened.jpeg)

If an image is selected from the gallery, it is populated on the register screen in the image view as shown below:
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/RegisterWithGalleryPic.jpeg)

IF the details are filled and the Register button is clicked then it will fetch the address of the current user and the marker for the maps is the image selected from the gallery as shown below:
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab5/Documentation/Location.jpeg)
