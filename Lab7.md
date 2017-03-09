
***
## Name - Divya Gaddam ; Class ID - 24 ; Team Number - 20
***
**Task 1:**
**Create a basic login with 2 buttons “Login” and “Register”.On clicking “Login” button, user should be navigated to “Home” page. On clicking “Register” button, user should be navigated to “Registration” page**

The login web page is as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/login%20page.PNG)

The Register web page is as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/Register.PNG)

The login error will pop up if invalid credentials are entered:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/loginError.PNG)

On a successful login, it is redirected to home page as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/Home.PNG)

**Task 2:**
**Home page should have a Mashup using at least Two Web Services. One of them should be from the list of knowledge services and they should be different from the two services you used in your Lab 3 assignment**

I have used uClassify API from the list of knowledge services and OMDB API to collect a movie or TV show information. The mashup application will take movie name or TV show name as the input and gives its details such as:
Movie Title, Released date, Plot details, Genre and IMDB rating. The results are as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result1.PNG)

The movie plot is taken as input for uClassify and the positive content and negative content present in the movie plot is classified into percentage as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result2.PNG)

If the input is Salt then its plot has more negative content. So result has more negative percentage as shown below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result3.PNG)

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result4.PNG)
 
The application is run in android and the screen shots are given below:

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/Login%20Details%20Android.jpeg)


![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/loginerrorphn.jpeg)

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/register%20android.jpeg)

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/home%20android.jpeg)

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result1%20android.jpeg)

![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/result2%20android.jpeg)

These are the unit test cases for the application described below:
![](https://github.com/Divya-Gaddam/ASE_LabAssignments/blob/master/Lab7/Documentation/test%20cases.PNG)