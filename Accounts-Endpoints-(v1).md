

#### List
----
  _Get all accounts belonging to currently authorized user_   
   


* **URL**

  /api/v1/accounts/list

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
  "msg": "Ok ",
  "error": 0,
  "data": [
    {
      "id": 79,
      "owner_id": 1,
      "service_id": 4,
      "name": "Twitter Account",
      "post_to": null,
      "login": null,
      "password": null,
      "secret": "McwAS1tsdCK2ARjSq5YSjS4gQjEjVX5oEZaKwjc3r5ObI",
      "access_token": "2064670406-F3MQtVbfxsOzYjfwefzn9uCSqtbYgUnC1ju9hHC",
      "refresh_token": null,
      "token_expires": "2027-03-03 00:28:05",
      "is_active": 1,
      "created_at": "2017-03-03 00:27:58",
      "updated_at": "2017-03-09 04:41:46",
 "service": {
        "id": 4,
        "name": "Twitter",
        "type": "social",
        "auth_type": "oauth",
        "post_to_required": 0,
        "post_to_type": null,
        "class": "App\\Engine\\Services\\Twitter",
        "is_active": 1,
        "selfhosted": 0,
        "updated_at": "2017-03-31 14:57:26",
        "created_at": "2017-02-12 00:00:00"
      }
    }
  ]
}
``` 

#### Services
----
  _Get a list of all services (account types) accessible for you_   
   


* **URL**

  /api/v1/accounts/services

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
    "msg": "Ok",
    "error": 0,
    "services": [
        {
            "id": 1,
            "name": "Facebook (Page)",
            "type": "social",
            "auth_type": "oauth",
            "post_to_required": 1,
            "post_to_type": "select",
            "is_active": 1,
            "selfhosted": 0,
            "private": 0,
            "agency_only": 0,
            "signup_url": null,
            "updated_at": "2017-07-17 02:07:57",
            "created_at": "2017-02-12 00:00:00"
        }
    ]
}
```
   
   