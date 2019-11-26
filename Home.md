# DogTour's API Documentation

## Existing endpoints:

* Create user
* Login user
* Get user
* Delete user
* Create dog
* Get dog
* Get user's dogs
* Get all users by role
* Rate user
* Register user (walker) availability
* Get user (walker) availability
* Schedule a tour
* Get all tours by user and tour status
* Get all tours by user
* Update tour status
* Request a tour (realtime)
* Get all requested tours
* Confirm a tour


***

>### Create user
>*Url: \<hostname>:8000/api/user*

>Request body:

>Response:

***

>### Get user 
>*Url: \<hostname>:8000/api/user/<string: user_id>*

>Response:

***

>### Login user
>*Url: \<hostname>:8000/api/login*

>Request body:

>Response:

***

>### Create dog
>*Url: \<hostname>:8000/api/dog*

>Request body:

>Response:

***

>### Get dog
>*Url: \<hostname>:8000/api/dog/<string: dog_id>*

>Response:

***

>### Get user's dogs
>*Url: \<hostname>:8000/api/user/<string: user_id>/dogs*

>Response:

***

>### Get all users by role
>*Url: \<hostname>:8000/api/users/<string: role>*

>Response:

***

>### Rate user
>*Url: \<hostname>:8000/api/user/rate*

>Request body:

>Response:

***

>### Schedule a tour
>*Url: \<hostname>:8000/api/tour/schedule*

>Request body:

>![Schedule_a_Tour](https://user-images.githubusercontent.com/32937600/69017071-06f05180-0983-11ea-8ad3-6f1fa41161dc.png)

>Response:

***

>### Get all tours by user and tour status
>*Url: \<hostname>:8000/api/user/<string: user_id>/tours/<string: tour_status>*

>Response:

>![Get_Tours_By_User_and_Status](https://user-images.githubusercontent.com/32937600/69017128-9564d300-0983-11ea-866d-3524b80b8ee2.png)

***

>### Get all tours by user
>*Url: \<hostname>:8000/api/user/<string: user_id>/tours*

>Response:

***

>### Update tour status
>*Url: \<hostname>:8000/api/*

>Request body:

>Response:

***

>### Request a tour (realtime)
>*Url: \<hostname>:8000/api/*

>Request body:

>Response:

***

>### Get all requested tours
>*Url: \<hostname>:8000/api/*

>Response:

***

>### Confirm a tour
>*Url: \<hostname>:8000/api/*

>Request body:

>Response:

***