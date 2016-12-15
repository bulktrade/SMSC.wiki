# Documentation of SMSC

## Documentation for JWT authentication

|Title               |Receive new Access and Refresh tokens using valid credentials                                     |
|:------------------:|--------------------------------------------------------------------------------------------------|
|**URL**             |`/rest/auth/token`                                                                                |
|**Method**          |`POST`                                                                                            |
|**URL Params**      |None                                                                                              |
|**Data Params**     |**Required:**  `{ "username" : [string], "password" : [string] }`                                 |                                                          
|**Success Response**|**Code:**  200 OK <br />        **Content:**  `{ "token" : [string], "refreshToken" : [string] }` |                                                     
|**Error Response**  |**Code:**  401 UNAUTHORIZED <br />                                                                |
|**Sample Call**     |`curl -X POST -H "Content-Type: application/json" -d '{"username" : "User", "password" : "password"}'    http://localhost:8080/rest/auth/token`                                                                  |  

|Title               |Receive refreshed Access token using valid Refresh token                                          |
|:------------------:|--------------------------------------------------------------------------------------------------|
|**URL**             |`/rest/auth/token`                                                                                |
|**Method**          |`PUT`                                                                                             |
|**URL Params**      |None                                                                                              |
|**Data Params**     |**Required:**  `{ "expiredToken" : [string], "refreshToken" : [string] }`                         |                                                                
|**Success Response**|**Code:**  200 OK <br />        **Content:**  `{ "refreshedToken" : [string] }`                   |                                                     
|**Error Response**  |**Code:**  401 UNAUTHORIZED <br />                                                                |
|**Sample Call**     |`curl -X PUT -H "Content-Type: application/json" -d '{"expiredToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJBZG1pbiIsImNyZWF0ZWQiOjE0ODE2MzkxOTMxNjUsImV4cCI6MTQ4MTY0Mjc5M30.snx5TnaJ3baoKOwhDCBl8YKYCRCIvasDbSqsI8qHyrDkFjNu7lzIwlH9gUa-vxNfP3xm-elZM6OC2HxomHaUvQ","refreshToken":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJBZG1pbiIsImNyZWF0ZWQiOjE0ODE2MzkxOTM0MjIsImV4cCI6MTQ4MTcyNTU5M30.2y6jkpg9hqFaHoDJ7eU4LCbRWjXENRPfGZtV0N3SKU1RBwSH5bujq2Fnq9jFOxvVbJETeGs7VGL9QqjpAnXkZ"}'http://localhost:8080/rest/auth/token`                                                                                                          |                                                           

#### Receive refreshed Access token using valid Refresh token

* **URL**  
  * /rest/auth/token

* **Method:**  
  * `PUT`

* **URL Params**  
  * None

* **Data Params**  
  * **Required:**  
  `{ "expiredToken" : [string], "refreshToken" : [string] }`

* **Success Response:**  
  * **Code:**  
  200 OK <br />  
  * **Content:**  
  `{ "refreshedToken" : [string]}`

* **Error Response:**  
  * **Code:**  
  401 UNAUTHORIZED <br />

* **Sample Call:**  
  * `curl -X PUT -H "Content-Type: application/json" -d '{"expiredToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJBZG1pbiIsImNyZWF0ZWQiOjE0ODE2MzkxOTMxNjUsImV4cCI6MTQ4MTY0Mjc5M30.snx5TnaJ3baoKOwhDCBl8YKYCRCIvasDbSqsI8qHyrDkFjNu7lzIwlH9gUa-vxNfP3xm-elZM6OC2HxomHaUvQ",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJBZG1pbiIsImNyZWF0ZWQiOjE0ODE2MzkxOTM0MjIsImV4cCI6MTQ4MTcyNTU5M30.2y6jkpg9hqFaHoDJ7eU4LCbRWjXENRPfGZtV0N3SKU1RBwSH5bujq2Fnq9jFOxvVbJETeGs7VGL9QqjpAnXkZ"}' http://localhost:8080/rest/auth/token`


### Notes
#### Default application properties, used for JWT authentication (can be changed through System properties):
1. jwt.header=X-Authorization
2. jwt.secret=smsc.io
3. jwt.expiration=3600 (Access token lives 1 hour, Refresh token - 1 day)