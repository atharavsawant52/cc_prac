Step 1 : Create a Java Web Application using NetBeans
Step 2 : Create a Input.jsp page to get Latitude and Longitude
Code for Input.jsp
<form action="index.jsp">

<pre>
Enter latitude:
<input type="text" name="t1" />

Enter longitude:
<input type="text" name="t2" />

<input type="submit" value="Show" />
</pre>

</form>
Step 3 : Get Google API Key
Step 4 : Enable Google Maps API V3
Step 5 : Create Index.jsp page
Code for Index.jsp
<%@page contentType="text/html" pageEncoding="UTF-8"%>

<!DOCTYPE html>
<html>

<head>

<style>

#map{
height:400px;
width:100%;
}

</style>

</head>

<body>

<%
double lati = Double.parseDouble(request.getParameter("t1"));
double longi = Double.parseDouble(request.getParameter("t2"));
%>

<h3>Google Maps</h3>

<div id="map"></div>

<script>

function initMap()
{
var info={lat:<%=lati%>,lng:<%=longi%>};

var map = new google.maps.Map(document.getElementById('map'),
{
zoom:4,
center:info
});

var marker = new google.maps.Marker({
position:info,
map:map
});
}

</script>

<script async defer src="put your key here"></script>

</body>

</html>
Step 6 : Run the Application