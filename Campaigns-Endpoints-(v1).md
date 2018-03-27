
#### Campaign Creation Process

***

Campaign creation consists of 3 separate steps.   

#### Step 1   
Create campaign using "create" endpoint below and store returned campaign id.   

#### Step 2   
Use "fields" endpoint to get list of all fields that's required for this particular campaign (optional fields list can be found under "finalize" endpoint)

#### Step 3   
Complete campaign creation process by making request to "finalize" endpoint with all the fields we've retrieved on the previous step properly filled.

***


#### List
----
_Fetches all campaigns that belongs to currently authorized user_   

* **URL**

  /api/v1/campaigns/list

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
      "id": 37,
      "owner_id": 1,
      "name": "Test Campaign",
      "starts_at": null,
      "target": "group",
      "target_id": 23,
      "dripping": null,
      "dripping_limit": null,
      "randomized_limit": null,
      "randomized_at": null,
      "is_paused": 0,
      "is_locked": 0,
      "is_completed": 0,
      "is_failed": 0,
      "updated_at": "2017-04-18 02:50:17",
      "created_at": "2017-04-18 02:50:17"
    }
``` 
   
  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "No campaigns found",
  "error": 0,
  "data": []
}
```   
   
***

#### Create
----
  _Create a new syndication campaign_ 
   

* **URL**

  /api/v1/campaigns/create

* **Method:**

  `POST`

* **Data Params**
 
    ##### Required:   
   `name=[string]`   
   `target=[group|account|tiers]`   
   `target_id=[int]` _<sub>(id of group or account you want to assign to the campaign, not applicable for tiered campaigns</sup>_   
   `groups=[array]` _<sub>(array of group ids order of which represents tiers order, only applicable for `target=tiers`)</sup>_        
   
    ##### Optional:   
   `ignore=[array]` _<sub>(skip accounts of specified service types on campaign creation. Supports the following types: 'video', 'social', 'blog', 'bookmark', 'photo'.)</sup>_    
   `dripping=[per_day|days_total|weeks_total]`    
   `dripping_limit=[int]` _<sub>(not applicable for `dripping=per_day`)</sup>_  
   `dripping_limit_from=[int]` _<sub>(only applicable for `dripping=per_day`)</sup>_     
   `dripping_limit_to=[int]` _<sub>(only applicable for `dripping=per_day`)</sup>_     


* **Response Examples:**

  * **Code:** 200   
    **Content:**   
```json   
{
  "msg": "Campaign was successfully created",
  "error": 0,
  "errors": [],
  "data": {
    "id": 38
  }
}
```   

   * **Code:** 401    
   **Content:**   
```json   
{
  "msg": "Validation failed",
  "error": 1,
  "errors": {
    "target": [
      "The target field is required."
    ],
    "target_id": [
      "The target id field is required."
    ]
  },
  "data": []
}
```


***

 #### Types
----
_Get all post types used in specified campaign_   

* **URL**

  /api/v1/campaigns/:id/types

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
  "data": [
    "blog",
    "social"
  ]
}
```

***

 #### Fields
----
_Get all fields required to finalize specified campaign_   

* **URL**

  /api/v1/campaigns/:id/fields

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
  "data": [
    "title_blog",
    "content_blog",
    "tags_blog"
  ]
}
```   
   

***
   
#### Finalize
----
  _Last step in campaign creation process. Finalize campaign creation by supplying all the fields required by this specific campaign's services_   
   


* **URL**

  /api/v1/campaigns/:id/finalize

* **Method:**

  `POST`

