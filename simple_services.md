Define a simple service like Converting Rupees into Dollar and Call it from different platform like JAVA

Step 1 : To create Web Service through NetBeans

Step 2 : To create Web Service “ConvertWebService”

Step 3 : To Add Operation “Convert” to Web Service

Code of Operation

@WebMethod(operationName = "Convert")
public Double Convert(@WebParam(name = "rps") double rps)
{
 double d;
 d = rps / 83.5;
 return d;
}
Step 4 : After adding code of Operation to Web Service

Step 5 : Now to deploy the Web Service and Test
i) Deploy
ii) Test Web Service

Step 6 : Now to take user input create input.html page
Code for input.html

<html>
<head>
<title>Currency Convert</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>

<body>

<form method="get" action="Output.jsp">

<p>Enter Currency in Rupees
<input type="text" name="rpstxt"></p>

<p><input type="submit" value="Convert"></p>

</form>

</body>
</html>
Step 7 : Now to create Web Service Client

Step 8 : Now finally to create Output.jsp page for output

Code to Output.jsp page

<%
 try {

p2.CurrencyConvert_Service service = new p2.CurrencyConvert_Service();

p2.CurrencyConvert port = service.getCurrencyConvertPort();

double rps = Double.parseDouble(request.getParameter("rpstxt"));

java.lang.Double result = port.currConvert(rps);

out.println("Currency in Dollar :" + result);

 } catch (Exception ex) {

 }

%>

Step 9 : Run the Application

Output

Enter Currency in Rupees → 835
Currency in Dollar → 10