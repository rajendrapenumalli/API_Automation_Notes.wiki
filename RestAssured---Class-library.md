### RestAssured - Class library
* Easy integration with existing framework and customization
##### Library Combinations-1:
  * RestAssured
  * TestNG
  * GSON
  * Log4j
##### Library Combinations-2:
  * RestAssured
  * Junit
  * GSON
  * Log4j

##### GET Request
```
import org.testng.annotations.Test;
import io.restassured.RestAssured;
import io.restassured.http.Method;
import io.restassured.response.Response;
import io.restassured.specification.RequestSpecification;
 
public class SimpleGetTest {
 
 @Test
 public void GetWeatherDetails()
 {   
    RestAssured.baseURI = "http://192.168.20.150:3000";
    RequestSpecification request = RestAssured.given();
    Response response = request.request(Method.GET, "/employees/1");
    String responseBody = response.getBody().asString();
    System.out.println("Response Body is =>  " + responseBody);
 }
}
```
##### POST Request
```
public class SimplePostTest {
 
 @Test
 public void GetWeatherDetails()
 {   
   RestAssured.baseURI = "http://192.168.20.150:3000";
   RequestSpecification request = RestAssured.given();
   JSONObject requestParams = new JSONObject();
   requestParams.put("name", "Rajendra"); 
   requestParams.put("salary", "20000")
   request.header("Content-Type", "application/json");
   request.body(requestParams.toJSONString());
   Response response = request.post("/employees");

   String responseBody = response.getBody().asString();
   System.out.println("Response Body is =>  " + responseBody);

   int statusCode = response.getStatusCode();
   Assert.assertEquals(statusCode, "201");
   String successCode = response.jsonPath().get("SuccessCode");
   Assert.assertEquals( "Correct Success code was returned", successCode, "OPERATION_SUCCESS");
 }
 
}
```
##### PUT Request
```
public class SimplePostTest {
 
 @Test
 public void GetWeatherDetails()
 { int empid=122;  
   RestAssured.baseURI = "http://192.168.20.150:3000";
   RequestSpecification request = RestAssured.given();

  JSONObject requestParams = new JSONObject();
   requestParams.put("name", "Rajendra"); 
   requestParams.put("salary", "21000")

   request.header("Content-Type", "application/json"); 
   request.body(requestParams.toJSONString());

   Response response = request.put("/update/"+ empid);

   int statusCode = response.getStatusCode();
   System.out.println(response.asString());
   Assert.assertEquals(statusCode, 200);
}
}
```
##### DELETE Request
```
public class SimplePostTest {
 
 @Test
 public void GetWeatherDetails()
 { int empid=122;  
   RestAssured.baseURI = "http://192.168.20.150:3000";
   RequestSpecification request = RestAssured.given();

   request.header("Content-Type", "application/json"); 
   Response response = request.delete("/employees/"+ empid);

   int statusCode = response.getStatusCode();
   System.out.println(response.asString());
   Assert.assertEquals(statusCode, 200);
 
   String jsonString =response.asString();
   Assert.assertEquals(jsonString.contains("successfully! deleted Records"), true);
 }

}
```


#### > Mavenised Rest Assured Project


#### > Gradle Rest Assured Project

### References:
* http://rest­assured.io/
* https://www.toolsqa.com/rest-assured/rest-api-test-using-rest-assured/