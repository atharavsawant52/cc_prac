Create a Simple SOAP service to find the Square of a Number

Step 1 : To create Web Service through NetBeans
Step 2 : To create Web Service “Sqr_FindService”
Step 3 : To Add Operation “Sqr_Find” to Web Service
Code of Operation
@WebMethod(operationName = "Sqr_Find")
public Integer Sqr_Find(@WebParam(name = "n") int n)
{
 int s;
 s = n * n;
 return s;
}
Step 4 : After adding code of Operation to Web Service
Step 5 : Now to deploy the Web Service and Test
i) Deploy
ii) Test Web Service
Step 6 : Now to take user input create NumInput.html page
Code for NumInput.html
<html>
<head>
<title>Number Window</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>

<body>

<form action="Output.jsp">

<p>Enter the Number :
<input type="text" name="txtnum"></p>

<p><input type="submit" value="Find_SQR"></p>

</form>

</body>
</html>
Step 7 : Now to create Web Service Client
Step 8 : Now finally to create Output.jsp page for output
Code to Output.jsp page
<%
 try {

p1.SqrFindService_Service service = new p1.SqrFindService_Service();

p1.SqrFindService port = service.getSqrFindServicePort();

int n = Integer.parseInt(request.getParameter("txtnum"));

java.lang.Integer result = port.sqrFind(n);

out.println("Square of " + n + " is " + result);

 }

 catch (Exception ex)
 {

 }

%>
Step 9 : Run the Application