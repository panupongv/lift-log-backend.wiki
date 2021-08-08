

**Get Exercises**
----
  Returns the list of exercises belong to the user

* **URL**

  /api/:username/exercises

* **Method:**

  `GET`
  
* **URL Params**

  `username=string`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{`

       `message : "Get Exercises: Success", `
                 
       `exercises : [{ _id: 1, name: "Bench Press" }, { _id: 2, name: "Rows" }]`

       `}` 

 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Get Exercises: User {username} not found" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Access denied: {info}" }`

\
&nbsp;
**Create Exercise**
----
  Creates a new exercise with the specified name and returns it

* **URL**

  /api/:username/exercises

* **Method:**

  `POST`
  
*  **URL Params**

  `username=string`

* **Data Params**

  **Required:**
 
  `exerciseName=string`

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{` 

       `message: 'Create Exercise: Success.',`
                       
       `createdExercise: { _id: 1, name: "Squat"},`

       `exercises: [{ _id: 1, name: "Squat"}] `

       `}` 

 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ message : "Create Exercise: {cause}" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Access denied: {info}" }`

\
&nbsp;

**Update Exercise**
----
  Updates the exercise with a new name and returns it 

* **URL**

  /api/:username/exercises/:exerciseId

* **Method:**

  `PUT`
  
*  **URL Params**

  **Required:**

  `username=string` 
  `exerciseId=string`

* **Data Params**

  **Required:**
 
  `exerciseName=string`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{`

     `message: "Update Exercise: Success.",` 

	`originalExercise: { _id : 4, name : "Rows" }, `

       `updatedExercise: { _id : 4, name : "Pull ups" }, `

       `exercises: [ { _id : 4, name : "Pull ups" }, { _id : 5, name : "Chin ups" }]`

       `}`

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Update Exercise: {cause}" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Access denied: {info}" }`

\
&nbsp;

**Delete Exercise**
----
  Deletes the specified exercise and returns it for confirmation

* **URL**

  /api/:username/exercises/:exerciseId

* **Method:**

  `GET`
  
*  **URL Params**

  **Required:**
 
  `username=string` 
  `exerciseId=string`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{`
    
     `message: "Delete Exercise: Success." }`
     
    `deletedExercise: { _id: 6, name: "Pull ups" } }`
    
    `exercises: [{ _id: 1, name: "Bench Press" }, { _id: 2, name: "Deadlift" }] `
    
    `}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ message : "Delete Exercise: {cause}" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ message : "Access Denied: {info}" }`