* **Data Params**
    ##### Required:    
    `file_video=[file]` _<sub>(for campaigns containing accounts with type of "video")</sup>_   
   
    `title_video=[string]` _<sub>(for campaigns containing accounts with type of "video")</sup>_   
 
    `content_video=[string]` _<sub>(for campaigns containing accounts with type of "video")</sup>_   

    `tags_video=[string]` _<sub>(comma separated, for campaigns containing accounts with type of "video")</sup>_   

    `category_video=[string]` _<sub>(for campaigns containing accounts with type of "video")</sup>_    

    `title_blog=[string]` _<sub>(for campaigns containing accounts with type of "blog")</sup>_    

    `content_blog=[string]` _<sub>(for campaigns containing accounts with type of "blog")</sup>_   

    `tags_blog=[string]` _<sub>(comma separated, for campaigns containing accounts with type of "blog")</sup>_    

    `content_social=[string]` _<sub>(for campaigns containing accounts with type of "social")</sup>_    

    `content_bookmark=[string]` _<sub>(for campaigns containing accounts with type of "bookmark")</sup>_   

    `tags_bookmark=[string]` _<sub>(comma separated, for campaigns containing accounts with type of "bookmark")</sup>_   

    `title_bookmark=[string]` _<sub>(for campaigns containing accounts with type of "bookmark")</sup>_    

    `url_bookmark=[string]` _<sub>(for campaigns containing accounts with type of "bookmark")</sup>_    
    
    `file_photo=[file]` _<sub>(for campaigns containing accounts with type of "photo")</sup>_   
   
    `title_pdf=[string]` _<sub>(for campaigns containing accounts with type of "pdf")</sup>_ 
    
    `file_pdf=[file]` _<sub>(for campaigns containing accounts with type of "pdf")</sup>_      

    ##### Optional:    
    `starts_at=[datetime]` _<sub>(no need to use it if you want campaign to start right away)</sup>_    

    `image_blog=[file]` _<sub>(for campaigns containing accounts with type of "blog")</sup>_   

    `image_bookmark=[file]` _<sub>(for campaigns containing accounts with type of "bookmark")</sup>_   
    
    `video_embed_blog=[string]` _<sub>(for campaigns containing accounts with type of "blog")</sup>_     

    `content_photo=[string]` _<sub>(for campaigns containing accounts with type of "photo")</sup>_
 
    `fb_photo=[file]` _<sub>(for campaigns containing any Facebook accounts, supplied photo will be attached to your post)</sup>_   

    `fb_video=[file]` _<sub>(for campaigns containing any Facebook accounts, supplied video will be attached to your post)</sup>_        
     
    `twitter_photo=[file]` _<sub>(for campaigns containing Twitter accounts, supplied photo will be attached to your post)</sup>_


* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
  "msg": "Campaign was successfully finalized",
  "error": 0,
  "errors": [],
}
```   


***

#### Edit
----
  _Edit specified existing campaign_   
   

* **URL**

  /api/v1/campaigns/:id/edit

* **Method:**

  `POST`

* **Data Params**
 
    ##### Optional:    
    `starts_at=[datetime]` _<sub>(can be changed only if campaign has not started yet)</sup>_     
    `name=[string]`

* **Response Example:**

  * **Code:** 200   
    **Content:**   
```json   
{
  "msg": "Campaign was successfully updated",
  "error": 0,
  "errors": [],
}
```   
    

***
    
#### Get
----
_Get all the information about specified campaign (including accounts, files and posts)_   

* **URL**

  /api/v1/campaigns/:id/get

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
  "data": {
    "status": "Required fields are missing",
    "campaign": {
      "id": 38,
      "owner_id": 1,
      "name": "Api Campaign",
      "starts_at": null,
      "target": "account",
      "target_id": 83,
      "dripping": null,
      "dripping_limit": null,
      "randomized_limit": null,
      "randomized_at": null,
      "is_paused": 0,
      "is_locked": 0,
      "is_completed": 0,
      "is_failed": 0,
      "updated_at": "2017-04-18 06:20:13",
      "created_at": "2017-04-18 06:20:13",
      "accounts": [
        {
          "id": 83,
          "owner_id": 1,
          "service_id": 7,
          "name": "Wordpress.org Account",
          "post_to": "http://localhost/wordpress",
          "login": "user",
          "password": "user",
          "secret": null,
          "access_token": null,
          "refresh_token": null,
          "token_expires": null,
          "is_active": 1,
          "created_at": "2017-03-03 01:43:28",
          "updated_at": "2017-03-09 05:04:46",
          "pivot": {
            "campaign_id": 38,
            "account_id": 83,
            "success": 0,
            "attempts": 0,
            "attempted_at": null
          }
        }
      ]
    },
    "accounts_syndicated": [],
    "accounts_pending": [],
    "accounts_failed": [],
    "total_syndications_count": 1,
    "successful_syndications_count": 0,
    "pending_syndications_count": 0,
    "failed_syndications_count": 0,
    "posts": [],
    "files": []
  }
}
```   
   

***
    
#### Pause
----
_Pauses specified campaign_   

* **URL**

  /api/v1/campaigns/:id/pause

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Campaign is now paused",
  "error": 0
}
```   
   

***
  
    
#### Resume
----
_Resume specified campaign_   

* **URL**

  /api/v1/campaigns/:id/resume

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Campaign successfully resumed",
  "error": 0
}
```   
   

***
     
#### Delete
----
_Delete specified campaign_   

* **URL**

  /api/v1/campaigns/:id/delete

* **Method:**

  `GET`

* **Data Params**
 
   `None`

* **Response Example:**

  * **Code:** 200   
    **Content:** 
```json
{
  "msg": "Campaign was successfully deleted",
  "error": 0
}
```    