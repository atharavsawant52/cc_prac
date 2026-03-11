Step 1 : Create a Java Web Application in NetBeans
Step 2 : Create Web Service “ImageService”
Step 3 : Add Method to Download Image
Code
import java.io.File;
import java.io.FileInputStream;
import javax.jws.WebMethod;
import javax.jws.WebService;

@WebService
public class ImageService {

@WebMethod
public byte[] getImage(String fileName) {

byte[] imageData = null;

try{

File file = new File("C:/Images/" + fileName);

FileInputStream fis = new FileInputStream(file);

imageData = new byte[(int)file.length()];

fis.read(imageData);

fis.close();

}

catch(Exception e){

e.printStackTrace();

}

return imageData;

}

}
Step 4 : Deploy and Test the Web Service
Step 5 : Create input.jsp Page
Code
<html>
<body>

<form action="output.jsp">

Enter Image Name :
<input type="text" name="img">

<input type="submit" value="Download">

</form>

</body>
</html>
Step 6 : Create output.jsp Page
Code
<%
String img = request.getParameter("img");
%>

<html>
<body>

<h3>Downloaded Image</h3>

<img src="Images/<%=img%>" width="300">

</body>
</html>
Step 7 : Create Images Folder and Add Image Files
Step 8 : Run the Application