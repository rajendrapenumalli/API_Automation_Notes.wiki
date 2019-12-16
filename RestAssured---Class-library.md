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
 
public class SampleAPITest {
 
 @Test
 public void GetEmpDetails()
 {   
    RestAssured.baseURI = "http://192.168.20.150:3000";
    RequestSpecification request = RestAssured.given();
    request.header("Content-Type", "application/json");
    
    Response response = request.get("/employees/1");
    String responseBody = response.getBody().asString();
    System.out.println("Response Body is =>  " + responseBody);
 }
}
```
##### POST Request
```
public class SampleAPITest {
 
 @Test
 public void PostEmpDetails()
 {   
   RestAssured.baseURI = "http://192.168.20.150:3000";
   RequestSpecification request = RestAssured.given();
   request.header("Content-Type", "application/json");

   JSONObject requestParams = new JSONObject();
   requestParams.put("name", "Rajendra"); 
   requestParams.put("salary", "20000")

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
public class SampleAPITest {
 
 @Test
 public void PutEmpDetails()
 { int empid=122;  
   RestAssured.baseURI = "http://192.168.20.150:3000";
   RequestSpecification request = RestAssured.given();
   request.header("Content-Type", "application/json");

   JSONObject requestParams = new JSONObject();
   requestParams.put("name", "Rajendra"); 
   requestParams.put("salary", "21000")
 
   request.body(requestParams.toJSONString());
   Response response = request.put("/employees/"+ empid);

   int statusCode = response.getStatusCode();
   System.out.println(response.asString());
   Assert.assertEquals(statusCode, 200);
}
}
```
##### DELETE Request
```
public class SampleAPITest {
 
 @Test
 public void DeleteEmpDetails()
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
#### Request with Query params
* Get Request with query params: http://192.168.20.150:3000/employees?name=rajendra&age=15
```
public class SampleAPITest {
 
 @Test
 public void GetEmpDetails()
 {   
    RestAssured.baseURI = "http://192.168.20.150:3000";
    RequestSpecification request = RestAssured.given();
    request.param("name", "rajendra").param("age", "15");
    request.header("Content-Type", "application/json");
    
    Response response = request.get("/employees/1");
    String responseBody = response.getBody().asString();
    System.out.println("Response Body is =>  " + responseBody);
 }
}

```

#### > Mavenised Rest Assured Project


#### > Gradle Rest Assured Project

### References:
* http://rest­assured.io/
* https://www.toolsqa.com/rest-assured/rest-api-test-using-rest-assured/