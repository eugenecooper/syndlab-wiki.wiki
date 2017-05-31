#### All
----
_Fetches all syndications for currently authorized user_   

* **URL**

  /api/v1/syndications/all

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
      "id": 89,
      "campaign_id": 37,
      "account_id": 85,
      "tier_id": null,
      "attempts": 0,
      "success": 0,
      "skipped": 0,
      "attempted_at": null,
      "post_id": null,
      "post_url": null,
      "updated_at": "2017-04-18 02:50:17",
      "created_at": "2017-04-18 02:50:17"
    }
  ]
}
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "You don't have any syndications",
  "error": 0,
  "data": []
}
```   
   

***
   
#### Pending
----
_Fetches pending syndications for currently authorized user_   

* **URL**

  /api/v1/syndications/pending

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
      "id": 89,
      "campaign_id": 37,
      "account_id": 85,
      "tier_id": null,
      "attempts": 0,
      "success": 0,
      "skipped": 0,
      "attempted_at": null,
      "post_id": null,
      "post_url": null,
      "updated_at": "2017-04-18 02:50:17",
      "created_at": "2017-04-18 02:50:17"
    }
  ]
}
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "You don't have any pending syndications",
  "error": 0,
  "data": []
}
```   
   

***

#### Failed
----
_Fetches failed syndications for currently authorized user_   

* **URL**

  /api/v1/syndications/failed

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
      "id": 89,
      "campaign_id": 37,
      "account_id": 85,
      "tier_id": null,
      "attempts": 0,
      "success": 0,
      "skipped": 0,
      "attempted_at": null,
      "post_id": null,
      "post_url": null,
      "updated_at": "2017-04-18 02:50:17",
      "created_at": "2017-04-18 02:50:17"
    }
  ]
}
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "You don't have any failed syndications",
  "error": 0,
  "data": []
}
```   
   

***

#### Successful
----
_Fetches successful syndications for currently authorized user_   

* **URL**

  /api/v1/syndications/successful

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
      "id": 89,
      "campaign_id": 37,
      "account_id": 85,
      "tier_id": null,
      "attempts": 0,
      "success": 0,
      "skipped": 0,
      "attempted_at": null,
      "post_id": null,
      "post_url": null,
      "updated_at": "2017-04-18 02:50:17",
      "created_at": "2017-04-18 02:50:17"
    }
  ]
}
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "You don't have any successful syndications yet",
  "error": 0,
  "data": []
}
```   