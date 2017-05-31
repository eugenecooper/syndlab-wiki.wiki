#### List
----
_Fetches all groups (and their assigned accounts) that belongs to currently authorized user_   

* **URL**

  /api/v1/groups/list

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Ok",
  "error": 0,
  "data": [
    {
      "id": 1,
      "name": "Group 1",
      "owner_id": 1,
      "updated_at": "2017-04-16 06:40:59",
      "created_at": "2017-03-11 23:43:26",
      "accounts": []
    },
    {
      "id": 2,
      "name": "Group 2",
      "owner_id": 1,
      "updated_at": "2017-04-11 03:25:48",
      "created_at": "2017-04-11 03:25:48",
      "accounts": []
    }
  ]
}
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "User doesn't have groups",
  "error": 0,
  "data": []
}
```   
    
   

***

#### Create
----
  _Create a new accounts group_   
   


* **URL**

  /api/v1/groups/create

* **Method:**

  `POST`

* **Data Params**
 
    ##### Required:    
    `name=[string]`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
  "msg": "Group successfully created",
  "error": 0,
  "errors": [],
  "data": {
    "id": 30
  }
}
```   
   

***
    
#### Edit
----
_Edit specified group_   

* **URL**

  /api/v1/groups/:id/edit

* **Method:**

  `POST`

* **Data Params**

    ##### Required:   
   `name=[string]`

* **Sample Response:**

  * **Code:** 200   
    **Content:**
```json
{
  "msg": "Group successfully updated",
  "error": 0,
  "errors": []
}
```   
   

***   
    
#### Get
----
_Fetches specified group along with its assigned accounts_   

* **URL**

  /api/v1/groups/:id/get

* **Method:**

  `GET`

* **Sample Response:**

  * **Code:** 200   
    **Content:**
```json
{
  "msg": "Ok",
  "error": 0,
  "data": {
    "group": {
      "id": 30,
      "name": "Group 1",
      "owner_id": 1,
      "updated_at": "2017-04-18 05:23:03",
      "created_at": "2017-04-18 05:23:03",
      "accounts": []
    },
    "accounts": []
  }
}
```   
    
***   
    
#### Delete
----
_Deletes specified group_   

* **URL**

  /api/v1/groups/:id/delete

* **Method:**

  `GET`

* **Sample Response:**

  * **Code:** 200   
    **Content:**
```json
{
  "msg": "Group was successfully deleted",
  "error": 0
}
```    
   

***
      
   

   #### Account Assign
----
_Assign account to group_   

* **URL**

  /api/v1/groups/:id/account/assign

* **Method:**

  `POST`

* **Data Params**

   **Required:**
 
   `account_id=[int]`

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Account was successfully assigned to the group",
  "error": 0,
  "errors": []
}
```   
  * **Code:** 401   
    **Content:** 
```json
{
  "msg": "Validator failed",
  "error": 1,
  "errors": {
    "account_id": [
      "The account id field is required."
    ]
  }
}
```  


***

 #### Accounts Assign
----
_Assign multiple accounts to group_   

* **URL**

  /api/v1/groups/:id/accounts/assign

* **Method:**

  `POST`

* **Data Params**

   **Required:**
 
   `accounts=[array]`   
_(account ids)_

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Accounts were successfully assigned to the group",
  "error": 0,
  "errors": []
}
```   
  * **Code:** 401   
    **Content:** 
```json
{
  "msg": "Validator failed",
  "error": 1,
  "errors": {
    "account_id": [
      "The accounts field is required."
    ]
  }
}
```   


***


#### Account Unassign
----
_Unassign account from group_   

* **URL**

  /api/v1/groups/:id/account/unassign

* **Method:**

  `POST`

* **Data Params**

   **Required:**
 
   `account_id=[int]`   

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Account was successfully un-assigned from the group",
  "error": 0,
  "errors": []
}
```   
  * **Code:** 401   
    **Content:** 
```json
{
  "msg": "Validator failed",
  "error": 1,
  "errors": {
    "account_id": [
      "The account_id field is required."
    ]
  }
}
``` 