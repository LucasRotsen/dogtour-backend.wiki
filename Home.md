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

![post_user_request](https://user-images.githubusercontent.com/32937600/69669757-3da82500-1071-11ea-835c-702944b16026.png)

>Response:

![post_user_response](https://user-images.githubusercontent.com/32937600/69669796-50225e80-1071-11ea-9f14-c71199cf99aa.png)

***

>### Get user 
>*Url: \<hostname>:8000/api/user/<string: user_id>*

>Response:

![get_user_response](https://user-images.githubusercontent.com/32937600/69669902-88c23800-1071-11ea-9f11-cf9fab414691.png)

***

>### Login user
>*Url: \<hostname>:8000/api/login*

>Request body:

![login_request](https://user-images.githubusercontent.com/32937600/69670133-f5d5cd80-1071-11ea-83e5-f5ca03721f1b.png)

>Response:

![login_response](https://user-images.githubusercontent.com/32937600/69670142-f8d0be00-1071-11ea-8a69-7d304be07562.png)

***

>### Create dog
>*Url: \<hostname>:8000/api/dog*

>Request body:

![post_dog_request](https://user-images.githubusercontent.com/32937600/69671324-8f9e7a00-1074-11ea-9cab-483445675323.png)

>Response:

![post_dog_respose](https://user-images.githubusercontent.com/32937600/69671328-93320100-1074-11ea-9fca-2be94e9d058f.png)

***

>### Get dog
>*Url: \<hostname>:8000/api/dog/<string: dog_id>*

>Response:

![get_dog_response](https://user-images.githubusercontent.com/32937600/69671473-e1470480-1074-11ea-9482-608f1cc9d755.png)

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

>Response:

***

>### Get all tours by user and tour status
>*Url: \<hostname>:8000/api/user/<string: user_id>/tours/<string: tour_status>*

>Response:

***

>### Get all tours by user
>*Url: \<hostname>:8000/api/user/<string: user_id>/tours*

>Response:

***

>### Update tour status
>*Url: \<hostname>:8000/api/tour/update*

>Request body:

>Response:

***

>### Request a tour (realtime)
>*Url: \<hostname>:8000/api/request/tour*

>Request body:

>Response:

***

>### Get all requested tours
>*Url: \<hostname>:8000/api/tours/requested*

>Response:

***

>### Confirm a tour
>*Url: \<hostname>:8000/api/tour/confirm*

>Request body:

>Response:

***