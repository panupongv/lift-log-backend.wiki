**Get Exercises**
----
  Returns the list of exercises belong to the user

* **URL**

  /exercises

* **Method:**

  `GET`
  
* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ exercises : [{id: 1, name: "Bench Press"}, {id: 2, name: "Rows"}, {id: 3, name: "Deadlift"}] }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

\
&nbsp;

**Create Exercise**
----
  Creates and returns a new exercise with the specified name

* **URL**

  /

* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**

  **Required:**
 
  `name=string`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

\
&nbsp;

**Update Exercise**
----
  Updates the exercise with a new name and returns it 

* **URL**

  /exercises

* **Method:**

  `PUT`
  
*  **URL Params**

  **Required:**
 
  `exerciseId=string`

* **Data Params**

  **Required:**
 
  `name=string`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 4, name : "Pull ups" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

\
&nbsp;

**Show User**
----
  Deletes the specified exercise and returns it for confirmation

* **URL**

  /users/:id

* **Method:**

  `GET`
  
*  **URL Params**

  **Required:**
 
  `exerciseId=string`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

