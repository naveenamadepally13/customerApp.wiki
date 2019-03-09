# Lab 6 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop a CRUD API to perform CRUD operations on Customers Data stored in JSON.

### Languages Used:

Javascript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Node, Express, Yargs, Lodash

### Introduction:

The API will allow to create, read, update and delete customer's data. All the operations will be performed on the data stored in JSON.

### Design/Implementation:

**Develop Ionic Application:**

In order to create a Ionic Application we have followed below steps:
1. Create ionic project using command: **ionic start ionicApplication tabs**.
2. Created new pages using command: **ionic generate page login**. 
3. Navigate to project directory: **cd ionicApplication**
6. In order to run the ionic project on browser run the command: ionic serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
7. In order to run the app in emulator run below commands:

   **ionic cordova platform add android**

   **ionic build android**

   **ionic cordova run android**

8. Barcode scanning requires camera feature. So the app has to be installed on the mobile too.

9. For storing the data google firebase is used. Installed goggle firebase by running the below commands:
   **npm install firebase  angularfire2 --save**

We have created an account on Firebase and from Firebase console we get the configurations with registered API key. These configurations are added in **app.module.ts** file in const config{} object.
It is initialized in app.module.ts file as follows **AngularFireModule.initializeApp(config)]**

**UI Design:**

No UI.

**JavaScript Code:**

**index.js:**


**customer.js:**


**Input:**



**Output:**



**Validation:**

Following are the validations added in the API


**Contribution**

**Naveena Madepally -17**

1.Setup the ionic project.

2.Created scanner page and implemented ionic cordova barcode plugin.

3.Saving and retrieving the barcode results using firebase.

4.Documentation.

**Neha Navgale - 19**

1.Created and implemented login and registration pages.

2.Added firebase configuration.

3.Saving registration details in firebase.

4.Validating logged in user with firebase.

6.Created service to store loggedin user's details.

5.Documentation.

**Conclusion:**

While working on this assignment we learned a lot about nodeJs, express, middleware, yargs, lodash