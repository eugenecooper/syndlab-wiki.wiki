#### Account Creation Process

***

Account creation process consists of the following steps.   

#### Step 1
Use "services" endpoint to get a list of all services (account types) that you are allowed to create on SyndLab. Then store id of service you'd like to use for your new account. 

#### Step 2   
Create a new account using "create" endpoint below using "service_id" that you've got on the previous step.   
If it's a password based account type you should also supply your "login" and "password", if it's Wordpress.org account you should supply "destination" field which is a URL of your blog.   
If account uses oauth you don't need to supply anything except for the "name" and "service_id".   
In response for oauth account creation you'll receive "url" which you should keep. 

#### Step 3 (for oauth accounts only) 
Open the url you've received on the previous step in a browser. You'll be redirected to selected service's oauth screen and will be asked to grant some permissions. Once permissions were granted you'll be redirected back.   
If your account doesn't require selecting an additional destination to post to (e.g. Twitter) then you're done. Your account is active and ready for use.   
If your accounts requires selecting an additional destination to post to (e.g. Facebook Pages) you will be redirected back to SyndLab where you'll be able to select this value. Once your selection is saved your accounts will become active and ready for use.   

#### Tips
- You can always use "status" endpoint to make sure that particular account is ready for syndication.   
- In case if something went wrong with oauth process or you've lost the original "url" you can always request a new one with "authenticate" endpoint.

*** 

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
      "secret": "FcwAS1tsdCK2ARjSq5YSjS4gQjEjVX5oEZaKwjc3r5ObI",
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
        "is_active": 1,
        "selfhosted": 0,
        "updated_at": "2017-03-31 14:57:26",
        "created_at": "2017-02-12 00:00:00"
      }
    }
  ]
}
``` 

***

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
 
***
 
#### Status
----
  _Get current status (check whether account is active) and details of specified account_   
   

* **URL**

  /api/v1/accounts/:id/status

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
    "msg": "Account is active and ready for use",
    "error": 0,
    "data": {
        "account": {
            "id": 153,
            "owner_id": 1,
            "service_id": 27,
            "name": "Instagram",
            "post_to": null,
            "login": "login",
            "password": "password",
            "secret": null,
            "access_token": null,
            "refresh_token": null,
            "token_expires": null,
            "is_active": 1,
            "is_hidden": 0,
            "created_at": "2017-06-14 18:11:43",
            "updated_at": "2017-07-16 17:47:29",
            "service": {
                "id": 27,
                "name": "Instagram",
                "type": "photo",
                "auth_type": "password",
                "post_to_required": 0,
                "post_to_type": null,
                "is_active": 1,
                "selfhosted": 0,
                "private": 0,
                "agency_only": 1,
                "signup_url": null,
                "updated_at": "2017-06-15 00:00:00",
                "created_at": "2017-06-15 00:00:00"
            }
        },
        "is_active": 1
    }
}
``` 

***

#### Create
----
  _Create a new account_ 
   

* **URL**

  /api/v1/accounts/create

* **Method:**

  `POST`

* **Data Params**
 
    ##### Required:  
   `service_id=[int]` _<sub>(you can obtain it with "services" endpoint)</sup>_        
   `name=[string]`    
   `login=[string]` _<sub>(doesn't apply for oauth accounts)</sup>_     
   `password=[string]` _<sub>(doesn't apply for oauth accounts)</sup>_   
   `destination=[url]` _<sub>(currently applies only for Wordpress.org accounts)</sup>_   
   
    ##### Optional:  
   `redirect_url=[url]` _<sub>(location where you'd like to be redirected to in the end of the process)</sup>_             
   

* **Response Examples:**

  * **Code:** 201   
    **Content:**   
```json   
{
    "msg": "You account was successfully created and now requires browser authentication",
    "error": 0,
    "errors": [],
    "data": {
        "account": {
            "name": "Test Account",
            "service_id": "5",
            "owner_id": 1,
            "login": null,
            "password": null,
            "post_to": null,
            "updated_at": "2017-07-16 22:31:52",
            "created_at": "2017-07-16 22:31:52",
            "id": 210,
            "service": {
                "id": 5,
                "name": "YouTube",
                "type": "video",
                "auth_type": "oauth",
                "post_to_required": 0,
                "post_to_type": null,
                "is_active": 1,
                "selfhosted": 0,
                "private": 0,
                "agency_only": 0,
                "signup_url": null,
                "updated_at": "2017-03-31 14:57:36",
                "created_at": "2017-02-12 00:00:00"
            }
        }
    },
    "is_oauth": 1,
    "url": "http://syndlab.com/syndication/accounts/authenticate/x62IXGmnvyBSh1HkVjNRDeECz5LbroYOZatPdpFiKU38sx4wMJu9fTlQgq0W"
}
``` 

***

#### Edit
----
  _Edit specified account_ 
   

* **URL**

  /api/v1/accounts/:id/edit

* **Method:**

  `POST`

* **Data Params**
 
    ##### Optional:   
   `name=[string]` _<sub>(this is the only field you can edit for oauth accounts)</sup>_     
   `login=[string]` _<sub>(for non oauth account only)</sup>_     
   `password=[string]` _<sub>(for non oauth account only)</sup>_   
   `destination=[url]` _<sub>(currently applies only for Wordpress.org accounts)</sup>_           

* **Response Examples:**

  * **Code:** 200   
    **Content:**   
```json   
{
    "msg": "Account was successfully updated",
    "error": 0,
    "errors": [],
    "data": {
        "account": {
            "id": 210,
            "owner_id": 1,
            "service_id": 5,
            "name": "Test Account",
            "post_to": null,
            "login": null,
            "password": null,
            "secret": null,
            "access_token": null,
            "refresh_token": null,
            "token_expires": null,
            "is_active": 0,
            "is_hidden": 0,
            "created_at": "2017-07-16 22:31:52",
            "updated_at": "2017-07-16 22:31:52"
        }
    }
}
```    
  
***  
   
#### Authenticate
----
  _Request authentication link for specified account_   
   

* **URL**

  /api/v1/accounts/:id/authenticate

* **Method:**

  `GET`

* **Data Params**
 
    ##### Optional:  
   `redirect_url=[url]` _<sub>(location where you'd like to be redirected to in the end of the process)</sup>_ 

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
    "msg": "Open url specified in response in browser to authenticate the account",
    "error": 0,
    "url": "http://syndlab.com/syndication/accounts/authenticate/x4PZ8sdFg2fGmvCo0hiDpaBMkRSHr6Ae7lJwK5x3QOb9uycE1nNUzWjqIYTt"
}
``` 
   
***  

#### Delete
----
  _Delete specified account_   
   

* **URL**

  /api/v1/accounts/:id/delete

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
    "msg": "Your account was successfully deleted",
    "error": 0
}
``` 
   
   