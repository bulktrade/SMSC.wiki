# Documentation for JWT authentication

## Get tokens

  Receive new Access and Refresh tokens

* **URL**
  /rest/auth/token

* **Method:**
  `POST`

* **Data Params**
  **Required:**
  {
    username : [string],
    password : [string]
  }

* **Success Response:**
  * **Code:** 200 OK <br />
    **Content:** `{ token : [string], refreshToken : [string] }`

* **Error Response:**
  * **Code:** 401 UNAUTHORIZED <br />

* **Sample Call:**
  ```curl
  curl -X POST -H "Content-Type: application/json" -d '{"username" : "User", "password" : "password"}' http://localhost:8080/rest/auth/token  


## Get tokens

  Receive new Access and Refresh tokens

* **URL**
  /rest/auth/token

* **Method:**
  `POST`

* **Data Params**
  **Required:**
  {
    username : [string],
    password : [string]
  }

* **Success Response:**
  * **Code:** 200 OK <br />
    **Content:** `{ token : [string], refreshToken : [string] }`

* **Error Response:**
  * **Code:** 401 UNAUTHORIZED <br />

* **Sample Call:**
  ```curl
  curl -X POST -H "Content-Type: application/json" -d '{"username" : "User", "password" : "password"}' http://localhost:8080/rest/auth/token
