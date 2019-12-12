### Tool- Curl 
* Scripting : bash or shell scripting

* #### Installing curl utility on Linux

* #### Sending GET Request via Curl
    _curl -X GET -H "Content-Type: application/json"  "http://localhost:3000/employees"_
* #### Sending POST Request via Curl
   _curl -X POST -H "Content-Type: application/json" -d '{"name": "Lisa","salary": "2000"}' "http://localhost:3000/employees"_
* #### Sending PUT Request via Curl
    _curl -X PUT -H "Content-Type: application/json" -d '{"name": "Lisa", "salary": "8000"}' "http://localhost:3000/employees/3"_
* #### Sending DELETE Request via Curl
   _curl -X DELETE -H "Content-Type: application/json"  "http://localhost:3000/employees/2"_