NOTE: Each API request must be authorized with API key (unless particular endpoint's name says that it's public). In order to authorize your requests "Authorization" header must be set and should contain a valid API key.
   
   

***
  


#### Check Key (public)
----
_Checks if specified api key is valid_   

* **URL**

  /api/v1/auth/check/key

* **Method:**

  `POST`

* **Data Params**

   **Required:**
 
   `key=[string]`

* **Response Examples:**

  * **Code:** 200   
    **Content:** 
```json   
{
  "msg": "API key is valid",
  "error": 0,
  "user": {
    "id": 1,
    "email": "email@gmail.com",
    "first_name": "John",
    "last_name": "Doe",
    "is_active": 0,
    "last_login": "2017-05-03 17:30:17",
    "subscription_start": "2017-02-11 01:40:49",
    "subscription_end": "2027-02-11 01:40:49",
    "rollback_level": "users",
    "created_at": "2017-02-14 05:40:02",
    "updated_at": "2017-05-03 17:30:17",
    "roles": [
      {
        "id": 1,
        "slug": "users",
        "name": "Users",
        "permissions": {
          "limit_accounts": "1000",
          "limit_posts": "1000",
          "limit_campaigns": "1000",
          "admin": true,
          "recurring": false,
          "recurring_period": 0,
          "allow_tiered": true,
          "allow_sharing": true
        },
        "created_at": "2017-02-08 22:56:34",
        "updated_at": "2017-04-21 03:38:49",
      }
    ]
  }
}
```  
   
  * **Code:** 401   
    **Content:** `{"msg":"Key is invalid","error": 1}`   
   
   
   

***
#### Check Credentials
----
 Checks if specified credentials are matching our records

* **URL**

  /api/v1/auth/check/credentials

* **Method:**

  `POST`

* **Data Params**

   **Required:**
 
   `email=[string]`   
   `password=[string]`

* **Response Examples:**

  * **Code:** 200   
    **Content:**    
```json   
{
  "msg": "Credentials are valid",
  "error": 0,
  "user": {
    "id": 1,
    "email": "email@gmail.com",
    "first_name": "John",
    "last_name": "Doe",
    "is_active": 0,
    "last_login": "2017-05-03 17:30:17",
    "subscription_start": "2017-02-11 01:40:49",
    "subscription_end": "2027-02-11 01:40:49",
    "rollback_level": "users",
    "created_at": "2017-02-14 05:40:02",
    "updated_at": "2017-05-03 17:30:17",
    "roles": [
      {
        "id": 1,
        "slug": "users",
        "name": "Users",
        "permissions": {
          "limit_accounts": "1000",
          "limit_posts": "1000",
          "limit_campaigns": "1000",
          "admin": true,
          "recurring": false,
          "recurring_period": 0,
          "allow_tiered": true,
          "allow_sharing": true
        },
        "created_at": "2017-02-08 22:56:34",
        "updated_at": "2017-04-21 03:38:49",
      }
    ]
  }
}
```
   
  * **Code:** 401   
    **Content:** `{"msg":"Bad credentials","error": 1, "user": []}`   
