Create a Simple REST Service to demonstrate CRUD operations with “Student” database

Step 1 : Open Window menu and open Projects, Files & Services

Step 2 : Start Java DB Server

Right Click Java DB
Click Start Server

Step 3 : Connect Sample Database with Server
Expand Java DB
Right Click sample database
Click Connect

Step 4 : Create a Web Application
File → New Project
Java Web → Web Application
Project Name → CRUD_Operation
Finish

Step 5 : Create Entity Class
Right Click Project
New → Entity Class

Step 6 : Enter Entity Class Details
Class Name → Stud_Name
Package Name → p1
Click Next
Click Finish

Step 7 : Create JSF Pages from Entity Classes
Right Click Project
New → JSF Pages from Entity Classes
Select Stud_Name
Click Add
Click Next

Step 8 : Configure JSF Pages
Enter Required Details
Click Next

Step 9 : Click Finish to Generate Pages

Step 10 : Create RESTful Web Services from Entity Classes
Right Click Project
New → RESTful Web Services from Entity Classes

Step 11 : Select Entity Class
Select Stud_Name
Click Add
Click Next

Step 12 : Enter Resource Package
Resource Package → p1.service
Click Finish

Step 13 : Open Stud_Name.java file under package p1

Step 14 : Insert Code in Stud_Name.java

Right Click at line number 24
Select Insert Code
Click Add Property

Step 15 : Add Property
Property Name → studName
Click OK

Step 16 : Deploy the Web Application
Right Click Project
Click Deploy

Step 17 : Run the Application
Right Click Project
Click Run